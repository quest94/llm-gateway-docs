# Provider 分类器路由设计（2026-12-27）

## 意图

Claude Code auto mode 的 server-side classifier 检查请求（`anthropic-beta` 含 `dangerous-tool-use-2026-09-03` 且 body 含 `safeguards`）被转发给不支持该协议的 provider 时，上游返回 400，客户端回退自计费或直接拒绝。本设计让网关识别该请求，在配置了兜底目标且目标 provider `supports_classifier: false` 时改写为兜底目标；同时把 `@cf/*` 与裸 `claude-*` 收编为统一 provider 配置。

## 目标

- 分类器请求在路由解析后、配置了 `classifier.fallback` 且目标 provider `supports_classifier: false` 时，改写 `model` 为兜底目标（provider + model 均可配置）；未配置兜底时直接透传，不拦截
- `@cf/*`（Workers AI 转换）与裸 `claude-*`（Anthropic 直转）收编为 provider，路由不再有特判分支
- provider 凭证支持 `envVar` 配置从环境变量取，缺省按前缀推导，再缺省回退客户端请求头

## 非目标

- 不实现裁决语义合成（响应纯透传，兜底目标不支持时客户端自行回退/拒绝）
- 不处理路径 B（`metadata.user_id` 含 `fallback_check:1` 的客户端自发分类器请求，2027-02-16 终止）
- 不改 OpenAI 入口 `/v1/chat/completions`（分类器请求只走 `/v1/messages`）

## 方案

三个方案：① 只在 `handleMessages` 入口拦分类器请求（不动路由）；② 收编 `@cf`/`claude-*` 为 provider + 路由内检测；③ 全量重构路由层。选 ②——① 保留特判分支与本次收编矛盾；③ 超出本次范围。

## 配置形态（src/providers.json）

```json
{
  "providers": [
    { "prefix": "@cf", "type": "workers-ai", "supported_formats": ["anthropic-messages", "openai-chat"] },
    { "prefix": "anthropic", "anthropicBaseUrl": "https://api.anthropic.com",
      "model_match": "claude-*", "supported_formats": ["anthropic-messages"],
      "supports_classifier": true, "envVar": "ANTHROPIC_API_KEY" },
    { "prefix": "openai", "openaiBaseUrl": "https://api.openai.com",
      "supported_formats": ["openai-chat"] },
    { "prefix": "deepseek", "openaiBaseUrl": "...", "anthropicBaseUrl": "...",
      "supported_formats": ["openai-chat", "anthropic-messages"] },
    { "prefix": "fj-189", "openaiBaseUrl": "https://api-ai.fj.189.cn:9443/ai",
      "supported_formats": ["openai-chat"], "supports_classifier": false },
    { "prefix": "volcengine", "openaiBaseUrl": "...", "anthropicBaseUrl": "...",
      "supported_formats": ["openai-chat", "anthropic-messages"] }
  ],
  "classifier": { "fallback": { "provider": "volcengine", "model": "ark-code-latest" } }
}
```

- `@cf` 前缀（现有模型 ID `@cf/*` 兼容）归属 `cloudflare` provider，`type: "workers-ai"`：Workers AI 转换模式（Anthropic ↔ Workers AI 双向转换），非代理转发
- anthropic provider 用 `model_match: "claude-*"` 匹配裸模型名（无斜杠的 `claude-*` 按模式归属），前缀切分优先、模式匹配兜底
- `supports_classifier`：provider 级布尔，**默认 true**；当前仅 fj-189 显式 false
- `envVar`：凭证环境变量名，缺省按前缀推导大写名（`openai` → `OPENAI_API_KEY`），再缺省回退客户端请求头
- `classifier.fallback`：**可选配置**——配了才改写，未配时分类器请求直接透传给路由解析出的 provider，不拦截

## 路由行为（src/router.ts）

1. `splitModel(model)` 命中前缀 → provider（现有行为）
2. 未命中 → 按各 provider 的 `model_match` 模式匹配（glob，`*` 通配），命中即归属
3. 解析出 provider 后：若请求是分类器请求（beta 头 + safeguards 成对）且 `provider.supports_classifier === false` → `model` 改写为 `classifier.fallback.model`，按兜底 provider 重新解析路由
4. 兜底 provider 自身的 `supports_classifier` 不再二次改写（避免循环）
5. `@cf` provider 走 Workers AI 转换分支（`handleMessagesViaWorkersAI`），其余走代理/转换分支

## 凭证取值

- 普通路由（无兜底改写）：`provider.envVar` → `env[envVar]` → 前缀推导大写名 → 客户端请求头（按入口格式取，现有 `extractApiKey` 逻辑）
- **兜底改写**：目标 provider **必须显式配 `envVar`** 才触发改写；凭证解析**排除客户端请求头回退**（前端凭证与原 provider 绑定，发给兜底 provider 语义已失效）。`envVar` → 前缀推导两级落空时**不改写**——分类器请求原样透传给原 provider（上游 400 由客户端自行回退），并打印警告日志 `console.warn`

## 响应处理

纯透传：分类器请求改写后按目标 provider 正常路由，响应原样回传（含 `safeguard_results` 若上游返回）。兜底目标不支持 `safeguards` 时上游 400，客户端自行回退——网关不合成裁决。

## 改动面

- `src/providers.json` / `src/providers.ts`：新增 type / model_match / supports_classifier / envVar / classifier 配置与解析
- `src/router.ts`：model_match 匹配 + 分类器检测与改写
- `src/anthropic.ts` / `src/openai.ts`：去掉 `@cf/` 与无斜杠特判，统一走 routeToProvider
- `src/proxy.ts`：凭证取值链扩展
- 测试：分类器检测、兜底改写、model_match、envVar 凭证、@cf/claude-* 收编回归
