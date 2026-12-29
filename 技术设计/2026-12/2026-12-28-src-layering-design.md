# src 目录分层重构（技术设计）

## 分层结构

`src/` 按职责分五层，依赖自上而下无循环：

| 层 | 目录 | 职责 |
|----|------|------|
| 入口 | `entry/` | `index.ts`（fetch + CORS + 路由/鉴权/404）、`openai.ts` / `anthropic.ts`（校验 + 分流） |
| 路由 | `routing/` | `providers.json`（配置）、`providers.ts`（前缀解析、上游格式推导）、`router.ts`（分发）、`classifier.ts`（分类器判定与兜底改写） |
| 上游 | `upstream/` | `http-upstream.ts`（HTTP 上游处理）、`workers-ai.ts`（binding 分支）、`proxy.ts`（转发）、`convert.ts`（请求体互转）、`response.ts`（响应转换）、`stream.ts` / `sse.ts`（流式骨架与解析） |
| 模型 | `models/` | `/v1/models` 模型列表数据 |
| 共享 | `common/` | constants / env / types / utils / errors / body |

## 路由语义

1. 纯前缀路由：`splitModel` 切分 `<prefix>/<model>` → 前缀查 `PROVIDER_INDEX`；未知前缀或裸模型名 → 400 列出可用前缀（两入口语义一致）
2. 先定上游格式：`upstreamFormat(provider, entryFormat)`——入口格式受支持则直转，否则转另一种受支持的格式；`cloudflare-workers-ai` 只可能作为唯一格式出现
3. 再按格式分发：
   - `cloudflare-workers-ai` → `workers-ai.ts` 的入口函数（binding 调用 + 输出封装）
   - `openai-chat` / `anthropic-messages` → `http-upstream.ts`：URL 与凭证头按格式绑定，直转 body 原样转发；不同格式经 `convert.ts` 转换 body 后转发，响应按前端格式转换（`response.ts`）

## 格式词表

`RequestFormat = "openai-chat" | "anthropic-messages" | "cloudflare-workers-ai"`，全链路一套词表：

- 凭证头格式：`openai-chat` → `Authorization: Bearer`，`anthropic-messages` → `x-api-key`
- 上游 URL：`openaiBaseUrl` + `/v1/chat/completions` 或 `anthropicBaseUrl` + `/v1/messages`
- 错误体风格、anthropic 头透传（`anthropicStyle`）均由格式派生，无短名魔法值

## Workers AI 收编

`@cf` provider 与其它 provider 平级，唯一差异是 `supported_formats: ["cloudflare-workers-ai"]`：

- 不经 HTTP 代理，由 `router.ts` 按 entryFormat 分发到 `workers-ai.ts` 的 `handleViaWorkersAI` / `handleMessagesViaWorkersAI`
- `workers-ai.ts` 承载该格式全部处理：请求体转换（`openaiChatToWorkersAI` / `anthropicToWorkersAI`）、`buildWorkersAIOptions`、binding 调用封装（`runWorkersAIAsOpenAI` / `runWorkersAIAsAnthropic`）、流式 tool_calls 累积（`accumulateToolCalls` / `validToolCalls`）
- Anthropic tools 转换复用 `convert.ts` 的互逆函数，不重复实现
- token 用量：HTTP 上游透传真实 usage；`cloudflare-workers-ai` 才用启发式预估

## 分类器路由

`classifier.ts` 两个函数：

- `isClassifierRequest`：三信号任一即判定——`anthropic-beta` 含 `dangerous-tool-use-2026-09-03`、body 含 `safeguards`、system prompt 含安全监控特征（本机分类器 fallback 信号）
- `applyClassifierFallback`：分类器请求命中 `supports_classifier: false` 的 provider 且 `classifier.fallback` 已配置时，把解析结果改写为兜底 provider/model；改写前提：兜底 provider 显式配了 `envVar` 且能服务本次入口格式（baseUrl 可解析）——缺任一即返回 null 保持原 provider 转发并告警
- 兜底凭证：envVar 优先、前缀推导兜底的两级 env 查找，不含客户端请求头回退（前端凭证与原 provider 绑定，发给兜底 provider 语义已失效）；凭证落空返回 null 原样透传并告警

## 行为变更

BREAKING：裸模型名（如 `claude-sonnet-4-5`）不再自动归属 anthropic provider，客户端须改用前缀形式 `anthropic/claude-sonnet-4-5`；OpenAI 入口裸模型名不再兜底走 Workers AI，统一 400。

## 配置

见 `routing/providers.json`：prefix / openaiBaseUrl / anthropicBaseUrl / supported_formats / supports_classifier / envVar；顶层 `classifier.fallback` 为分类器兜底目标。新增 provider 只改此文件，不改代码。
