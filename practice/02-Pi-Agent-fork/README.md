# 实践课2：组织建仓与源码分析

- 姓名：付悰安
- 学号：202430224087
- 小组：Team-Kawhi
- 小组角色：组员
- 实验环境：Windows、PowerShell
- 重点分析模块：`coding-agent`、`agent`、`ai`、`durable`

## 一、源码获取与版本确认

- 小组组织：Team-Kawhi（<https://github.com/Team-Kawhi>）
- 小组 Pi 仓库：<https://github.com/Team-Kawhi/pi-hunnu-2026>
- 实际 Clone 地址：<https://github.com/Team-Kawhi/pi-hunnu-2026.git>
- 本地源码目录：`D:\github\pi-hunnu-2026`

小组组织仓库主页（基线提交 `c3cc916`）：

![小组组织仓库主页](images/group-repo-page.png)

在 PowerShell 中进入 `D:\github` 目录后执行：

```powershell
git clone --branch main https://github.com/Team-Kawhi/pi-hunnu-2026.git
cd pi-hunnu-2026
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

实际输出确认：

- 当前目录：`D:\github\pi-hunnu-2026`
- `origin` 的 fetch 与 push 地址均为 `https://github.com/Team-Kawhi/pi-hunnu-2026.git`
- 当前分支：`main`
- 当前提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`
- `git status --short` 无输出，工作区干净

![S1 本地仓库来源、分支与提交](images/S1-local-repo-info.png)

`packages` 源码目录（同一基线提交）：

![packages 源码目录](images/source-packages.png)

## 二、构建顺序

项目使用 npm Workspaces 管理 Monorepo，根目录 `package.json` 声明了 `workspaces` 和 `engines.node >= 22.19.0`。默认构建入口是根目录的 `npm run build`，其 `scripts.build` 通过 `cd` 与 `&&` 将各子包依次串联，顺序为：

```text
telemetry → schema → chord → tui → codemode → mcp → ai
→ durable → env → agent → coding-agent
```

`packages/` 下实际共有 12 个包目录，上述 11 个在默认构建链中；`evals` 不参与默认构建，由独立的 `eval`、`eval:host`、`eval:docs` 等脚本调用。

## 三、模块功能、构建产物与依赖分析

下表依据各包的 `package.json`、`README.md`、构建配置和 `src/index.ts` 入口整理；路径均相对于 `packages/<模块>/`。其中 TSC 指 `tsc -p tsconfig.build.json`，产物为 `dist/` 下的 JavaScript 与类型声明文件。

| 模块 | 主要实现功能 | 本模块 build 执行什么、生成什么 | 直接依赖的内部模块 | 依据文件或代码位置 |
|---|---|---|---|---|
| `telemetry` | 与厂商无关的遥测接口约定：`TelemetryContext`、`TelemetrySpan`、跨进程传播、计数器/直方图等指标定义、空实现与内存记录实现 | TSC 编译，生成 `dist/` | 无 | `README.md`；`src/index.ts`（TelemetryContext、InMemoryTelemetryContext、metrics） |
| `schema` | JSON Schema 构造器与校验器：把规则编译为闭包进行高速校验，不使用 `eval`；支持 Draft 7/2020-12，提供 `compile`、`Validator` | TSC 编译，生成 `dist/` | 无 | `README.md`；`src/index.ts`、`src/validator.ts`、`src/builders.ts` |
| `chord` | 跨进程对象与应用运行时：对象契约、宿主与插件、文档、数据存储、任务、链接、插件热重载 | TSC 编译，生成 `dist/` | `schema`、`telemetry` | `README.md`；`src/index.ts`（contracts、host、documents、links、jobs） |
| `tui` | 终端交互界面框架：主屏/副屏渲染、差量渲染、同步输出、编辑器与常用组件、图片与自动补全 | TSC 编译，生成 `dist/`；`build:native:darwin/linux/win32` 为独立原生构建脚本，不在默认链中 | 无 | `README.md`；`src/index.ts`、`src/components/` |
| `codemode` | 在 QuickJS/Wasm 沙箱中执行模型生成的 JavaScript，脚本只能调用注入的工具，嵌套调用不进入主对话上下文 | TSC 编译，生成 `dist/` | 无 | `README.md`；`src/index.ts`、`src/runtime/host.ts` |
| `mcp` | 独立的 MCP 客户端：协议编解码、工具发现与调用，支持 stdio、管道、Streamable HTTP 等传输方式 | TSC 编译，生成 `dist/` | 无 | `README.md`；`src/index.ts`、`src/client.ts`、`src/transports/` |
| `ai` | 统一的多提供商模型调用接口：模型目录、认证解析、流式请求、工具调用、Token/费用统计与凭证存储 | `build` 先执行 `generate-models` 刷新/严格校验模型数据，再执行 `build:offline`（校验模型数据、TSC、清理并复制 `src/providers/data` 到 `dist/providers`），产物为 `dist/` | `schema`、`telemetry` | `package.json` 的 `scripts`；`README.md`；`src/index.ts`、`src/providers/` |
| `durable` | 持久化 Agent 运行时：把会话、模型轮次、工具调用和自定义状态先提交到存储，进程中断后可从中断处恢复 | TSC 编译，生成 `dist/` | `chord`、`ai`、`codemode`、`schema`、`telemetry` | `README.md`；`src/index.ts`、`src/harness/`、`src/session/` |
| `env` | 远程执行环境：通过 SSH 部署 Rust 守护进程，把文件、进程、终端操作放到远端主机执行 | TSC 编译，生成 `dist/`；`build:daemon` 单独调用 Cargo，不在默认链中 | `chord`、`durable` | `README.md`；`src/index.ts`、`src/remote-env.ts`、`src/ssh.ts` |
| `agent` | 有状态 Agent 核心：Agent 循环、工具执行、事件流与状态管理 | TSC 编译，生成 `dist/` | `ai`、`schema` | `README.md`；`src/index.ts`、`src/agent.ts`、`src/agent-loop.ts` |
| `coding-agent` | Pi 编程智能体 CLI：整合会话管理、模型调用、读写编辑与命令工具、TUI、扩展/Skill/Package、RPC 等模式 | `build` 先执行 `build:unbundled`（TSC、给 `dist/cli.js` 与 `dist/rpc-entry.js` 设可执行位、复制主题/图片/HTML 模板资源），再由 `scripts/build-coding-agent-bundle.mjs` 打包；生成 `dist/` 与 `dist/bundle/cli.js`（`bin.pi` 入口）、`dist/bundle/rpc-entry.js` | `agent`、`ai`、`codemode`、`mcp`、`tui` | `package.json` 的 `scripts`、`bin`；`src/index.ts`、`src/cli.ts`、`src/modes/` |

补充：`evals` 是评估工具包，`package.json` 没有 `build` 脚本，使用 Vitest 配置与 `eval:*` 脚本运行，`devDependencies` 中依赖 `ai` 与 `coding-agent`，不在默认构建链中。

## 四、模块层级与依赖关系图

![模块依赖关系图](images/module-dependency-graph.png)

可编辑图源：[模块依赖关系图.mmd](模块依赖关系图.mmd)

```mermaid
flowchart TB
  subgraph BASE["基础层：契约与校验"]
    telemetry["telemetry"]
    schema["schema"]
  end
  subgraph CAP["独立能力层：界面 / 沙箱 / 协议"]
    tui["tui"]
    codemode["codemode"]
    mcp["mcp"]
  end
  subgraph PLAT["平台服务层：对象运行时 / 模型调用"]
    chord["chord"]
    ai["ai"]
  end
  subgraph RUNTIME["运行时与持久层"]
    durable["durable"]
    env["env"]
    agent["agent"]
  end
  subgraph APP["应用层"]
    coding["coding-agent"]
  end
  subgraph EVAL["评估（不在默认构建链）"]
    evals["evals"]
  end

  chord --> schema
  chord --> telemetry
  ai --> schema
  ai --> telemetry
  durable --> chord
  durable --> ai
  durable --> codemode
  durable --> schema
  durable --> telemetry
  env --> chord
  env --> durable
  agent --> ai
  agent --> schema
  coding --> agent
  coding --> ai
  coding --> codemode
  coding --> mcp
  coding --> tui
  evals -.->|devDependencies| ai
  evals -.->|devDependencies| coding
```

**图例与读法**：实线箭头表示 `dependencies` 中声明的直接内部依赖（共 18 条），虚线箭头表示 `devDependencies`（2 条）；所有箭头均由“使用方”指向“被依赖方”。各包均未声明内部 `peerDependencies` 或 `optionalDependencies`。

**层级划分依据**：按“直接依赖深度 + 模块职责”划分。`telemetry`、`schema` 不依赖其他内部包，提供基础契约和校验；`tui`、`codemode`、`mcp` 同样无内部依赖，可独立复用，负责终端界面、代码沙箱和 MCP 协议；`chord`、`ai` 在基础层之上提供对象运行时和模型调用平台能力；`durable`、`env`、`agent` 组合下层能力，分别提供持久化、远程执行和 Agent 循环；`coding-agent` 在最上层把这些能力组装为 CLI 应用；`evals` 仅通过开发依赖引用 `ai` 和 `coding-agent`，单独列为评估层。

## 五、问题回答

### 1. 根目录与子模块中的 `npm run build` 分别读取什么配置、执行什么工作？

- **根目录**：`npm run build` 读取根 `package.json` 的 `scripts.build`，其中是一串 `cd packages/<模块> && npm run build && ...` 调度命令，不直接调用编译器。它按固定顺序进入 11 个子包执行各自的 `build`，任一环节失败（`&&` 短路）即停止后续构建。
- **子模块**：进入子包后，npm 读取该包自己的 `package.json` 的 `scripts.build`，绝大多数执行 `tsc -p tsconfig.build.json`，按包内 `tsconfig.build.json`（继承 `tsconfig.base.json`、设置 `outDir` 和内部包路径映射）编译 `src/` 到 `dist/`。`ai` 还先运行 `generate-models` 生成模型数据，再执行 `generate:offline` 对应的 `build:offline`；`coding-agent` 先做 TSC 与资源复制，再运行 `scripts/build-coding-agent-bundle.mjs` 用 esbuild 打包出 `dist/bundle/cli.js`。

### 2. 构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？

构建顺序是包依赖关系的一种线性拓扑安排：被依赖的包必须先构建，使用方才能解析到它的产物。例如 `packages/agent/tsconfig.build.json` 把 `@earendil-works/pi-ai` 映射到 `../ai/dist/index.d.ts`，所以 `ai` 必须排在 `agent` 之前；`coding-agent` 依赖 `agent`、`ai`、`tui`、`codemode`、`mcp`，因此排在它们之后。默认顺序满足全部 18 条普通内部依赖的先后约束。

但相邻构建的两个模块不一定互相依赖。例如 `telemetry` 与 `schema`、`tui` 与 `codemode`、`codemode` 与 `mcp`、`mcp` 与 `ai`、`env` 与 `agent` 在依赖图中都没有直接边；构建链只是把无直接依赖的模块也排成了线性顺序，真正约束构建的是依赖 DAG，而不是相邻位置。

### 3. 选择一条涉及至少三个模块的依赖路径，说明这些模块如何分工

选择路径 `coding-agent → agent → ai → schema`（均为 `dependencies` 直接依赖）：

- **`coding-agent`**：面向用户的编程智能体 CLI，负责会话、内置工具、扩展到交互界面的整合；它依赖 `agent` 包（`@earendil-works/pi-agent-core`）提供的 Agent 运行能力。
- **`agent`**：实现 Agent 循环、工具调用与事件流。它依赖 `ai` 来调用模型，依赖 `schema` 校验工具参数与结构。
- **`ai`**：统一封装各模型提供商的请求、流式响应、认证和用量统计，为 `agent` 提供模型调用接口；同时依赖 `schema` 定义工具/消息结构，依赖 `telemetry` 记录遥测指标。
- **`schema`**：提供 JSON Schema 构造器与无 `eval` 的闭包校验器，为上层提供参数和数据结构校验能力。

这条路径描述的是**包级依赖关系**（依据各包 `package.json` 的 `dependencies` 字段），不等同于某一次具体调用栈；它体现了从“用户入口 → 智能体调度 → 模型接口 → 数据校验”的分层分工。

## 六、实验总结

本次实验完成了从小组组织仓库克隆源码、核对远端/分支/提交信息，并梳理了 Pi Monorepo 的构建顺序、各模块职责、构建产物和内部依赖关系。通过阅读 `package.json`、`tsconfig.build.json`、各包 README 与 `src/index.ts`，理解了 npm Workspaces 下“根脚本调度、子包独立编译”的构建方式，也认识到模块依赖图与线性构建顺序的区别：依赖关系决定编译先后，而构建顺序只是对依赖关系的一种线性排列。
