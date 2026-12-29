# src 目录分层重构（产品设计）

## 意图

网关从单一 Workers AI 后端扩展为多 Provider（Anthropic、DeepSeek、火山引擎等），原扁平目录与 Workers AI 特判（model_match glob、回调注入、裸模型名兜底）不再适用：路由语义需要统一、Workers AI 逻辑需要与其它上游格式对齐、代码需要按职责分层便于扩展新 provider 与新格式。

## 目标

- 路由统一：只按前缀路由（`<prefix>/<model>`），未命中前缀或裸模型名 → 400 列出可用前缀；先确定上游消息格式，再按格式分发处理逻辑
- 格式统一：`openai-chat` / `anthropic-messages` / `cloudflare-workers-ai` 三种格式一套词表，凭证头、URL、错误体风格全部由格式派生；Workers AI 降级为一种上游格式（binding 分支），不再有平行的 type 字段
- 分层清晰：`src/` 按职责分五层（entry / routing / upstream / models / common），依赖自上而下无循环；Workers AI 专属代码全部收拢在 `upstream/workers-ai.ts`，其余层不做 Workers AI 相关处理

## 非目标

- 不改变对外接口行为（两个入口的请求/响应语义不变，唯一行为变更是裸模型名不再兜底，客户端须改用前缀形式）
- 不做 provider 配置的热加载或网关侧凭证管理
- 不做计费、限流、裁决语义合成

## 成功标准

- 新增一种上游格式或 provider 只动 `routing/providers.json` 与对应格式处理模块，不改路由骨架
- `tsc --noEmit` 与全量测试通过；本地 dev 启动验证各路由分支行为符合预期
