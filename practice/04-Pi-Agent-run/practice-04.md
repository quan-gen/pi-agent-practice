# 实践课4：Pi Agent 的模型调用与运行流程

- 姓名：付悰安
- 学号：202430224087
- 小组：Team-Kawhi
- 小组角色：组员
- 小组代码仓库：<https://github.com/Team-Kawhi/pi-hunnu-2026>
- 本地仓库目录：`D:\github\pi-hunnu-2026`（分支 `main`，基线提交 `c3cc91632d0a1950fb122605b190233f2aa0006e`）
- 实验模型：`deepseek-v4-pro`（provider：`deepseek`）
- 实验环境：Windows、PowerShell、Pi `1.5.2`

本次实验在实践课 3 已构建的本地源码基础上，给 Agent 循环插入两行日志，重新编译，并通过“直接问答”和“读取文件”两次新会话观察模型请求、工具执行和工具结果进入上下文的顺序。

## 一、源码修改（任务一）

修改文件：`packages/agent/src/agent-loop.ts`。

### 1. 在模型调用前打印日志

位置：`streamAssistantResponse` 函数，当前文件第 413 行。在 `const response = await streamFunction(...)` 上方插入：

```ts
console.error("[P4] Agent 即将请求模型"); // 新增
const response = await streamFunction(config.model, llmContext, {
```

插入后，每次 `streamAssistantResponse` 走到准备把 `llmContext` 交给 `streamFunction` 的位置，就会向 stderr 打印一次该日志。

![S1 模型调用前的日志](images/S1-model-call-log.png)

*图 S1：`packages/agent/src/agent-loop.ts` 第 406–420 行；绿色标记的第 413 行为新增日志，其下方紧接第 414 行原有的 `await streamFunction(...)` 调用。*

### 2. 在工具结果加入上下文后打印日志

位置：`runLoop` 函数中处理 `toolResults` 的 `for` 循环，当前文件第 285 行。在 `currentContext.messages.push(result);` 下方插入：

```ts
for (const result of toolResults) {
	currentContext.messages.push(result);
	console.error("[P4] 工具结果已加入上下文"); // 新增
	newMessages.push(result);
}
```

这条日志位于循环内部，每向 `currentContext.messages` 写入一条工具结果就打印一次。

![S2 工具结果写入后的日志](images/S2-tool-result-log.png)

*图 S2：`packages/agent/src/agent-loop.ts` 第 278–292 行；绿色标记的第 285 行位于 `for (const result of toolResults)` 内，紧跟在第 284 行 `currentContext.messages.push(result);` 之后。*

### 3. 实际源码差异

在仓库中执行 `git diff -- packages/agent/src/agent-loop.ts` 得到的改动：

```diff
diff --git a/packages/agent/src/agent-loop.ts b/packages/agent/src/agent-loop.ts
index 24497b29b..1260cb7d2 100644
--- a/packages/agent/src/agent-loop.ts
+++ b/packages/agent/src/agent-loop.ts
@@ -282,6 +282,7 @@ async function runLoop(
 
 				for (const result of toolResults) {
 					currentContext.messages.push(result);
+					console.error("[P4] 工具结果已加入上下文"); // 新增
 					newMessages.push(result);
 				}
 			}
@@ -409,6 +410,7 @@ async function streamAssistantResponse(
 	const resolvedApiKey =
 		(config.getApiKey ? await config.getApiKey(config.model.provider) : undefined) || config.apiKey;
 
+	console.error("[P4] Agent 即将请求模型"); // 新增
 	const response = await streamFunction(config.model, llmContext, {
 		...config,
 		apiKey: resolvedApiKey,
```

两处都使用 `console.error`，内容只写到终端 stderr，用来观察运行轨迹；不会作为普通对话文本发送给模型，也不改变原来的模型调用与工具调用逻辑。

## 二、重新编译并启动（任务二）

### 1. 执行构建

在根目录 `D:\github\pi-hunnu-2026`（包含根 `package.json`）中执行：

```powershell
npm run build
$LASTEXITCODE
```

构建开始时出现 `npm warn Unknown project config "min-release-age-exclude"`，与任务四相同，只是警告；随后 npm 执行 `pi-monorepo@0.0.3` 的 `build` 脚本，按顺序进入 `telemetry`、`schema`、`chord`、`tui`、`codemode`、`mcp`、`ai`、`durable`、`env`、`agent`、`coding-agent` 各子包构建。

构建末尾显示 `@earendil-works/pi-coding-agent@1.5.2 copy-assets` 正在复制交互主题、资源、导出模板等文件，最终输出：

```text
Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)
```

紧接着执行 `$LASTEXITCODE` 输出 `0`，说明本次构建命令成功结束，`dist/` 中的编译产物已经包含刚才插入的两行日志。

![S3a 执行 npm run build](images/S3a-build-start.png)

*图 S3a：在仓库根目录执行 `npm run build`，npm 开始运行 `pi-monorepo@0.0.3 build` 脚本并进入各子包。*

![S3b 构建结束与退出码](images/S3b-build-end-exitcode.png)

*图 S3b：`copy-assets` 阶段输出、`Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)`，以及 `$LASTEXITCODE` 返回 `0`。*

### 2. 启动编译产物

按任务要求直接运行构建后的 CLI 入口：

```powershell
node .\packages\coding-agent\dist\cli.js
```

窗口成功打开 Pi 交互界面（窗口标题为 `π - pi-hunnu-2026`），加载了当前目录配置 `AGENTS.md`、Skills（`add-llm-provider`、`github-work`、`interactive-testing`、`release`）、Prompts（`/cl`、`/deslop` 等）和 Extensions（`import-repro.ts`、`pi-web-access:dist`、`prompt-url-widget.ts`、`redraws.ts`、`tps.ts`）。界面显示有 `1.10.0` 新版本提示，本次没有执行 `pi update`，继续使用当前仓库构建的 `1.5.2`。底部状态栏显示当前目录为 `D:\github\pi-hunnu-2026 (main)`，模型为 `deepseek-v4-pro · high`。

补充用本机构建产物确认入口版本：

```powershell
node .\packages\coding-agent\dist\cli.js --version
$LASTEXITCODE
```

输出为 `1.5.2`，退出码 `0`，与 `packages/coding-agent/package.json` 的版本一致。

![S4 Pi 交互界面](images/S4-pi-interface.png)

*图 S4：通过 `node .\packages\coding-agent\dist\cli.js` 启动后的 Pi 交互界面，底部显示仓库目录与 `deepseek-v4-pro · high`。*

![S4 编译产物入口版本确认](images/S4-cli-entry-version.png)

*图 S4-补充：`node .\packages\coding-agent\dist\cli.js --version` 返回 `1.5.2`、退出码 `0`（本机实际输出）。*

## 三、两次会话对比（任务三）

在仓库根目录创建 `practice4.txt`，文件内容为一行：

```text
实验代号：P4-KAWHI-7788
```

两次会话都使用新会话、同一模型 `deepseek-v4-pro`，均在 Pi 交互界面中直接输入自然语言指令，观察界面中的工具执行块、统计信息、最终回复和终端里 `[P4]` 日志。

### 会话 A：直接问答

**输入指令：**

```text
请直接用一句话解释什么是 Git 分支。
```

**实际记录：**

- 是否调用工具：否，界面没有出现任何工具执行记录；
- 可见日志：`[P4] Agent 即将请求模型`（1 条）；没有出现 `[P4] 工具结果已加入上下文`；
- 模型调用轮数：1 轮；
- 模型回复：`Git 分支是仓库中一条可独立提交、切换和合并的代码演进线，本质上是一个指向某次提交的可移动指针。`
- 界面统计：TPS 24.4 tok/s，out 58，in 39，cache r/w 6,556/0，total 6,753，2.4s；底部 `↑39 ↓58 … $0.001`。

**日志顺序：**

```text
[P4] Agent 即将请求模型
```

![S5 会话A直接问答](images/S5-session-a-direct-qa.png)

*图 S5：会话 A 的指令、模型显示的回答、统计信息，以及界面底部出现的 `[P4] Agent 即将请求模型`。*

### 会话 B：读取文件

**输入指令：**

```text
请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。
```

**实际记录：**

- 是否调用工具：是，界面出现工具执行块 `read practice4.txt`，只读取一次；
- 模型回复：`实验代号是 P4-KAWHI-7788。`
- 界面统计：TPS 28.3 tok/s，out 93，in 344，cache r/w 13,312/0，total 13,749，3.3s；底部 `↑93 ↓151 … $0.002`；
- 模型调用轮数：2 轮（第一轮模型决定调用 `read`，读取完成后第二轮模型根据工具结果回答）；
- 工具结果数量：1 条；
- 截图中可见的日志（按出现顺序）：

```text
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

按源码中两处日志的位置，会话 B 完整的日志顺序为：

```text
[P4] Agent 即将请求模型        ← 第 1 轮：工具调用前请求模型
[P4] 工具结果已加入上下文      ← read 结果 push 进 currentContext.messages 之后
[P4] Agent 即将请求模型        ← 第 2 轮：带上工具结果再次请求模型
```

说明：S6 截图从提示词所在位置开始，展示了工具执行之后的两条日志；第一条“Agent 即将请求模型”发生在 `read` 工具调用之前，已经被上滚区域截去，因此不在这一屏的可见范围内。结合第 413 行代码位置和第一轮模型返回了 `read` 工具调用这一事实，首条必然已经输出，完整顺序如上。

![S6 会话B读取文件](images/S6-session-b-read-file.png)

*图 S6：会话 B 的指令、`read practice4.txt` 工具执行记录、返回的实验代号 `P4-KAWHI-7788`，以及两条 `[P4]` 日志。*

### 对比小结

| 对比项 | 会话 A：直接问答 | 会话 B：读取文件 |
|---|---|---|
| 输入指令 | 请直接用一句话解释什么是 Git 分支。 | 请用 `read` 工具读取当前目录的 `practice4.txt`，并告诉我文件中的实验代号。 |
| 是否调用工具 | 否 | 是，调用 `read` 读取 `practice4.txt` 一次 |
| `[P4]` 日志（按顺序） | `Agent 即将请求模型` | `Agent 即将请求模型` → `工具结果已加入上下文` → `Agent 即将请求模型` |
| 日志条数 | 1 条（请求模型 1、工具结果 0） | 3 条（请求模型 2、工具结果 1） |
| 模型调用轮数 | 1 轮 | 2 轮 |
| 工具结果条数 | 0 | 1 |
| 最终回复 | Git 分支是仓库中一条可独立提交、切换和合并的代码演进线，本质上是一个指向某次提交的可移动指针。 | 实验代号是 P4-KAWHI-7788。 |

## 四、运行流程分析

### 1. 会话 A 为什么只有一条日志

“请直接用一句话解释什么是 Git 分支”只需要模型用已有知识回答，不需要读取本地文件或执行命令。

1. `coding-agent` 把用户输入送入 `agent` 的 `runLoop`，会话上下文经过 `convertToLlm`、`normalizeContext` 转换为 `llmContext`；
2. `streamAssistantResponse` 在第 413 行打印 `[P4] Agent 即将请求模型`，随后调用 `streamFunction(config.model, llmContext, ...)`；
3. 远程模型直接流式返回文本回答，`AssistantMessage` 中没有 `toolCall`；
4. `runLoop` 检查 `toolCalls` 为空，不进入工具执行分支，不会打印 `[P4] 工具结果已加入上下文`，循环结束；
5. 因此会话 A 只有 1 轮模型请求、1 条请求日志，界面直接显示最终回复。

### 2. 会话 B 的两轮循环

1. 第一轮请求：`streamAssistantResponse` 打印 `[P4] Agent 即将请求模型`，把用户指令和可用工具定义（包括 `read`）送到模型。此时模型还没有看到 `practice4.txt` 的内容。
2. 模型返回的不是最终文本，而是带 `toolCall` 的 `AssistantMessage`：工具名为 `read`，参数指向 `practice4.txt`。远程模型只能生成“调用 read”的结构化指令，本身不能访问本机磁盘。
3. `runLoop` 发现 `toolCalls` 非空，调用 `executeToolCalls`。本地 `agent` 运行时根据上下文中的工具定义调度 `read` 工具；`read` 由 `coding-agent` 提供（`packages/coding-agent/src/core/tools/read.ts`，使用 `fs/promises` 读取本地文件），真正打开并读取了当前目录的 `practice4.txt`，得到文件内容 `实验代号：P4-KAWHI-7788`。
4. 工具执行结果被封装成 `ToolResultMessage`。在 `runLoop` 的 `for (const result of toolResults)` 中，先执行 `currentContext.messages.push(result)` 把工具结果写回上下文，紧接着第 285 行打印 `[P4] 工具结果已加入上下文`。
5. 循环继续进入下一轮：`streamAssistantResponse` 再次执行，第 413 行打印第二条 `[P4] Agent 即将请求模型`，把更新后的上下文交给模型。
6. 这一轮的模型已经能读到 `read` 返回的文件内容，因此直接给出最终回复“实验代号是 P4-KAWHI-7788。”，不再产生新的工具调用，`runLoop` 结束并把文本流式显示到界面。

### 3. 回答两个问题

- **谁实际读了文件？** 是本地 Pi 的 `read` 工具。`coding-agent` 提供 `read` 工具实现，`agent` 的 `agent-loop` 在 `executeToolCalls` 中调用它读取本机文件系统；远程模型服务只返回了“要调用 `read`、参数为 `practice4.txt`”的 `toolCall`，并没有直接读取文件。
- **下一轮模型请求多带了什么？** 多带了上一轮工具执行产生的 `ToolResultMessage`，其中包含 `practice4.txt` 的文件内容（实验代号 `P4-KAWHI-7788`），以及与之对应的 assistant `toolCall` 消息。模型正是从这条工具结果里得到实验代号，才在第二轮回答出来。对比会话 A 的 1 轮请求，会话 B 因为发生了一次工具调用而多进行一轮模型请求。

## 五、运行流程简图

![Pi Agent 运行流程简图](images/运行流程简图.png)

*图：Pi Agent 一次会话（含一次 read 工具调用）的模块与流程简图；可编辑的 Mermaid 源见同目录 `运行流程简图.mmd`。*

简图对应关系：

- **`coding-agent`（`packages/coding-agent`）**：本地 CLI/TUI 交互入口，接收用户输入、管理会话上下文，并提供 `read` 等工具实现和显示事件；
- **`agent`（`packages/agent`）**：`agent-loop.ts` 中的 `runLoop`、`streamAssistantResponse`、`executeToolCalls`，负责维护 `currentContext.messages`、调用工具、把 `ToolResultMessage` 写回上下文，并在循环中再次请求模型；两处 `[P4]` 日志就在这一层；
- **`ai`（`packages/ai`）**：`modelRuntime.streamSimple` / `streamFunction`，通过 DeepSeek provider（`baseUrl: https://api.deepseek.com`）把 `llmContext` 和工具定义组装成请求，并向本地返回解析后的流式事件与 `AssistantMessage`；
- **远程模型服务**：DeepSeek API 的 `deepseek-v4-pro`，接收 HTTPS 请求，返回文本或 `toolCall`，不直接访问本机文件。

整体顺序：`用户输入 → coding-agent → agent（打印“即将请求模型”）→ ai → 远程模型服务 → 返回 toolCall(read) → agent 调用本地 read 工具读取 practice4.txt → 工具结果写入上下文（打印“工具结果已加入上下文”）→ agent 再次请求模型（打印“即将请求模型”）→ ai → 远程模型服务 → 返回最终文本 → coding-agent 显示回复`。

## 六、截图与文件清单

| 编号 | 文件 | 说明 |
|---|---|---|
| S1 | `images/S1-model-call-log.png` | `agent-loop.ts` 第 413 行模型请求前日志及下方 `await streamFunction(...)` |
| S2 | `images/S2-tool-result-log.png` | `agent-loop.ts` 第 285 行工具结果写入上下文后的日志及 `for` 循环 |
| S3a | `images/S3a-build-start.png` | 根目录执行 `npm run build` 与子包构建链 |
| S3b | `images/S3b-build-end-exitcode.png` | 构建结束输出 `Built ... bundle (84 files, 9.4 MiB)` 与 `$LASTEXITCODE` 为 `0` |
| S4 | `images/S4-pi-interface.png` | 启动 `dist/cli.js` 后的 Pi 交互界面 |
| S4-补充 | `images/S4-cli-entry-version.png` | `node .\packages\coding-agent\dist\cli.js --version` 返回 `1.5.2` |
| S5 | `images/S5-session-a-direct-qa.png` | 会话 A 直接问答、回复与 1 条请求日志 |
| S6 | `images/S6-session-b-read-file.png` | 会话 B 的 `read practice4.txt`、实验代号回复与两条可见日志 |
| 流程简图 | `images/运行流程简图.png`（源：`运行流程简图.mmd`） | coding-agent、agent、ai、远程模型服务及本地 read 工具之间的关系 |

说明：S3a、S3b、S4、S5、S6 为实验时的原始截屏；S1、S2 是按本地修改后 `agent-loop.ts` 的实际行号和内容生成的源码位置图，S4-补充为本地实际运行输出；运行流程简图为依据源码关系绘制的示意图，原始 Mermaid 源文件一并保留。
