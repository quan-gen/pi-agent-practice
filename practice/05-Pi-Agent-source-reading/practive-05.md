# 实践课5：Pi Agent 源码泛读与功能定位

- 姓名：付悰安
- 学号：202430224087
- 小组：Team-Kawhi
- 小组代码仓库：https://github.com/Team-Kawhi/pi-hunnu-2026
- 分析所用源码：`D:\github\pi-hunnu-2026`，提交 `c3cc91632d0a1950fb122605b190233f2aa0006e`，本地构建产物版本 `1.5.2`

## 一、实验准备

在工作目录 `C:\Users\lenovo\WorkBuddy\2026-12-16-14-33-53\p5-demo` 创建 `handoff.txt`，写入两行，其中随机标识采用本组的 `kawhi-286`：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile kawhi-286
```

同目录放有尚未写启动说明的 `README.md`。A 阶段提问只给出文件名，没有在提问中透露启动命令。

## 二、任务 A：单轮交互与工具调用

### 1. 实际运行记录

使用本地构建的 Pi 在项目目录新建会话运行：

```powershell
node D:\github\pi-hunnu-2026\packages\coding-agent\dist\cli.js --print --provider deepseek --model deepseek-v4-pro '请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。'
```

实际回复（stdout）：

```text
待办：补充 README 的启动说明

启动命令：npm run demo -- --profile kawhi-286
```

同一轮的 `[P4]` 日志（stderr，来自本地 `agent-loop.ts` 的调试输出）按出现顺序为：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

因此这次用户输入共发生 **2 次模型调用**、**1 次 `read` 工具执行**。

翻查本次写入的会话文件 `C:\Users\lenovo\.pi\agent\sessions\--C--Users-lenovo-WorkBuddy-2026-12-16-14-33-53-p5-demo--\2026-12-16T08-48-32-279Z_01a27e09-f816-7085-b6d5-e4a7aeff1613.jsonl`（13144 字节），条目顺序为：

```text
session / model_change / thinking_level_change
message role=system
message role=user          → “请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。”
message role=assistant     → thinking + toolCall: read({ "path": "handoff.txt", "offset": null, "limit": null })
message role=toolResult    → toolName=read, isError=false, content="待办：补充 README 的启动说明\n启动命令：npm run demo -- --profile kawhi-286\n"
message role=assistant     → text: 待办与启动命令的最终回复
```

### 2. 图 1：单轮工具调用的代码级时序图

![图1 单轮工具调用的代码级时序图](images/图1-单轮工具调用代码级时序图.png)

> 图中五条职责生命线为：用户、交互与会话层、Agent 执行层、模型请求层、`read` 工具；最右侧“远端 DeepSeek 服务”仅用于标出模型请求层的网络边界。可编辑源文件：`图1-单轮工具调用代码级时序图.mmd`。

### 3. 调用路径与源码核对

- **输入入口**：`packages/coding-agent/src/modes/interactive/interactive-mode.ts` 的 `setupEditorSubmitHandler()`（第 3324 行）设置 `this.defaultEditor.onSubmit`（第 3325 行）。`run()` 主循环通过 `const userInput = await this.getUserInput()`（第 1294 行）取到输入，再执行 `await this.session.prompt(userInput)`（第 1296 行）。`--print` 模式走的是同一套 `AgentSession.prompt()` 入口，只是输入来自命令行参数。
- **会话层到 Agent**：`AgentSession.prompt()`（`packages/coding-agent/src/core/agent-session.ts` 第 2175 行）先执行 `_preparePrompt()`（第 2204 行），随后进入 `_startRun()`（第 1956 行），最终调用 `this.agent.prompt(messages)`（第 1982 行）。
- **Agent 执行层**：`Agent.prompt()`（`packages/agent/src/agent.ts` 第 382 行）经 `runPromptMessages()`（第 441 行）调用 `runAgentLoop()`（`packages/agent/src/agent-loop.ts` 第 111 行），进入 `runLoop()`（第 172 行）。第 1 轮中 `currentContext.messages` 只有本次用户消息。
- **模型请求层**：`streamAssistantResponse()`（`agent-loop.ts` 第 391 行）先经 `convertToLlm()` 生成 `llmContext`，再调用 `streamFunction(config.model, llmContext, { ... })`（第 414 行）。`coding-agent` 的 `createAgentSession()` 注入的 `streamFn`（`packages/coding-agent/src/core/sdk.ts` 第 412 行）调用 `modelRuntime.streamSimple(model, context, requestOptions)`（第 422 行）。DeepSeek provider（`packages/ai/src/providers/deepseek.ts`）声明 `baseUrl: "https://api.deepseek.com"` 并复用 `openAICompletionsApi()`，请求最终由 `openai-completions.ts` 第 385 行的 `client.chat.completions.create(params, requestOptions).withResponse()` 发往远端模型服务并返回流式响应。第 1 轮响应中的 `toolCall` 是 `read({ path: "handoff.txt", offset: null, limit: null })`。
- **工具执行与 `read` 的文件读取方式**：`runLoop()` 在第 268 行用 `message.content.filter((c) => c.type === "toolCall")` 找出工具调用，在第 279 行调用 `executeToolCalls()`。单个调用最终在第 837 行执行 `prepared.tool.execute(id, args, signal, ...)`。`read.ts` 中 `createReadToolDefinition().execute()`（第 245 行）完成 `resolveReadPathAsync()` 和 `ops.access()` 后进入文本分支；本次 `offset = null`、`limit = null`，满足第 122 行 `isStreamableRange(offset, limit)`（两者都允许为 `undefined`），且默认 `ops.createReadStream` 存在，所以实际走第 301–307 行的 `selectLinesFromStream(ops.createReadStream(absolutePath, { signal }), startLine, limit, signal)`，而不是第 308 行 `selectLinesFromBuffer(await ops.readFile(...))` 的整文件缓冲分支。`readLocalFileChunks()`（第 81–88 行）通过 `fsOpen` 与 `handle.createReadStream({ end, autoClose: false })` 分块产出 `Uint8Array`，再由 `selectLinesFromStream()` 逐块解码取行。**结论：本次是流式分块读取。**
- **工具结果回到上下文**：工具结果以 `ToolResultMessage`（`role: "toolResult"`, `isError: false`）形式在 `agent-loop.ts` 第 284 行被 push 进 `currentContext.messages`，第 285 行打印 `[P4] 工具结果已加入上下文`；之后 `runLoop()` 进行第 2 轮，`streamAssistantResponse()` 在第 413 行打印 `[P4] Agent 即将请求模型` 并再次调用 `streamFunction()`。此时 `llmContext.messages` 包含 user 消息、带 `toolCall` 的 assistant 消息和刚加入的 `toolResult`，模型据此写出最终回复。
- **显示回复**：`streamAssistantResponse()` 在处理流事件时于第 448 行发出 `message_update`（`agent-loop.ts` 第 459 行附近亦处理流式更新），结束时在第 466/479 行发出 `message_end`。`AgentSession` 在 `_handleAgentEvent()` 中把事件发出；交互层在 `subscribeToAgent()`（`interactive-mode.ts` 第 3525 行）中订阅并进入 `handleEvent()`（第 3531 行）。`case "message_update"`（第 3649 行）调用 `streamingComponent.updateContent(this.streamingMessage, true)` 并 `ui.requestRender()`，用于实时显示流式文本/工具卡片；`case "message_end"`（第 3685 行）在 assistant 消息结束时再执行 `updateContent(..., false)` 与 `requestRender()`，用户在这一步看到完整最终回复。

## 三、任务 B：恢复上次会话，继续写 README

A 阶段结束后退出 Pi，在同一个项目目录 `p5-demo` 下做两组对照。两次提问完全相同：

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

### 1. 恢复原会话（`-c`）

```powershell
node D:\github\pi-hunnu-2026\packages\coding-agent\dist\cli.js -c --print --provider deepseek --model deepseek-v4-pro '接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。'
```

- `-c` 重新打开的就是 A 阶段那个会话文件（`…08-48-32-279Z_01a27e09-f816-7085-b6d5-e4a7aeff1613.jsonl`）；恢复后新消息追加到同一文件，大小从 **13144 字节变为 15136 字节**，没有产生第二个会话文件。
- stderr 只有一条 `[P4] Agent 即将请求模型`，**没有** `[P4] 工具结果已加入上下文`，说明本次没有调用工具。
- 实际回复（stdout）：

````text
README 启动说明草稿：

---

## 启动

在项目根目录执行以下命令启动演示：

```bash
npm run demo -- --profile kawhi-286
```

---

说明：以上命令直接取自交接单（handoff.txt）中的「启动命令」字段，未做任何改动。交接单中未提供其他启动相关细节（如环境变量、前置依赖安装、端口等），如 README 需要更完整的说明，需要你补充这些信息。
````

回复包含 A 阶段从 `handoff.txt` 读到的完整命令 `npm run demo -- --profile kawhi-286`，且本次没有再读文件，说明它使用了从会话文件恢复的历史消息。

### 2. 新建会话

不退出上下文模型，另起一个独立 Pi 进程且**不加 `-c`**（等价于在交互界面输入 `/new`）：

```powershell
node D:\github\pi-hunnu-2026\packages\coding-agent\dist\cli.js --print --provider deepseek --model deepseek-v4-pro '接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。'
```

- 生成了新的会话文件 `…08-49-15-399Z_01a27e0a-a086-70dc-9664-0f4922595489.jsonl`（14057 字节），内容只有新的 system、本次 user 消息和 assistant 回复，**没有** A 阶段的 `handoff.txt` 工具结果。
- stderr 同样只有一条 `[P4] Agent 即将请求模型`，没有工具结果日志，说明也没有调用工具。
- 实际回复（stdout）：

```text
我无法完成这项起草，原因如下：

这次会话里没有可用的交接单内容或"上次的待办"信息。我能看到的只有当前工作目录路径（`C:/Users/lenovo/WorkBuddy/2026-12-16-14-33-53/p5-demo`），但没有任何启动命令、项目脚本或交接记录。

按你的要求（只用本次会话已有信息、不调用工具），**启动命令在本会话中是缺失的**，所以我不能凭空编造一条 README 启动说明。

如果你把交接单里的启动命令贴给我（或者允许我读取项目里的交接单 / README / package.json 等文件），我就能立刻帮你起草这条说明。
```

### 3. 图 2：恢复旧会话和新建会话的对照图

![图2 恢复旧会话与新建会话对照图](images/图2-恢复旧会话与新建会话对照图.png)

> 可编辑源文件：`图2-恢复旧会话与新建会话对照图.mmd`。

### 4. 对比结果

| 项目 | 恢复旧会话（`-c`） | 新建会话（等价 `/new`） |
|---|---|---|
| 会话文件 | 继续写 A 的同一文件（13144 → 15136 字节） | 新建独立文件（14057 字节） |
| 会话历史 | 包含 A 阶段的 user 提问、assistant toolCall、toolResult（`handoff.txt` 全文）和 assistant 回答 | 聊天历史为空，没有 A 阶段任何消息 |
| 发给模型的聊天消息 | A 阶段历史消息 + 本次提问 | 仅本次提问 |
| 是否调用工具 | 否（无工具结果日志） | 否（无工具结果日志） |
| 模型调用次数 | 1 | 1 |
| 是否写出完整启动命令 | 是，写出 `npm run demo -- --profile kawhi-286` | 否，明确说明本会话缺少交接单内容与启动命令 |
| 结论 | 具备跨进程恢复的历史上下文 | 没有历史上下文，必须重新提供信息或读文件 |

### 5. 两条分支的源码依据

- **恢复旧会话（`-c`）**：`packages/coding-agent/src/main.ts` 第 479–480 行：`if (parsed.continue) { return SessionManager.continueRecent(cwd, sessionDir); }`。`SessionManager.continueRecent()`（`session-manager.ts` 第 1811 行）调用 `findMostRecentSession()`（第 750 行）找到最近会话文件并构造 `SessionManager`；构造函数经 `_setSessionFile()`（第 1037 行）调用 `loadEntriesFromFile()`（第 1040 行，定义在第 628 行）把会话文件里的条目全部载入。随后 `createAgentSession()`（`sdk.ts` 第 191 行）执行 `const existingSession = sessionManager.buildSessionContext()`（第 210 行），并把 `existingSession.messages` 直接放进 `new Agent({ initialState: { ..., messages: existingSession.messages } })`（第 403–410 行）。因此恢复后的 `Agent` 一开始就带着 A 阶段全部消息，后续 `AgentSession.prompt()` → `_startRun()` → `this.agent.prompt(messages)` 生成请求时，这些历史消息会和本次提问一起发给模型。
- **新建会话（`/new`）**：交互层 `setupEditorSubmitHandler()` 中对 `text === "/new"` 的分支（`interactive-mode.ts` 第 3429 行）调用 `handleClearCommand()`（第 3431 行，定义在第 7117 行），后者再调用 `this.runtimeHost.newSession()`（第 7120 行）。`AgentSessionRuntime.newSession()`（`agent-session-runtime.ts` 第 226 行）用 `SessionManager.create(this.cwd, sessionDir)`（第 239 行）创建空的会话管理器并重建运行时。在新会话里调用 `createAgentSession()` 时，`sessionManager.buildSessionContext()` 的 `messages` 为空，`Agent` 的历史消息也就为空，因此发给模型的 `llmContext.messages` 只有本次提问。
- **共同路径与差别**：两种情况下，后续提问都会经过 `AgentSession.prompt()` → `_startRun()` → `agent.prompt(messages)` → `Agent.runPromptMessages()` → `runAgentLoop()` → `streamAssistantResponse()` → `streamFunction(config.model, llmContext, { ... })`；系统提示和工具定义在两种情况下都存在。唯一关键差别是 `llmContext.messages` 里有没有从会话文件恢复出的 A 阶段消息：恢复分支额外携带了 A 阶段 `read` 返回的 `handoff.txt` 工具结果，所以模型能直接写出 `kawhi-286` 命令；新建分支没有这些消息，模型只能说明缺少命令。

## 四、小结

1. 一次用户输入对应“一轮交互”，内部可以发生多次模型调用：`runLoop()` 在模型返回 `toolCall` 后执行工具、把 `ToolResultMessage` 追加到上下文，再进入下一轮模型请求；本次恰为 2 次模型调用、1 次 `read`。
2. `read` 工具在默认参数（`offset=null, limit=null`）下走 `selectLinesFromStream` + `createReadStream` 的流式分块读取路径，不是整文件缓冲读取。
3. 会话恢复的本质是启动时用 `SessionManager.continueRecent()` / `loadEntriesFromFile()` 把历史条目载入 `Agent.initialState.messages`；`/new` 则通过 `SessionManager.create()` 从空历史开始。B 阶段的实测输出与源码路径相互印证。

## 五、本报告文件说明

- `practive-05.md`：本报告（文件名按作业要求）。
- `images/图1-单轮工具调用代码级时序图.png`：由 `图1-单轮工具调用代码级时序图.mmd` 渲染得到。
- `images/图2-恢复旧会话与新建会话对照图.png`：由 `图2-恢复旧会话与新建会话对照图.mmd` 渲染得到。
- 本实践作业只要求图 1、图 2 两张源码级分析图，未要求终端或运行截图；报告中的命令输出、会话文件大小与 `[P4]` 日志均为本机实际运行所得。
