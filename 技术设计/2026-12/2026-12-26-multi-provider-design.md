# 多 Provider 网关技术设计

## 意图

当前网关只对接 Cloudflare Workers AI（`@cf/*` 模型）。需要支持任意第三方大模型 provider：前端请求带模型前缀，网关按前缀路由到对应 provider，provider 支持的前端格式则直接转发，否则做格式转换。

## 密钥策略

- **纯中继，不持有上游凭证**。网关不存任何 provider key。
- 上游请求头格式由 **provider 支持的格式**决定：
  - provider 支持 `openai-chat` → 上游发 `Authorization: Bearer <key>`
  - provider 支持 `anthropic-messages` → 上游发 `x-api-key: <key>`
- key 的值从 **客户端请求**里按客户端入口格式对应的凭证头取：
  - 客户端走 `/v1/chat/completions`（`openai-chat`）→ 从 `Authorization: Bearer <key>` 取
  - 客户端走 `/v1/messages`（`anthropic-messages`）→ 从 `x-api-key: <key>` 取
- 客户端必须自带目标 provider 可用凭证，网关只负责搬运。

## Provider 分流规则

- 模型 ID 形如 `<prefix>/<model>`，如 `openai/gpt-4o`、`anthropic/claude-sonnet-4-5`。
- 网关按第一个 `/` 前缀匹配 `src/providers.json` 里的 `prefix` 字段。
- 匹配不到 → 400 `invalid_request_error`，提示可用前缀列表。
- 前缀匹配到 provider 后，剩余部分作为上游模型名发给 provider。

## 配置文件

`src/providers.json`，随代码打包，npm run deploy 时进 Worker：

```json
{
  "providers": [
    {
      "prefix": "openai",
      "baseUrl": "https://api.openai.com/v1/chat/completions",
      "supported_formats": ["openai-chat"]
    },
    {
      "prefix": "anthropic",
      "baseUrl": "https://api.anthropic.com/v1/messages",
      "supported_formats": ["anthropic-messages"]
    },
    {
      "prefix": "deepseek",
      "baseUrl": "https://api.deepseek.com/v1/chat/completions",
      "supported_formats": ["openai-chat", "anthropic-messages"]
    }
  ]
}
```

- `prefix`：模型 ID 前缀，匹配路由。
- `baseUrl`：上游完整请求 URL（含路径）。
- `supported_formats`：该 provider 原生支持的格式，命中则直接透传，否则转换。

## 路由决策

前端入口（`/v1/chat/completions` 或 `/v1/messages`）收到请求后：

1. 解析 model，截取 prefix 与上游 model 名。
2. 查 providers.json 匹配 prefix。
3. 当前入口格式（`openai-chat` 或 `anthropic-messages`）在 `supported_formats` 里？
   - **是** → 直接透传到 baseUrl，凭证按该格式取。
   - **否** → 格式转换后转发，凭证从原始请求里按当前入口格式取，转换后按 provider 支持格式写入对应头。

## 格式枚举

- `openai-chat`：对应 `/v1/chat/completions` 入口。
- `anthropic-messages`：对应 `/v1/messages` 入口。

## 转换器

需实现两套互逆转换：

- `openai-chat` → `anthropic-messages`：OpenAI messages 格式转 Anthropic Messages 格式，响应 Anthropic SSE 转 OpenAI chunk。
- `anthropic-messages` → `openai-chat`：Anthropic Messages 格式转 OpenAI chat completions 格式，响应 OpenAI chunk 转 Anthropic SSE。

现有 `messages.ts` 已有 OpenAI→Workers-AI 与 Anthropic→Workers-AI 的转换逻辑，可复用其消息结构转换部分，Workers-AI 特定逻辑剥离。

## 覆盖范围

两个入口（`/v1/chat/completions` 与 `/v1/messages`）均支持任意 provider 分流。

## 非目标

- 不做 provider 配置的热加载（KV/D1），改配置需重新部署。
- 不做网关侧凭证管理或 key 轮换。
- 不做计费或用量统计。
- 不做请求限流或配额。

## 约束

- Workers 运行时，无文件系统访问，配置必须打包进 Worker。
- 流式响应必须逐块透传，不缓冲。
- SSE 解析保持逐行容错语义（现有 sse.ts 约定）。
- 新增 provider 只改 `providers.json`，不改代码。

## 实现要点

- `src/providers.ts`：加载 providers.json，导出 `findProvider(prefix)` 与 `PROVIDERS_JSON`。
- `src/router.ts`：`routeToProvider(request, env, body)` 根据 model 前缀 + 入口格式决定透传或转换。
- `src/convert.ts`：`openaiChatToAnthropic(body)` 与 `anthropicToOpenAIChat(body)` 双向请求转换；响应侧复用现有 stream/openai/anthropic 模块的 SSE 封装。
- `src/proxy.ts`：`proxyToProvider(request, env, provider, bodyText)` 通用上游转发（抽取 anthropic.ts 的 proxyToAnthropic 逻辑）。
- `index.ts` 路由层在 handleChatCompletions / handleMessages 开头插入 provider 分流判断，`@cf/*` 走现有 Workers AI 分支，其余走 provider 路由。
