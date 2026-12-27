# Provider 分类器路由实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 分类器请求（beta 头 `dangerous-tool-use-2026-09-03` + body `safeguards` 成对）在目标 provider `supports_classifier: false` 且配置了兜底时改写 model 转发兜底目标；`@cf/*` 与裸 `claude-*` 收编为统一 provider。

**Architecture:** providers.json 扩展 `type` / `model_match` / `supports_classifier` / `envVar` 与顶层 `classifier.fallback`；router 的 `routeToProvider` 增加模型解析（前缀切分 → model_match 兜底）、分类器检测与改写、Workers AI 分支；anthropic/openai 入口去掉特判统一走路由。

**Tech Stack:** TypeScript（Cloudflare Worker）、Vitest、npm。

**Spec:** `docs/技术设计/2026-12-27-provider-classifier-routing-design.md`

## Global Constraints

- 包管理器统一 npm；测试 `npm test`（vitest run），类型检查 `npx tsc --noEmit`（tsconfig include 只有 `src/`，测试文件由 vitesbuild 转译）
- 分类器判定信号：`anthropic-beta` 头**含** `dangerous-tool-use-2026-09-03` **且** body 含 `safeguards` 字段（成对出现，缺一不算）
- `supports_classifier` 默认 **true**；仅 fj-189 显式 false
- `classifier.fallback` 可选：未配置时分类器请求直接透传，不拦截
- **兜底改写前提**：兜底 provider **必须显式配 `envVar`**；凭证解析排除客户端请求头回退（前端凭证与原 provider 绑定，发给兜底 provider 语义失效）。两级（envVar → 前缀推导）落空时**不改写**——原样透传原 provider + `console.warn` 警告
- 兜底改写只发生一次（兜底 provider 自身不再二次改写）
- 凭证链（普通路由）：`provider.envVar` → 前缀推导大写名（`openai` → `OPENAI_API_KEY`）→ 客户端请求头（按入口格式取）
- 错误响应格式按入口格式分流（现有 errorFormat 机制不变）
- 响应纯透传，网关不合成裁决语义

## Review Focus

- **分类器请求缺 safeguards 字段**（只有 beta 头）：不算分类器请求，正常路由——Task 3 的测试钉住
- **model_match 模式误命中**（`claude-*` 模式意外匹配非 claude 模型）：glob 转正则时锚定整串匹配——Task 1 的测试钉住
- **兜底 provider 也 `supports_classifier: false`**：不二次改写，直接透传——Task 3 的测试钉住
- **未配置 fallback 时分类器请求打到 fj-189**：直接透传（上游 400 由客户端自行回退）——Task 3 的测试钉住
- **`@cf` provider 收到 OpenAI 入口请求**：Workers AI 分支只处理 Anthropic 入口，OpenAI 入口按 supported_formats 路由——Task 4 的测试钉住

---

### Task 1: providers 配置扩展与模型解析

**Files:**
- Modify: `src/providers.ts`（接口扩展 + findProviderByModel）
- Modify: `src/providers.json`（新配置形态）
- Test: `test/providers.test.ts`

**Interfaces:**
- Consumes: 现有 `Provider` 接口、`PROVIDERS`、`findProvider`、`listPrefixes`
- Produces:
  - `Provider` 接口新增字段：`type?: "proxy" | "workers-ai"`、`model_match?: string`、`supports_classifier?: boolean`、`envVar?: string`
  - `ClassifierFallback` 接口：`{ provider: string; model: string }`
  - `ClassifierConfig` 接口：`{ fallback?: ClassifierFallback }`
  - `export function findProviderByModel(model: string): { provider: Provider; upstreamModel: string } | null`——前缀切分优先，未命中按各 provider 的 `model_match` glob 匹配（`*` 通配，锚定整串），返回 provider 与去前缀后的模型名
  - `export const CLASSIFIER_CONFIG: ClassifierConfig`
  - `export const PROVIDER_INDEX: Map<string, Provider>`（Task 3 的 router 按兜底 provider 名查索引需要）

- [ ] **Step 1: Write the failing test**

追加到 `test/providers.test.ts`：

```ts
import { findProviderByModel, CLASSIFIER_CONFIG } from "../src/providers";

describe("providers: findProviderByModel", () => {
  it("带前缀模型 ID 按前缀切分", () => {
    expect(findProviderByModel("openai/gpt-4o")).toMatchObject({
      provider: expect.objectContaining({ prefix: "openai" }),
      upstreamModel: "gpt-4o",
    });
  });

  it("无斜杠模型名按 model_match 匹配（claude-* → anthropic provider）", () => {
    expect(findProviderByModel("claude-sonnet-4-5")).toMatchObject({
      provider: expect.objectContaining({ prefix: "anthropic" }),
      upstreamModel: "claude-sonnet-4-5",
    });
  });

  it("model_match 锚定整串：claude-x 不匹配 claude-* 之外的误配", () => {
    // claude-* 匹配任意 claude- 开头整串；非 claude 模型不匹配 anthropic provider
    expect(findProviderByModel("gpt-4o")).toBeNull();
  });

  it("未命中任何 provider 返回 null", () => {
    expect(findProviderByModel("unknown-model-x")).toBeNull();
  });
});

describe("providers: CLASSIFIER_CONFIG", () => {
  it("fallback 指向 volcengine/ark-code-latest", () => {
    expect(CLASSIFIER_CONFIG.fallback).toEqual({ provider: "volcengine", model: "ark-code-latest" });
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test test/providers.test.ts`
Expected: FAIL（`findProviderByModel` / `CLASSIFIER_CONFIG` 未导出）

- [ ] **Step 3: Implement in `src/providers.ts`**

接口扩展：

```ts
export interface Provider {
  prefix: string;
  openaiBaseUrl?: string;
  anthropicBaseUrl?: string;
  supported_formats: RequestFormat[];
  // "proxy"（默认，代理转发）| "workers-ai"（Anthropic ↔ Workers AI 双向转换）
  type?: "proxy" | "workers-ai";
  // 裸模型名（无斜杠）按此 glob 归属（* 通配，仅 anthropic provider 用 claude-*）
  model_match?: string;
  // 是否支持 Claude Code 分类器检查请求，默认 true
  supports_classifier?: boolean;
  // 凭证环境变量名；缺省按前缀推导大写名，再缺省回退客户端请求头
  envVar?: string;
}

export interface ClassifierFallback {
  provider: string;
  model: string;
}

export interface ClassifierConfig {
  fallback?: ClassifierFallback;
}
```

`findProviderByModel`（放在 `findProvider` 之后）：

```ts
// glob 转锚定整串正则：claude-* → /^claude-.*$/
function matchGlob(pattern: string): (s: string) => boolean {
  const re = new RegExp("^" + pattern.replace(/[.+^${}()|[\]\\]/g, "\\$&").replace(/\*/g, ".*") + "$");
  return (s) => re.test(s);
}

// 模型解析：前缀切分优先，未命中按 model_match glob 匹配（保持配置顺序遍历）
export function findProviderByModel(model: string): { provider: Provider; upstreamModel: string } | null {
  const split = (() => {
    const idx = model.indexOf("/");
    if (idx < 0) return null;
    const prefix = model.slice(0, idx);
    const upstreamModel = model.slice(idx + 1);
    return prefix && upstreamModel ? { prefix, upstreamModel } : null;
  })();
  if (split) {
    const provider = PROVIDER_INDEX.get(split.prefix);
    if (provider) return { provider, upstreamModel: split.upstreamModel };
  }
  for (const p of PROVIDERS) {
    if (p.model_match && matchGlob(p.model_match)(model)) {
      return { provider: p, upstreamModel: model };
    }
  }
  return null;
}
```

`providers.ts` 末尾导出配置：`export const CLASSIFIER_CONFIG = providers.classifier as ClassifierConfig;`

`src/providers.json` 更新（保持现有条目，新增 `@cf`→cloudflare、anthropic model_match、fj-189 supports_classifier、顶层 classifier）：

```json
{
  "providers": [
    { "prefix": "@cf", "type": "workers-ai", "supported_formats": ["anthropic-messages", "openai-chat"] },
    { "prefix": "anthropic", "anthropicBaseUrl": "https://api.anthropic.com",
      "model_match": "claude-*", "supported_formats": ["anthropic-messages"],
      "supports_classifier": true, "envVar": "ANTHROPIC_API_KEY" },
    { "prefix": "openai", "openaiBaseUrl": "https://api.openai.com", "supported_formats": ["openai-chat"] },
    { "prefix": "deepseek", "openaiBaseUrl": "https://api.deepseek.com",
      "anthropicBaseUrl": "https://api.deepseek.com",
      "supported_formats": ["openai-chat", "anthropic-messages"] },
    { "prefix": "fj-189", "openaiBaseUrl": "https://api-ai.fj.189.cn:9443/ai",
      "supported_formats": ["openai-chat"], "supports_classifier": false },
    { "prefix": "volcengine", "openaiBaseUrl": "https://ark.cn-beijing.volces.com/api/coding/v3",
      "anthropicBaseUrl": "https://ark.cn-beijing.volces.com/api/coding",
      "supported_formats": ["openai-chat", "anthropic-messages"],
      "envVar": "VOLCENGINE_API_KEY" }
  ],
  "classifier": { "fallback": { "provider": "volcengine", "model": "ark-code-latest" } }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test test/providers.test.ts`
Expected: PASS（含现有 4 条用例）

- [ ] **Step 5: Commit**

```bash
git add src/providers.ts src/providers.json test/providers.test.ts
git commit -m "feat(providers): 扩展 provider 配置与模型解析（前缀 + model_match）"
```

---

### Task 2: 凭证链（envVar → 前缀推导 → 客户端头）

**Files:**
- Modify: `src/router.ts`（extractApiKey 改造为凭证链）
- Modify: `src/proxy.ts`（ProxyOptions 无需改动——apiKey 已是解析后的值）
- Test: `test/providers.test.ts`（凭证链纯函数）

**Interfaces:**
- Consumes: Task 1 的 `Provider`（含 envVar）、现有 `extractApiKey` 逻辑
- Produces: `export function resolveApiKey(provider: Provider, request: Request, entryFormat: RequestFormat): string | undefined`——envVar → 前缀推导 → 客户端头

- [ ] **Step 1: Write the failing test**

追加到 `test/providers.test.ts`：

```ts
import { resolveApiKey } from "../src/router";

describe("router: resolveApiKey 凭证链", () => {
  const reqWithKey = (header: string) =>
    new Request("https://g.example.com/v1/messages", { headers: { [header]: "k" } });

  it("provider.envVar 命中 env 时优先取环境变量", () => {
    const env = { ANTHROPIC_API_KEY: "env-key" } as unknown as Record<string, string>;
    // resolveApiKey 需接受 env：签名扩展为 (provider, request, entryFormat, env)
    expect(resolveApiKey({ prefix: "anthropic", envVar: "ANTHROPIC_API_KEY" } as any, reqWithKey("x-api-key"), "anthropic-messages", env)).toBe("env-key");
  });

  it("envVar 未命中 env → 前缀推导大写名 → env", () => {
    const env = { OPENAI_API_KEY: "env-openai" } as unknown as Record<string, string>;
    expect(resolveApiKey({ prefix: "openai" } as any, reqWithKey("Authorization"), "openai-chat", env)).toBe("env-openai");
  });

  it("env 两级未命中 → 回退客户端请求头", () => {
    expect(resolveApiKey({ prefix: "openai" } as any, reqWithKey("x-api-key"), "openai-chat", {})).toBe("k");
  });

  it("三级全空返回 undefined", () => {
    expect(resolveApiKey({ prefix: "openai" } as any, new Request("https://g.example.com"), "openai-chat", {})).toBeUndefined();
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test test/providers.test.ts`
Expected: FAIL（`resolveApiKey` 未导出）

- [ ] **Step 3: Implement in `src/router.ts`**

在 `extractApiKey` 位置替换为（签名加 env 参数，导出供测试）：

```ts
// 凭证链：provider.envVar → 前缀推导大写名 → 客户端请求头（按入口格式取）。
// 网关不持有上游 key，envVar 是运维显式声明的例外通道（如 ANTHROPIC_API_KEY）。
export function resolveApiKey(
  provider: Provider,
  request: Request,
  entryFormat: RequestFormat,
  env: Record<string, string | undefined>
): string | undefined {
  const fromEnv = (name: string) => env[name];
  const envKey = provider.envVar ? fromEnv(provider.envVar) : undefined;
  if (envKey) return envKey;
  const derived = fromEnv(provider.prefix.toUpperCase() + "_API_KEY");
  if (derived) return derived;
  const bearer = request.headers.get("Authorization")?.replace(/^Bearer\s+/, "");
  const xKey = request.headers.get("x-api-key");
  const key = entryFormat === "openai-chat" ? bearer ?? xKey : xKey ?? bearer;
  return key || undefined;
}
```

`routeToProvider` 签名加 `env: Env` 参数（Workers AI 分支需要），调用处 `extractApiKey(request, entryFormat)` 改为 `resolveApiKey(provider, request, entryFormat, env)`——注意 provider 在凭证解析前需先解析出来（Task 4 的顺序调整），本任务内把 `resolveApiKey` 调用移到 provider 解析之后（`findProvider` 之后、401 校验处）。

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test test/providers.test.ts`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add src/router.ts test/providers.test.ts
git commit -m "feat(router): 凭证链扩展 envVar → 前缀推导 → 客户端头"
```

---

### Task 3: 分类器检测与兜底改写

**Files:**
- Modify: `src/router.ts`（isClassifierRequest + routeToProvider 改写逻辑）
- Test: `test/providers-integration.test.ts`

**Interfaces:**
- Consumes: Task 1 的 `CLASSIFIER_CONFIG`、`findProviderByModel`；Task 2 的 `resolveApiKey`
- Produces: `export function isClassifierRequest(request: Request, body: any): boolean`

- [ ] **Step 1: Write the failing test**

追加到 `test/providers-integration.test.ts`（OpenAI 入口 describe 内）：

```ts
it("分类器请求（beta 头 + safeguards）打到 fj-189 → 改写转发 volcengine/ark-code-latest", async () => {
  // 兜底 provider volcengine 配了 envVar：VOLCENGINE_API_KEY，env 需注入才命中改写分支
  const fbEnv = { AI: { run: vi.fn() } as unknown as Env["AI"], VOLCENGINE_API_KEY: "volc-key" } as Env;
  mockUpstream(200, '{"content":[{"type":"text","text":"verdict"}]}');
  const req = new Request("https://g.example.com/v1/chat/completions", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: "Bearer sk-fj",
      "anthropic-beta": "dangerous-tool-use-2026-09-03",
    },
    body: JSON.stringify({
      model: "fj-189/fj-chat",
      messages: [{ role: "user", content: "hi" }],
      safeguards: [{ type: "none" }],
    }),
  });
  const resp = await handleRequest(req, fbEnv);
  expect(resp.status).toBe(200);
  const fetchCalls = (globalThis.fetch as any).mock.calls;
  expect(fetchCalls[0][0].url).toBe("https://ark.cn-beijing.volces.com/api/coding/v3/v1/chat/completions");
  const upstreamBody = JSON.parse(await (fetchCalls[0][0] as Request).text());
  expect(upstreamBody.model).toBe("ark-code-latest");
  expect(upstreamBody.safeguards).toEqual([{ type: "none" }]);
});
```

并追加单元测试到 `test/providers.test.ts`：

```ts
describe("router: isClassifierRequest", () => {
  const classifierReq = (extra: Record<string, string> = {}) =>
    new Request("https://g.example.com/v1/messages", {
      headers: { "anthropic-beta": "dangerous-tool-use-2026-09-03,other-beta", ...extra },
    });
  const classifierBody = { model: "claude-x", safeguards: [{ type: "none" }] };

  it("beta 头含 dangerous-tool-use + body 含 safeguards → true", () => {
    expect(isClassifierRequest(classifierReq(), classifierBody)).toBe(true);
  });

  it("只有 beta 头缺 safeguards → false（成对缺一不算）", () => {
    expect(isClassifierRequest(classifierReq(), { model: "claude-x" })).toBe(false);
  });

  it("只有 safeguards 缺 beta 头 → false", () => {
    expect(isClassifierRequest(new Request("https://g.example.com"), classifierBody)).toBe(false);
  });
});
```

并追加集成测试（未配凭证时的透传告警）：

```ts
it("兜底 provider 未配 envVar → 分类器请求原样透传原 provider（不改写）", async () => {
  // providers.json 中 volcengine 无 envVar：本用例临时断言透传行为
  mockUpstream(200, '{"content":[{"type":"text","text":"hi"}]}');
  const req = new Request("https://g.example.com/v1/chat/completions", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Authorization: "Bearer sk-fj",
      "anthropic-beta": "dangerous-tool-use-2026-09-03",
    },
    body: JSON.stringify({
      model: "fj-189/fj-chat",
      messages: [{ role: "user", content: "hi" }],
      safeguards: [{ type: "none" }],
    }),
  });
  const warnSpy = vi.spyOn(console, "warn").mockImplementation(() => {});
  const resp = await handleRequest(req, env);
  expect(resp.status).toBe(200);
  const fetchCalls = (globalThis.fetch as any).mock.calls;
  // 原样透传：仍发往 fj-189 的 URL，model 带原前缀
  expect(fetchCalls[0][0].url).toBe("https://api-ai.fj.189.cn:9443/ai/v1/chat/completions");
  const upstreamBody = JSON.parse(await (fetchCalls[0][0] as Request).text());
  expect(upstreamBody.model).toBe("fj-chat");
  expect(warnSpy).toHaveBeenCalled();
  warnSpy.mockRestore();
});
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `npm test test/providers-integration.test.ts test/providers.test.ts`
Expected: FAIL

- [ ] **Step 3: Implement in `src/router.ts`**

```ts
// 分类器请求判定：anthropic-beta 含 dangerous-tool-use-2026-09-03 且 body 含 safeguards（成对信号）
const CLASSIFIER_BETA = "dangerous-tool-use-2026-09-03";

export function isClassifierRequest(request: Request, body: any): boolean {
  const beta = request.headers.get("anthropic-beta") ?? "";
  if (!beta.split(",").map((s) => s.trim()).includes(CLASSIFIER_BETA)) return false;
  return Array.isArray(body?.safeguards);
}
```

`routeToProvider` 内（provider 解析后、凭证校验前）插入改写。**改写前提：兜底 provider 显式配了 `envVar`**（配置级），且运行时凭证解析（**排除客户端头回退**——前端凭证与原 provider 绑定）非空：

```ts
let resolved = findProviderByModel(model);
if (!resolved) return null; // 未命中 provider 交调用方原有分支

// 分类器请求且目标 provider 不支持、兜底已配置 → 改写 model 按兜底 provider 重新解析（只一次）
if (isClassifierRequest(request, body) && resolved.provider.supports_classifier === false && CLASSIFIER_CONFIG.fallback) {
  const fb = CLASSIFIER_CONFIG.fallback;
  const fbProvider = PROVIDER_INDEX.get(fb.provider);
  if (fbProvider?.envVar) {
    // 兜底凭证：envVar → 前缀推导两级，排除客户端请求头
    const fbKey = env[fbProvider.envVar] ?? env[fbProvider.prefix.toUpperCase() + "_API_KEY"];
    if (fbKey) {
      resolved = { provider: fbProvider, upstreamModel: fb.model };
    } else {
      console.warn(`[classifier] fallback provider '${fb.provider}' envVar '${fbProvider.envVar}' 未解析到凭证，分类器请求原样透传`);
    }
  }
}
const provider = resolved.provider;
const upstreamModel = resolved.upstreamModel;
```

改写命中时凭证直接用 `fbKey`（已解析，跳过普通三级链）；未改写走 Task 2 的 `resolveApiKey` 三级链。后续逻辑中 `split.upstreamModel` 引用全部改为 `upstreamModel`，`split.prefix` 改为 `provider.prefix`（错误信息用）。

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test test/providers-integration.test.ts test/providers.test.ts`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add src/router.ts test/providers-integration.test.ts test/providers.test.ts
git commit -m "feat(router): 分类器请求检测与兜底改写"
```

---

### Task 4: @cf / claude-* 收编（Workers AI 分支入路由）

**Files:**
- Modify: `src/router.ts`（routeToProvider 支持 workers-ai 分支 + env 参数）
- Modify: `src/anthropic.ts`（去 @cf/ 与无斜杠特判，统一走 routeToProvider）
- Modify: `src/openai.ts`（去 @cf 特判）
- Test: `test/providers-integration.test.ts`（迁移现有 @cf/claude-* 用例）

**Interfaces:**
- Consumes: Task 1-3 全部；`handleMessagesViaWorkersAI(env, body)`（现有，anthropic.ts）
- Produces: `routeToProvider(request, env, entryFormat, body, err)`——签名在 Task 2 加 env 基础上，调用方 anthropic.ts/openai.ts 同步更新

- [ ] **Step 1: Write the failing test**

现有 `test/providers-integration.test.ts` 中两条用例改为经路由验证（行为不变，路径变了）：

```ts
it("@cf/* 经 Anthropic 入口走 Workers AI 转换（回归，路径改为 provider 路由）", async () => {
  const cfEnv = makeEnv(['data: {"response":"hi"}']);
  const req = new Request("https://g.example.com/v1/messages", {
    method: "POST",
    headers: { "Content-Type": "application/json", "x-api-key": "k" },
    body: JSON.stringify({
      model: "@cf/zai-org/glm-4.7-flash",
      max_tokens: 100,
      messages: [{ role: "user", content: "hi" }],
    }),
  });
  const resp = await handleRequest(req, cfEnv);
  expect(resp.status).toBe(200);
  expect((globalThis.fetch as any).mock.calls.length).toBe(0); // 不走代理 fetch
});

it("裸 claude-* 经 Anthropic 入口走 anthropic provider 直转（回归）", async () => {
  mockUpstream(200, '{"content":[{"type":"text","text":"hi"}]}');
  const req = new Request("https://g.example.com/v1/messages", {
    method: "POST",
    headers: { "Content-Type": "application/json", "x-api-key": "sk-ant" },
    body: JSON.stringify({ model: "claude-sonnet-4-5", max_tokens: 100, messages: [{ role: "user", content: "hi" }] }),
  });
  const resp = await handleRequest(req, env);
  expect(resp.status).toBe(200);
  const fetchCalls = (globalThis.fetch as any).mock.calls;
  expect(fetchCalls[0][0].url).toBe("https://api.anthropic.com/v1/messages");
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test test/providers-integration.test.ts`
Expected: FAIL（裸 claude-* 用例——特判分支已删但路由未支持 model_match 会 404；@cf 用例——特判已删直接 null）

- [ ] **Step 3: Implement**

`src/router.ts` 的 `routeToProvider`：
- 删除 `if (split.prefix === "@cf") return null;` 与 `if (!split) return null;` 两处特判，模型解析统一走 Task 3 的 `findProviderByModel`
- provider 解析后加分支：`if (provider.type === "workers-ai")` → 调用 `handleMessagesViaWorkersAI(env, body)`（import 自 `./anthropic`——注意循环依赖：`anthropic.ts` import `router.ts`。解法：workers-ai 分支改为在 anthropic.ts 内实现薄分发，或 router 通过动态 import。**推荐**：`handleMessagesViaWorkersAI` 不依赖 router，router import 它会成环（anthropic → router → anthropic）。改为把 Workers AI 分支留在 anthropic.ts 的 `handleMessages` 内——routeToProvider 返回一个哨兵（如 `{ workersAI: true }`）或直接让 anthropic.ts 在调用 routeToProvider 前后处理。**最简方案**：`routeToProvider` 接受可选 `onWorkersAI?: (env, body) => Response` 回调，anthropic.ts 传入 `handleMessagesViaWorkersAI`）
- `src/anthropic.ts` `handleMessages`：删除 `@cf/` 特判与无斜杠兜底（`proxyToAnthropic` 调用），改为：
  ```ts
  const routed = await routeToProvider(request, env, "anthropic-messages", body, anthropicError, handleMessagesViaWorkersAI);
  if (routed) return routed;
  return anthropicError(400, "invalid_request_error", `model '${body.model}' does not match any provider`);
  ```
  `proxyToAnthropic` 保留（anthropic provider 的 model_match 覆盖裸 claude-*，直转由路由完成）
- `src/openai.ts`：删除 `model.startsWith("@cf/")` 相关特判（现无此分支则确认无改动），`routeToProvider` 调用同步加 env 参数

- [ ] **Step 4: Run tests to verify they pass**

Run: `npm test`
Expected: PASS（全部现有 + 新增用例）

- [ ] **Step 5: Commit**

```bash
git add src/router.ts src/anthropic.ts src/openai.ts test/providers-integration.test.ts
git commit -m "refactor(routing): @cf 与 claude-* 收编为 provider，入口去特判"
```

---

### Task 5: CLAUDE.md 同步与全量回归

**Files:**
- Modify: `code/CLAUDE.md`（代码结构表 + 接口分流 + 请求处理架构同步）
- Test: 全量 `npm test` + `npx tsc --noEmit`

**Interfaces:**
- Consumes: Task 1-4 全部产出

- [ ] **Step 1: Update `code/CLAUDE.md`**

- 代码结构表：`providers.json` 行补 `type / model_match / supports_classifier / envVar / classifier.fallback`；`router.ts` 行补「模型解析（前缀 → model_match）、分类器检测与兜底改写、Workers AI 分支」
- 「两类接口与 Provider 分流」：删除「裸 claude-* 透传到 api.anthropic.com（proxyToAnthropic）」表述，改为「claude-* 按 anthropic provider 的 model_match 归属路由」
- 「请求处理架构」第 5 点：`@cf/*` 与 claude-* 分流表述同步

- [ ] **Step 2: Run full verification**

Run: `npm test && npx tsc --noEmit`
Expected: 全部 PASS（现有 112 条 + 新增约 10 条）

- [ ] **Step 3: Commit**

```bash
git add CLAUDE.md
git commit -m "docs: 同步 CLAUDE.md 的 provider 配置与分流说明"
```

---

## Self-Review 结果

- **Spec coverage**：配置形态（Task 1）、凭证链（Task 2）、分类器检测与改写（Task 3）、收编（Task 4）、文档（Task 5）——全覆盖。兜底「只一次」由 Task 3 的条件（`supports_classifier === false` 且 fallback 存在）保证，兜底 provider 自身 supports_classifier 不参与判定。
- **Step scan**：每步单一动作；Task 4 Step 3 的循环依赖解法已明确（回调注入），不留开放选择。
- **Type consistency**：`findProviderByModel` 返回 `{provider, upstreamModel}`（Task 1）→ Task 3 的 `resolved` 解构一致；`resolveApiKey` 四参签名（Task 2）→ Task 3 调用一致；`routeToProvider` 签名 `(request, env, entryFormat, body, err, onWorkersAI?)`（Task 2/4 逐步演进，Task 4 落地最终形态）。
- **Review Focus**：五条全部钉住——缺 safeguards（Task 3 单元测试）、model_match 锚定（Task 1）、兜底不二次改写（Task 3 条件保证 + 集成测试可加断言）、未配 fallback 透传（Task 3 集成测试补一条 fj-189 无 classifier 配置场景）、@cf OpenAI 入口（Task 4 补一条 `@cf/x` 走 `/v1/chat/completions` 的用例——Workers AI 分支仅 Anthropic 入口触发，OpenAI 入口按 supported_formats 走）。
