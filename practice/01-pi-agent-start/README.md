# 实践课1：Pi Agent 安装与使用

- 姓名：付悰安
- 学号：202430224087
- 实验环境：Windows
- Pi 版本：v1.6.1
- 实验目录：`C:\Users\lenovo\pi-test`

## 一、本地安装与启动（S1）

通过官方安装脚本完成 Pi 客户端安装，在专用练习目录 `C:\Users\lenovo\pi-test` 中启动 `pi`。启动界面显示版本号 `v1.6.1`、当前工作目录 `~\pi-test`，说明 Pi 客户端已安装成功并正常进入交互界面；由于此时尚未登录模型，界面提示 `No models available`，同时首次启动尝试下载 `fd` 时出现证书校验警告，不影响客户端启动。

![S1 Pi 安装与启动](images/S1-pi-start.png)

## 二、模型配置与基础会话（S2）

使用 DeepSeek 的 API Key 完成配置：执行 `/login` 选择 API Key 方式并保存密钥，界面显示 `Saved API key for DeepSeek`、`Selected deepseek-v4-pro`，凭据保存到本机 `C:\Users\lenovo\.pi\agent\auth.json`（报告不展示密钥内容）。

随后发送“你好”，模型正常回复并主动说明了当前工作目录为 `C:/Users/lenovo/pi-test`，验证了模型配置成功且会话可用。

![S2 模型配置与基础会话](images/S2-model-and-chat.png)

## 三、切换模型与思考级别（S3）

1. **切换模型**：初始会话使用 `deepseek-v4-pro`。执行 `/model` 打开模型选择器，列表中有 `deepseek-v4-pro`（default）和 `deepseek-flash` 两个模型，选择并确认切换到 `deepseek-flash`。
2. **验证切换后会话**：切换后界面显示 `Model: deepseek-flash`，发送“请用一句话解释持续集成”，模型正常回答（给出持续集成的定义与作用），底部状态栏显示当前模型为 `deepseek-flash`、思考级别为 `thinking off`。
3. **切换思考级别**：执行 `/thinking` 将思考级别从 `off` 调整为 `low`，回答末尾出现 `Thinking level: low`，底部状态栏更新为 `deepseek-flash · low`。

**模型选择器（切换前）**

![S3 模型选择器](images/S3-model-picker.png)

**切换到 deepseek-flash 后的会话（thinking off）**

![S3 切换后会话](images/S3-chat-after-switch.png)

**思考级别切换为 low**

![S3 思考级别 low](images/S3-thinking-low.png)

**选择思路**：日常简单问答、快速确认概念时，选择 `deepseek-flash` 搭配较低的思考级别（`off` / `low`），响应更快、消耗更低；阅读代码、分析多文件逻辑等复杂任务时，选择能力更强的 `deepseek-v4-pro` 并提高思考级别（后续 S4 中即为 `deepseek-v4-pro · high`），用更多推理时间换取更完整的解释。较高思考级别并不保证每次结果都更好，需要根据任务复杂度和等待成本权衡。

## 四、引用代码文件与图片测试

### 4.1 使用 @ 引用代码文件（S4）

在 `pi-test` 目录创建 `hello.py`，内容如下：

```python
def add(a, b):
    return a + b

print(add(2, 3))
```

在 Pi 输入框中输入 `@` 选择 `hello.py`，发送问题：“请解释 @hello.py 的功能，说明运行后输出什么。只解释，不修改文件。”

Pi 调用了 `read hello.py:1` 工具读取文件，随后说明 `add(a, b)` 函数接收两个参数并返回它们的和，第 3 行调用 `add(2, 3)` 并用 `print()` 输出，程序运行后打印 `5`。回复准确解释了函数作用与运行输出。

![S4 引用代码文件](images/S4-code-reference.png)

### 4.2 图片粘贴与识别（S5）

准备测试图片（浅灰蓝色背景上的红色立体数字 `1`），通过 Windows 的 `Alt+V` 将剪贴板中的图片粘贴到 Pi 输入框，然后发送问题：“请描述图片中的颜色、形状和数字。”

模型回复开头显示了本次粘贴的临时图片文件路径 `pi-clipboard-05b11e9c-...png`，并识别出图片尺寸为 896 × 1038、格式为 PNG/RGB；随后给出了颜色占比表（浅灰蓝背景约占 83.4%，亮红主体约占 10.5%，暗红阴影约占 1.2%）、形状说明（顶部带斜向笔画的竖立长条、右侧暗红侧面形成 3D 立体效果）以及数字结论（立体阿拉伯数字 `1`）。识别结果与测试图片一致。

**测试图片：**

![测试图片](images/S5-test-image.png)

**图片识别结果：**

![S5 图片识别结果](images/S5-image-reply.png)

## 五、安装与使用插件（S6）

- 插件名称：`pi-web-access`
- 包来源：npm（`npm:pi-web-access`）
- 包入口：https://pi.dev/packages
- 安装方式：个人级安装
- 安装命令：`pi install npm:pi-web-access`
- 功能：为 Pi 增加网页访问与信息获取能力。

安装完成后退出原 Pi 会话，在终端重新运行 `pi`。启动界面的 `[Extensions]` 区域显示 `pi-web-access:dist`，表明插件已被 Pi 发现并成功加载。

![S6 插件加载](images/S6-plugin-loaded.png)

试用插件：发送“请获取 https://example.com 的页面标题”，Pi 调用终端执行：

```bash
curl -s https://example.com | grep -o '<title>[^<]*</title>' (timeout 30s)
```

命令返回 `<title>Example Domain</title>`，Pi 最终回答“页面标题是：Example Domain”，验证了插件加载成功且网页访问功能可正常调用。

![S6 插件调用与回复](images/S6-plugin-trial.png)

## 六、PPT Skill（选做）

本次提交不包含该选做任务。

## 七、实验总结

本次实践完成了 Pi 客户端的安装启动、DeepSeek 模型配置与基础会话、模型切换（`deepseek-v4-pro` → `deepseek-flash`）与思考级别切换（`off` → `low`）、`@` 引用代码文件、剪贴板图片粘贴识别，以及 `pi-web-access` 插件的安装、重新加载与功能调用。

通过实验理解了几个容易混淆的区别：Pi 客户端启动不等于已配置模型；切换模型与调整思考级别是两类独立设置；`@` 引用文件需要真正选中文件并触发 `read` 工具；插件安装成功与重启后被 `[Extensions]` 加载、实际功能调用成功也属于不同层次，需要用对应的截图分别验证。
