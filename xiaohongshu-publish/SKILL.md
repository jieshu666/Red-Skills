---
name: xiaohongshu-publish
description: "小红书最简图文发布技能。读取用户指定路径的图片上传到小红书，填入标题和正文，停在发布按钮前等待用户确认。站内操作按通道优先级（本地有 OpenCLI 用 OpenCLI，否则 Codex 用 Computer Use，都没有则引导安装 OpenCLI）操作用户当前可见、已登录的 Chrome。"
---

# 小红书最简图文发布

读取本地图片 → 上传到小红书 → 填入配文 → 停在发布按钮前。**绝不自动点击发布。**

## 输入

| 参数 | 必填 | 说明 |
|------|------|------|
| 图片路径 | 是 | 本地图片文件或目录路径，支持多张（首张为封面） |
| 标题 | 是 | ≤20 字 |
| 正文 | 是 | 含话题标签（如 `#话题`） |

### 编排模式下的图片路径

当你作为编排子 agent 被委派执行发布任务时，图片路径由委派 prompt 给出。
**信任 prompt 中的路径，直接使用，不要用 bash 搜索或验证文件是否存在。**

常见路径：
- `/tmp/xhs-workspace/header/output.png` — 编排模式下的头图输出
- `/tmp/xhs-workspace/header/output-1.png` 等 — 多图集

## 浏览器通道（最高优先，每次站内操作前先判定）

打开发布页、上传图片、填写标题正文等所有站内操作，必须操作**用户当前可见、已登录**的 Chrome。按顺序三选一：

1. **本地装了 OpenCLI → 走 OpenCLI（首选）**：`command -v opencli` 命中即用；`opencli doctor` 确认扩展已连上 Chrome，再用 `opencli browser main <state|navigate|click|type|verify>` 驱动发布页（用法见 `opencli-browser` 技能 / `opencli browser --help`），文件上传走页面上传控件 / 系统文件选择器。OpenCLI 经扩展接管你**现有**登录态 Chrome，非新建会话，允许。
2. **没 OpenCLI 但在 Codex（有 Computer Use）→ 走 Computer Use**：用 Computer Use 读状态 / 点击 / 输入操作当前可见 Chrome（下文步骤即此通道）。
3. **既没 OpenCLI 又没 Computer Use（非 Codex 驱动）→ 停手，引导装 OpenCLI**：参考 <https://github.com/jackwener/opencli/> —— 装 OpenCLIApp（<https://opencli.info/download>）或 `npm i -g @jackwener/opencli`（Node≥20），再装浏览器扩展，`opencli doctor` 验证；装好后回到第 1 层。

> **下文步骤以 Computer Use 通道书写**；若当前是 OpenCLI 通道，把每处「用 Computer Use 读取/点击/输入」替换为等价的 `opencli browser main state / click / type`。

## 核心规则

- **站内操作只走上面选定的通道（OpenCLI 或 Computer Use）操作用户当前可见、已登录的 Chrome。**
- **始终禁止 headless browser、Playwright、Puppeteer、browser-use MCP、Node REPL 浏览器自动化、系统 Chrome 自动化脚本或任何新建自动化浏览器会话访问小红书**（曾触发 `300012 IP存在风险`）；OpenCLI / Computer Use 操作的是已登录可见 Chrome，不在此列。
- 若选定通道无法操作当前 Chrome，重试一次；仍失败则停止并说明阻塞，不得切换到 headless/Playwright 兜底。
- **绝对不点击「发布」按钮。**
- 每步最多重试 1 次，仍失败则用选定通道截图/页面状态汇报用户。
- **如果 prompt 已给出图片路径，不要用 bash 验证，直接上传。**

## 执行约束（极其重要）

**你必须通过调用 tool 来完成每一步操作。禁止在文本中"假装"已经完成了操作。**

- 每一步都必须产生真实的 Computer Use tool call。
- 在收到 tool 返回结果之前，不要声称该步骤已完成。
- 如果你发现自己在文字中描述"已上传"、"已填写"等，但没有先调用对应的 tool，那你做错了。
- **每次只执行一步操作**，等待结果后再执行下一步。不要在单次回复中规划所有步骤。

## 浏览器通道操作规则

按上面选定的通道操作用户当前可见 Chrome。常用动作的两通道等价写法：

| 动作 | Computer Use 通道 | OpenCLI 通道 |
| --- | --- | --- |
| 读窗口状态 / 可见元素 | `get_app_state("Google Chrome")` | `opencli browser main state` |
| 开链接（地址栏） | `press_key` 输入 URL 回车 | `opencli browser main navigate <url>` |
| 点击元素 / 坐标 | `click` | `opencli browser main click <target>` |
| 输入标题 / 正文 / 搜索词 | `type_text` / 粘贴 | `opencli browser main type <target> <text>` |
| 校验结果 | 再读窗口状态 | `opencli browser main verify` / 再 `state` |

> OpenCLI 具体子命令与 target 选择器语法以 `opencli-browser` 技能或 `opencli browser --help` 为准，不要臆造参数。

## 流程

### Step 1: 打开发布页并切换到"上传图文"

1. 用 Computer Use 读取当前 Chrome 状态。
2. 在当前可见 Chrome 的地址栏输入 `https://creator.xiaohongshu.com/publish/publish` 并回车。
3. 等待页面加载后再次读取窗口状态。
4. 如果出现登录页、二维码或短信登录，终止并引导用户先登录。
5. 如果默认在上传视频页，用可见 UI 点击或键盘导航切换到「上传图文」。

### Step 2: 上传图片

1. 用 Computer Use 定位可见的上传区域。
2. 点击上传区域，使用当前 Chrome/系统文件选择器选择本地图片。
3. 等待缩略图出现后读取窗口状态确认。
4. 不得使用 Playwright/file_upload 工具。

### Step 3: 填写标题和正文

1. 用 Computer Use 定位标题输入框和正文输入区域。
2. 点击标题框，用 `type_text` 或粘贴输入标题。
3. 点击正文区域，用 `type_text` 或粘贴输入正文。
4. 如果输入不生效，重试一次键盘/粘贴路径；仍失败则停手汇报。

### Step 4: 校验并停手

1. 用 Computer Use 读取最终页面状态或截图。

2. 确认：
   - 图片缩略图可见
   - 标题已填
   - 正文已填
   - "发布"按钮可见

3. 告知用户：
   ```
   图文准备完成，已停在发布按钮前
   - 封面: [已上传 N 张图片]
   - 标题: [标题内容]
   - 正文: [前30字...]

   未点击发布。请在浏览器中确认内容无误后手动点击「发布」按钮。
   ```

## 故障处理

| 故障 | 处理 |
|------|------|
| upload 失败 | 用当前 Chrome UI 重试 1 次；仍失败用 Computer Use 截图/状态汇报 |
| 元素定位不稳定 | 重新读取 Computer Use 窗口状态，改用键盘导航或坐标点击 |
| 标题超 20 字 | 提示用户缩短，不截断 |
| 未登录 | 终止，引导用户先用 xiaohongshu-login 登录 |
| 输入不生效 | 改用复制粘贴或手动定位输入框，最多重试 1 次 |
| 操作超时 | 重读 Computer Use 页面状态，重试 1 次 |

## 运行经验

### 文件上传关键点

- 文件上传必须走当前可见 Chrome 的上传控件和系统文件选择器。
- 若文件选择器无法被 Computer Use 操作，停止并请用户手动选择文件，不得切到自动化浏览器上传。

### 标题正文填写

- 优先使用当前页面可见输入框。
- 长正文建议复制粘贴，填完后用 Computer Use 读取页面状态做核对。

### 模型行为注意

- 不要浪费轮次用 bash 搜索文件——如果 prompt 给了路径就直接用
- 每步之后读取 Computer Use 窗口状态验证——确认操作确实已完成
