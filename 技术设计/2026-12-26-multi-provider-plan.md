# 多 Provider 网关实现规划

对应技术设计：`2026-12-26-multi-provider-design.md`。代码在 `../code/`，所有命令在 `code/` 下执行。

## 总体结构

新增 4 个模块，`@cf/*` 现有路径不动：

```
src/
├── providers.json    ← 新增：provider 配置（随代码打包）
├── providers.ts      ← 新增：findProvider(prefix)
├── proxy.ts          ← 新增：通用上游转发（抽取 anthropic.ts 的 proxyToAnthropic）
├── convert.ts        ← 新增：openai-chat ↔ anthropic-messages 请求转换
├── router.ts         ← 新增：前缀分流 + 透传/转换决策
├── anthropic.ts      ← 改：proxyToAnthropic 迁移到 proxy.ts，handleMessages 接入 router
├── openai.ts         ← 改：handleChatCompletions 接入 router
└── index.ts          ← 不变（路由层无感知，@cf/* 与 provider 分流都在两个 handler 内部）
```

分流决策全部收在 handler 内部，`index.ts` 不改——保持入口层只负责 CORS / 鉴权 / 路由。

## 阶段 1：配置层（providers.json + providers.ts）

- 新建 `src/providers.json`，字段：`prefix` / `baseUrl` / `supported_formats`（取值 `openai-chat` | `anthropic-messages`）。
- 新建 `src/providers.ts`：
  - `export const PROVIDERS: Provider[]`（JSON 导入，同 models.json 的 bundler 隐式支持）
  - `findProvider(prefix: string): Provider | undefined`——按 prefix 精确匹配
  - `listPrefixes(): string[]`——错误提示用
- 不做校验逻辑在运行时（配置错误应在 deploy 前发现），但 `findProvider` 对空 prefix 返回 undefined。

测试 `test/providers.test.ts`：findProvider 命中/未命中、listPrefixes 顺序与 providers.json 一致。

## 阶段 2：通用上游转发（proxy.ts）

把 `anthropic.ts` 的 `proxyToAnthropic` 泛化，`anthropic.ts` 改为调用它：

- 新建 `src/proxy.ts`：
  - `proxyToProvider(request, provider, bodyText, opts)`：
    - `fetch(new Request(provider.baseUrl, { method: "POST", headers, body: bodyText }))`
    - 连接超时沿用 `CONNECT_TIMEOUT_MS` + AbortController 模式（照抄现有实现）
    - 响应头透传白名单参数化：provider 可声明 `forwardResponseHeaders`（anthropic 分支需要 `anthropic-*` 前缀兜底与 Expose-Headers，openai 分支只需 content-type / x-request-id）
  - 凭证注入参数化：`opts.authHeader: "openai" | "anthropic"`——`openai` 写 `Authorization: Bearer <key>`，`anthropic` 写 `x-api-key: <key>`；key 值由调用方从原始请求取出后传入（网关不持有凭证）。
- `anthropic.ts` 的 `proxyToAnthropic` 删掉，改为 `proxyToProvider(request, provider, bodyText, { authHeader: "anthropic", anthropicStyle: true })`，保留 `anthropic-beta` / `anthropic-version` 头透传作为 opts。

测试：迁移后原有透传测试（URL、x-api-key、anthropic-beta、body 原样）继续通过，断言目标改为新函数。

## 阶段 3：请求格式转换（convert.ts）

- 新建 `src/convert.ts`，两个方向：
  - `openaiChatToAnthropic(body)`：OpenAI chat completions body → Anthropic Messages body
    - messages → messages（role 映射：system 抽到顶层 `system`，user/assistant 保留；assistant.tool_calls → tool_use block，tool role + tool_call_id → tool_result block）
    - `max_tokens` / `temperature` / `top_p` / `stop` 直传（两格式字段名一致）
    - `tools` / `tool_choice`：`{type:"function", function:{...}}` → `{name, description, input_schema}`；`tool_choice` 的 `required` → `any`、`none` → `none`、具名 → `{type:"tool", name}`（复用 `ai.ts` 里 `convertAnthropicTools` / `convertAnthropicToolChoice` 的逆映射，注意现有函数是 Anthropic→OpenAI 方向，需反转或新增反向函数）
    - `stream` 直传
  - `anthropicToOpenAIChat(body)`：反向，复用 `messages.ts` 的 `convertAnthropicMessages` 抽出 system/messages 文本化逻辑（该函数已处理 tool_use/tool_result 文本化），tools 反向映射。
- 转换函数保持纯函数、导出可测。

测试 `test/convert.test.ts`：
- system 抽取（OpenAI system 消息 → Anthropic 顶层 system；Anthropic system → OpenAI system 消息置顶）
- tool_calls ↔ tool_use/tool_result 往返
- tools/tool_choice 双向映射（含 required→any、具名 tool）
- 采样参数直传、空 messages 报错边界

## 阶段 4：响应格式转换

最难的部分，两条新链路（现有代码只有「上游 Workers AI → 前端格式」）：

- **OpenAI 前端 + Anthropic 上游**（`openai-chat` 入口 → `anthropic-messages` provider）：
  - 请求经阶段 3 转换；响应需把 Anthropic SSE 转成 OpenAI chunk。
  - Anthropic SSE 事件（`message_start` / `content_block_delta` / `message_delta` / `message_stop`）→ OpenAI `chat.completion.chunk` + `[DONE]`。
  - 复用 `sse.ts` 的逐行容错解析消费上游 SSE；chunk 构造复用 `openai.ts` 里的 `chunk()` 形态（抽成共享 helper）。
- **Anthropic 前端 + OpenAI 上游**（`anthropic-messages` 入口 → `openai-chat` provider）：
  - 上游 OpenAI SSE（`data: {choices:[{delta}]}`）→ Anthropic 事件序列（`message_start` → `content_block_start` → `content_block_delta` → `content_block_stop` → `message_delta` → `message_stop`）。
  - 复用 `stream.ts` 的 `streamAIAsSSE` 骨架（onStart/onText/onDone/heartbeat 回调），上游换成 parseSSEChunks 解析 OpenAI chunk 而非 Workers AI 形态。
- 非流式：两方向都是聚合全文后按目标格式单发 JSON（`collectFullText` 已有聚合逻辑，工具调用转换复用阶段 3 的互逆映射）。

实现要点：两条链路各写一个 `streamXxxFromYyy` 函数放 `convert.ts` 或独立 `response.ts`；错误格式按**前端入口**格式返回（OpenAI 入口 → `openaiError`，Anthropic 入口 → `anthropicError`）。

测试 `test/convert.test.ts` 追加：
- Anthropic SSE → OpenAI chunk 序列（断言首块 role、delta 文本、finish_reason、[DONE]）
- OpenAI SSE → Anthropic 事件序列（断言 message_start / content_block_delta / message_stop 齐全）
- 非流式两方向 JSON 结构

## 阶段 5：接入路由（router.ts + handler 改造）

- 新建 `src/router.ts`：
  - `splitModel(model)` → `{ prefix, upstreamModel }`（第一个 `/` 切分；无 `/` 返回 null）
  - `routeToProvider(request, env, entryFormat, body, bodyText)`：
    1. `splitModel(body.model)`，无 `/` 或 prefix 未配置 → 400（OpenAI 入口 `openaiError`、Anthropic 入口 `anthropicError`，消息列出可用前缀）
    2. provider 的 `supported_formats` 含 `entryFormat` → **透传**：`proxyToProvider(..., authHeader 按 provider 支持的格式)`，key 从请求头按 entryFormat 取
    3. 否则 → **转换**：`convert` 请求体 → `proxyToProvider` → 响应按阶段 4 转换回前端格式
- `handleChatCompletions`（openai.ts）：model 校验后先 `routeToProvider`——命中 provider 则走 provider 路径；未命中（`@cf/*` 或无前缀）走现有 Workers AI 分支。
- `handleMessages`（anthropic.ts）：`@cf/*` 判定移到 `routeToProvider` 之前（现有行为不变），非 `@cf/*` 由 router 按前缀分流——前缀命中走 provider，未命中（裸 `claude-*`）走现有 Anthropic 透传。
- 凭证取值：entryFormat `openai-chat` → `Authorization: Bearer`；`anthropic-messages` → `x-api-key`。

测试 `test/integration.test.ts` 追加（`vi.stubGlobal("fetch")` 模拟上游）：
- `openai/gpt-4o` 经 OpenAI 入口 → 直转 `api.openai.com`，带 `Authorization: Bearer`
- `anthropic/claude-x` 经 Anthropic 入口 → 直转 Anthropic 上游，带 `x-api-key`
- `deepseek/x` 经 Anthropic 入口（provider 只支持 openai-chat）→ 请求体被转换、上游收到 OpenAI 格式、响应转回 Anthropic SSE
- 未配置前缀 → 400 列出可用前缀
- `@cf/*` 与裸 `claude-*` 行为不变（回归）

## 验证

```bash
cd code
npx tsc --noEmit   # 类型检查（CI 同款）
npm test           # 全量测试
```

手动验证（可选）：`npm run dev` + curl 双格式各打一个 provider 模型，确认流式输出与错误格式。

## 风险

- ⚠️ 响应转换（阶段 4）是全新链路，现有测试零覆盖——先写转换函数的单测再接线，避免「能跑但事件序列不合规」。
- ⚠️ 工具调用在 OpenAI ↔ Anthropic 互转中语义不完全对称（OpenAI 增量 arguments vs Anthropic input_json_delta），首期按尽力对齐，边界情况以 provider 实际返回为准（产品设计已声明非目标）。
- ⚠️ 透传分支的上游响应头白名单按 provider 格式参数化，anthropic 分支的 Expose-Headers 列表较长，别漏转发导致 Claude Code 读不到限流头。
