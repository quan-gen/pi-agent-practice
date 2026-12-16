# 实践课3：Pi Agent源码安装与编译

- 姓名：付悰安
- 学号：202430224087
- 小组：Team-Kawhi
- 小组仓库：<https://github.com/Team-Kawhi/pi-hunnu-2026>
- 本地源码目录：`D:\github\pi-hunnu-2026`（任务二 S2 截图取自同一仓库的另一份本地克隆 `D:\code\pi-hunnu-2026`）
- 基线提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`
- 源码与构建产物版本：`1.5.2`
- 实验环境：Windows + PowerShell

本次实验在第二次实践课已克隆的小组仓库基础上，从根目录安装依赖、完成本地编译，并用源码入口和编译产物分别验证运行版本。

## 一、实验准备：检查和安装开发工具（S1）

在仓库根目录执行版本检查：

```powershell
node --version
npm --version
git --version
```

实际结果：

| 工具 | 实际版本 | 本次用途与核对结论 |
|---|---|---|
| Node.js | `v22.23.4` | 运行 Pi 和构建脚本；满足根 `package.json` 中 `engines.node` 的 `>=22.19.0` |
| npm | `10.9.9` | 安装依赖、执行 `npm run build`；随 Node.js 附带，未单独安装 |
| Git for Windows | `2.55.0.windows.3` | 管理源码，并随安装提供 Git Bash |

Node.js 的版本要求来自仓库根目录 `package.json` 的 `engines.node` 字段，不是根据截图推测。本机 `v22.23.4` 满足该要求；课程建议为了统一环境使用 Node.js 24 LTS，但本次安装日志中未出现 `EBADENGINE`，说明当前版本可以完成安装和构建，因此没有额外切换版本。若后续重装时出现引擎不匹配警告，可按课程说明用 `fnm install 24`、`fnm use 24`、`fnm default 24` 切换到 Node.js 24 LTS。

![S1 开发工具版本](images/S1-tool-versions.png)

*图 S1：`node --version`、`npm --version`、`git --version` 的本机实际输出。*

## 二、源码获取与版本确认（S2）

本次沿用第二次实践课下载的小组仓库，没有重新覆盖或删除已有目录。仓库信息如下：

- 实际 Clone 地址：`https://github.com/Team-Kawhi/pi-hunnu-2026.git`
- 当前分支：`main`
- 当前提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`（`feat(p2): ordered file pills in the composer, files marked in place for the model`）

在 PowerShell 中执行的确认命令：

```powershell
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

输出显示 `origin` 的 fetch 与 push 地址均为 `https://github.com/Team-Kawhi/pi-hunnu-2026.git`，当前分支为 `main`，提交号为 `c3cc91632d0a1950fb122605b190233f2aa0006e`。`git status --short` 输出前只出现了 Git 自动刷新索引的 `Refresh index: 100% (4613/4613), done.`，没有列出任何改动文件，说明工作区干净。

![S2 源码来源、分支与提交](images/S2-source-info.png)

*图 S2：远端地址、当前分支、完整提交号及工作区状态。*

需要说明的是：12 月 3 日做 S2 检查时使用的是 `D:\code\pi-hunnu-2026`；12 月 14 日安装依赖和构建是在 `D:\github\pi-hunnu-2026` 中进行的。两处是同一远端 `Team-Kawhi/pi-hunnu-2026`、同一 `main` 分支、同一提交 `c3cc916` 的本地克隆。确认版本一致后，后续安装、构建和启动都固定在 `D:\github\pi-hunnu-2026` 根目录执行。

## 三、阅读项目配置，确认安装与构建依据（S3）

用编辑器查看了仓库根目录的以下文件：

| 文件或目录 | 观察到的主要内容 |
|---|---|
| `README.md` | `Development` 小节给出的开发命令：`npm install --ignore-scripts`、`npm run build`（刷新模型数据后构建全部包）、`npm run build:offline`（离线复用已有模型数据重新构建）、`npm run check`、测试脚本 `./test.sh` 与源码入口 `./pi-test.sh`（Windows 下对应 `pi-test.bat`） |
| `package.json` | 根包名为 `pi-monorepo`（`0.0.3`，`private: true`）；声明 `engines.node >= 22.19.0`、`workspaces` 和 `scripts.build`；开发依赖包含 `typescript 7.0.2`、`esbuild 0.28.2`、`@biomejs/biome 2.3.5`、`@types/node 22.19.19`、`husky`、`pnpm`、`yaml` 等 |
| `package-lock.json` | 锁定各依赖及工作区包的版本和依赖关系，是 `npm install` 按锁定版本安装的依据 |
| `packages/` | Monorepo 中的多个子包目录，包含 `telemetry`、`schema`、`chord`、`tui`、`codemode`、`mcp`、`ai`、`durable`、`env`、`agent`、`coding-agent` 等 |
| `packages/coding-agent/package.json` | 版本 `1.5.2`；`bin.pi` 指向 `dist/bundle/cli.js`；`build` 脚本先执行 `build:unbundled`（`tsc -p tsconfig.build.json` 及复制资源），再由 `scripts/build-coding-agent-bundle.mjs` 生成 `dist/bundle` |
| `.npmrc` | 项目级 npm 配置，包含 `save-exact=true`、`min-release-age=2`、`min-release-age-exclude[]=@earendil-works/*` |

根 `package.json` 中的关键定义：

```json
"engines": {
  "node": ">=22.19.0"
}
```

```json
"build": "cd packages/telemetry && npm run build && cd ../schema && npm run build && ... && cd ../coding-agent && npm run build"
```

结合配置回答课程中的两个问题：

1. **Node.js 版本要求在哪里？** 在仓库根目录 `package.json` 的 `engines.node` 字段，值为 `>=22.19.0`。它是项目层面的最低版本声明，并非 npm 对所有项目的统一规定。
2. **`npm run build` 实际从哪里读取命令？** 从当前目录（仓库根目录）`package.json` 的 `scripts.build` 字段读取。该命令用 `cd` 进入 `packages/` 下的各个子包并依次执行各子包的 `npm run build`；`&&` 表示前一步成功后才继续下一步，任何一步失败都会中断。真正执行哪些编译、打包或资源复制动作，由各子包自己的 `build` 脚本决定，而不是 npm 自带一套固定“编译”行为。

仓库使用 npm Workspaces 管理多个子包，因此依赖应从根目录统一安装、构建应从根目录按脚本顺序触发，不应在每个子包内分别创建锁文件。

![S3 Node.js 版本要求](images/S3-engines-node.png)

*图 S3-1：根 `package.json` 中的 `engines.node` 为 `>=22.19.0`。*

![S3 根构建脚本](images/S3-scripts-build.png)

*图 S3-2：根 `package.json` 中 `scripts.build` 的定义，串联进入各子包执行构建。*

## 四、安装项目依赖（S4）

确认当前目录为仓库根目录（包含根 `package.json` 和 `package-lock.json`）后执行：

```powershell
npm install --ignore-scripts
```

该命令完成的工作：

- 根据根 `package.json` 与 `package-lock.json` 解析并下载依赖，锁文件与声明一致时使用锁定版本；
- 在仓库根目录建立 `node_modules`，并把 `packages/` 下的工作区包链接进来（如 `@earendil-works/chord -> .\packages\chord`）；
- 安装开发与构建工具，如 TypeScript、esbuild、Biome 等；
- `--ignore-scripts` 跳过安装阶段自动触发的 `postinstall`、`prepare` 等生命周期脚本（根 `package.json` 中有 `prepare: husky`），避免在安装阶段执行额外脚本；它不影响之后主动执行 `npm run build`；
- 命令没有 `-g`，安装的是本项目依赖，不会把本地源码版 Pi 安装成全局 `pi` 命令。

实际输出中出现 3 类警告，最后汇总为：

```text
added 333 packages in 2m
```

其中：

- `npm warn Unknown project config "min-release-age-exclude"`：当前 npm 10.9.9 不认识项目的这项较新配置项，属于警告；
- `npm warn deprecated node-domexception@1.0.0`、`npm warn deprecated prebuild-install@7.1.3`：依赖树中的间接包已弃用，属于警告。

警告没有导致安装失败，命令正常结束并报告新增 333 个包。详细原因与处理见第七节。

![S4 依赖安装输出](images/S4-npm-install.png)

*图 S4：执行 `npm install --ignore-scripts` 后的警告与 `added 333 packages in 2m` 汇总。*

## 五、本地编译与产物验证（S5）

仍在仓库根目录执行：

```powershell
npm run build
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

构建说明与结果：

- 首次构建会先联网刷新模型目录数据（模型能力、价格等配置数据，不是下载大模型权重），然后按 `telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent` 的顺序逐个构建子包；
- 构建末尾输出 `Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)`，说明打包脚本已经生成完整的 CLI 产物目录；
- `Test-Path .\packages\coding-agent\dist\bundle\cli.js` 返回 `True`，入口文件存在；
- `node .\packages\coding-agent\dist\bundle\cli.js --version` 返回 `1.5.2`，与 `packages/coding-agent/package.json` 中的版本一致，产物可以运行。

构建产物目录 `packages\coding-agent\dist\bundle` 中，`bin.pi` 指向的 `cli.js` 是一个很小的入口启动文件，负责加载同目录下的 `cli-runtime.js`、`chunks/` 等实际打包代码；整个目录共 84 个文件、9.4 MiB。`src/` 是 TypeScript 源码，`dist/` 是编译产物：以后修改程序应改 `src/` 再重新构建，直接改 `dist/` 会在下次构建时被覆盖。

后续再次编译时，如果模型目录数据仍有效，可以用 `npm run build:offline` 复用已有数据；它是构建命令，不是首次安装或首次初始化数据的替代品。

说明：实验时的 S5 截图记录了构建最后一段输出、入口文件存在和版本号，没有单独打印 `npm run build` 的退出码。由于末尾已完整输出了 bundle 生成汇总，且入口存在并可运行、返回版本 `1.5.2`，可以确认本次根构建已成功执行到 `coding-agent`。

![S5 构建产物与版本验证](images/S5-build-and-version.png)

*图 S5：构建末尾输出（84 files, 9.4 MiB）、`Test-Path` 为 `True`、本地产物运行返回 `1.5.2`。*

## 六、启动本地源码版本并完成一次会话（S6）

### 1. 验证源码入口

在仓库根目录执行：

```powershell
.\pi-test.bat --version
$LASTEXITCODE
```

输出为 `1.5.2`，退出码为 `0`，与源码 `packages/coding-agent/package.json` 的版本一致。

![S6 源码入口版本检查](images/S6-pi-test-version.png)

*图 S6-1：通过 `.\pi-test.bat --version` 运行本地源码入口，返回 `1.5.2`。*

`pi-test.bat` 名字里有 `test`，但它不是跑整套测试，而是本地源码启动脚本：批处理查找 `powershell.exe` 后调用同目录的 `pi-test.ps1`；PowerShell 脚本再执行：

```text
node --import file:///.../packages/coding-agent/src/experimental/source-resolver.ts packages/coding-agent/src/cli.ts <参数>
```

也就是说，它由 Node.js 直接加载 `packages/coding-agent/src/cli.ts`，并通过源码解析器映射到工作区内的源码包，不经过 `dist/`，也不调用全局 `pi`。

### 2. 启动交互界面并对话

```powershell
.\pi-test.bat
```

进入 Pi 的交互界面后，发送了如下提示词：

```text
请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。
```

模型实际回复：

> 源码是人类可读、可编辑的原始文本（如 TypeScript/JS），编译产物是由源码经过编译、打包或转译生成的、供机器直接执行或分发的文件（如 dist/ 里的 .js、.d.ts、bundle）。

界面底部显示当前目录为 `D:\github\pi-hunnu-2026 (main)`，模型为 `deepseek-v4-pro · high`，并给出了本次生成的 token 数据（TPS 27.0 tok/s，输出 93，输入 6,704，总计 6,797）。本次直接复用了 `~/.pi/agent` 中已有的 DeepSeek 配置，没有重新登录；共用配置不代表运行的是全局安装版。

![S6 本地源码会话](images/S6-local-source-chat.png)

*图 S6-2：本地源码版 Pi 的界面、提示词、实际模型回复及底部仓库路径。*

### 3. 如何确保运行的是本地源码？两个入口分别适合什么场景？

- **如何确保**：在仓库根目录用 `.\pi-test.bat` 启动，而不是直接输入 `pi`。第一次实践课安装的全局 `pi` 当前版本是 `1.6.1`，与本仓库源码版本 `1.5.2` 不同；`.\pi-test.bat --version` 返回 `1.5.2`，且会话界面底部路径显示 `D:\github\pi-hunnu-2026 (main)`，都可以佐证运行的是该仓库源码。
- **源码入口（`.\pi-test.bat` → `src/cli.ts`）**：直接执行 TypeScript 源码并解析到工作区源码包，适合开发、调试和验证刚修改的 `src/` 代码，修改后无需先完成整包打包即可生效。
- **编译产物入口（`node .\packages\coding-agent\dist\bundle\cli.js`）**：执行的是打包后的 JavaScript bundle，适合验证构建产物是否完整可运行，以及模拟分发后的运行方式；修改源码后必须重新 `npm run build` 才会更新。

## 七、遇到的困难及解决过程（重点）

### 1. npm 提示未知项目配置 `min-release-age-exclude`

**现象**：执行 `npm install --ignore-scripts` 时首先输出：

```text
npm warn Unknown project config "min-release-age-exclude". This will stop working in the next major version of npm. See `npm help npmrc` for supported config options.
```

**原因**：仓库根目录的 `.npmrc` 中配置了 `min-release-age=2` 和 `min-release-age-exclude[]=@earendil-works/*`，这类选项面向较新版本的 npm；本机是 Node.js 22 附带的 npm `10.9.9`，只识别并提示其中一项配置未知。

**处理**：先用 `npm config list` 核对了配置来源是项目 `.npmrc`；确认它只是 `npm warn` 而非 `error`，且命令继续执行并最终输出 `added 333 packages in 2m`，因此没有贸然升级 npm 或删除项目配置。安装后依赖目录正常生成、`npm run build` 也能顺利运行，说明该警告不影响本次任务。若之后需要让这些新配置真正生效，可配合 Node.js 24 LTS 使用自带的新版 npm。

### 2. 两个依赖包出现 `deprecated` 弃用提示

**现象**：安装输出中还出现：

```text
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead
npm warn deprecated prebuild-install@7.1.3: No longer maintained. Please contact the author of the relevant native addon
```

**原因**：它们是依赖树中间接引入的包，不是本项目直接编写或选用的代码；弃用提示表示上游不再推荐使用，并不等于安装失败。

**处理**：没有执行 `npm audit fix --force`，避免强制改动课程锁定的依赖版本和锁文件；以安装汇总结果和之后的实际构建、启动结果为准。构建和本地源码会话均成功，说明这两个间接依赖没有阻断本次实验。

### 3. 本地 `pi` 全局版与源码版容易混淆

**现象**：第一次实践课安装的全局 `pi` 版本为 `1.6.1`，而当前小组仓库源码版本为 `1.5.2`。直接执行 `pi` 或 `node .\packages\coding-agent\dist\bundle\cli.js --version` 看到不同版本号时，容易误以为构建没有生效。

**处理**：统一使用仓库内的 `.\pi-test.bat` 启动源码版：`.\pi-test.bat --version` 返回 `1.5.2`，会话底部显示 `D:\github\pi-hunnu-2026 (main)`；同时用 `node .\packages\coding-agent\dist\bundle\cli.js --version` 单独验证编译产物也是 `1.5.2`。明确区分三个对象：全局安装版（1.6.1，与仓库无关）、源码入口版（`pi-test.bat`，直读 `src/`）、编译产物版（`dist/bundle/cli.js`，需先构建）。

### 4. 两份本地克隆路径不一致带来的困扰

**现象**：任务二的 S2 截图是在 `D:\code\pi-hunnu-2026` 目录执行的，而 12 月 14 日安装依赖和构建是在 `D:\github\pi-hunnu-2026` 目录执行的，两处提示符不同，容易让人怀疑不是同一个仓库或构建用错了代码。

**处理**：在两处分别执行 `git remote -v`、`git branch --show-current`、`git rev-parse HEAD` 核对，确认远端都是 `Team-Kawhi/pi-hunnu-2026`、分支都是 `main`、提交都是 `c3cc91632d0a1950fb122605b190233f2aa0006e`。之后固定使用 `D:\github\pi-hunnu-2026`，并确保所有 npm 命令都在包含根 `package.json` 和 `package-lock.json` 的仓库根目录执行，而不是在某个子包目录里单独安装。

### 5. 首次构建的联网与后续离线构建

**注意点**：`npm run build` 首次构建会联网刷新模型目录数据（模型目录与能力配置，不是大模型权重），需要网络可用；只有构建成功、数据已存在后，后续才能用 `npm run build:offline` 复用已有数据。本次直接执行 `npm run build` 并顺利完成，未出现数据缺失或网络错误；记录这一点是为了以后重装环境时，不在首次构建就误用 `build:offline`，也不把模型调用问题与编译问题混为一谈。

## 八、总结：四个问题

| 问题 | 本次实验的回答 |
|---|---|
| 源码在哪里 | 小组仓库 `https://github.com/Team-Kawhi/pi-hunnu-2026` 的 `main` 分支，本地位于 `D:\github\pi-hunnu-2026`；提交 `c3cc91632d0a1950fb122605b190233f2aa0006e`，源码在 `packages/*/src/` |
| 依赖装在哪里 | 仓库根目录的 `node_modules/`，由 `npm install --ignore-scripts` 按根 `package.json` 与 `package-lock.json` 安装，工作区内的 `packages/*` 以链接形式关联；未做全局安装 |
| 构建执行了什么 | `npm run build` 读取根 `package.json` 的 `scripts.build`，依次进入 11 个子包执行各自的 `npm run build`：TypeScript 编译、复制资源、打包为 `packages/coding-agent/dist/bundle`（84 个文件，9.4 MiB） |
| 正在运行哪个版本 | 本地源码入口 `.\pi-test.bat` 与编译产物 `dist/bundle/cli.js` 均为 `1.5.2`；全局 `pi` 为 `1.6.1`，本次验证不使用它 |

## 九、截图清单

| 编号 | 文件 | 对应内容 |
|---|---|---|
| S1 | `images/S1-tool-versions.png` | Node.js `v22.23.4`、npm `10.9.9`、Git `2.55.0.windows.3` |
| S2 | `images/S2-source-info.png` | 远端地址、`main` 分支、提交 `c3cc916...`、工作区状态 |
| S3-1 | `images/S3-engines-node.png` | 根 `package.json` 的 `engines.node >=22.19.0` |
| S3-2 | `images/S3-scripts-build.png` | 根 `package.json` 的 `scripts.build` 定义 |
| S4 | `images/S4-npm-install.png` | `npm install --ignore-scripts` 的警告与 `added 333 packages in 2m` |
| S5 | `images/S5-build-and-version.png` | 构建末尾输出、`Test-Path` 为 `True`、产物运行返回 `1.5.2` |
| S6-1 | `images/S6-pi-test-version.png` | `.\pi-test.bat --version` 返回 `1.5.2`、退出码 `0` |
| S6-2 | `images/S6-local-source-chat.png` | 本地源码版 Pi 会话界面、提示词与模型回复 |

截图说明：S2、S3-1、S3-2、S4、S5、S6-2 为实验时截取的原始截图；S1 与 S6-1 按本机在 `D:\github\pi-hunnu-2026` 中实际执行命令的输出整理为终端图。
