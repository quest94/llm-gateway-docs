# 多 Provider 接入产品设计方案

## 背景

当前网关只对接 Cloudflare Workers AI（`@cf/*` 模型），模型清单硬编码在 `src/models.json`。用户希望前端能按需调用任意大模型提供商，而不必为每个 provider 维护一份客户端配置或单独部署一个适配服务。

## 目标

- 前端用一个模型 ID 即可切换后端提供商，无需改客户端代码、无需改网关代码。
- 新增提供商只需改一份配置（`src/providers.json`），添加前缀、请求地址与支持的请求格式。
- 前端既可用 OpenAI 格式（`/v1/chat/completions`）也可用 Anthropic Messages 格式（`/v1/messages`）接入，后端格式由网关自动适配。
- 凭证由客户端自带，网关纯搬运，不持有任何上游密钥。

## 用户与场景

| 场景 | 说明 |
|------|------|
| 单提供商切换 | 前端把模型从 `@cf/zai-org/glm-4.7-flash` 换成 `openai/gpt-4o`，其余请求不变 |
| 双格式接入 | Claude Code 走 `/v1/messages` 调 `deepseek/deepseek-chat`——网关把 Anthropic 格式转成 OpenAI 格式再转发 |
| 混合部署 | 同一网关同时服务 Workers AI 免费额度模型与付费提供商，按前缀分流 |
| 配置扩展 | 新接一家 provider：改 `providers.json` 加一条，重新部署即可 |

## 核心规则（产品层面）

1. **模型 ID 即路由**：`<prefix>/<model>`，前缀决定提供商，剩余部分是上游模型名。
2. **格式自适应**：provider 原生支持前端格式则原样转发，否则网关转换后转发。对前端透明。
3. **凭证透传**：上游请求头格式按 provider 支持的格式写（`openai-chat` → `Authorization: Bearer`，`anthropic-messages` → `x-api-key`），key 值从客户端请求里按入口格式取。
4. **失败可见**：前缀未配置返回 400 并列出可用前缀；上游错误原样回传，不吞不重写。

## 非目标

- 不做网关侧凭证托管、key 轮换或计费统计。
- 不做 provider 配置的热加载（改配置需重新部署）。
- 不做请求限流、配额或多租户隔离。
- 不承诺跨 provider 的语义一致性（工具调用、stop 序列等在各家行为有差异，转换层尽力对齐，边界情况以 provider 实际返回为准）。

## 成功标准

- 前端改模型前缀即可切换 provider，客户端零改动。
- 新增 provider 只动配置文件，不动代码。
- 双格式入口对同一 provider 均可正常流式对话。
- 未配置前缀、缺凭证、上游失败三类错误均返回明确可诊断的错误信息。
