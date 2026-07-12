---
name: xiaohongshu-login
description: "小红书登录与会话管理技能。操作用户当前可见、已登录的 Chrome（通道优先级：本地有 OpenCLI 用 OpenCLI，否则 Codex 用 Computer Use，两者都没有则引导安装 OpenCLI）打开小红书，完成扫码登录、验证登录状态、检测会话过期并引导重新登录。"
---

# 小红书登录技能

负责小红书账号的登录、会话验证与状态恢复，为其他小红书运营技能提供已登录的浏览器环境。

## 浏览器通道（最高优先，每次站内操作前先判定）

登录、会话验证等所有小红书站内操作，必须操作**用户当前可见、已登录**的 Chrome。按顺序三选一：

1. **本地装了 OpenCLI → 走 OpenCLI（首选）**：`command -v opencli` 命中即用；`opencli doctor` 确认浏览器扩展已连上 Chrome，再用 `opencli browser main <state|navigate|click|type|verify>` 驱动登录页（用法见 `opencli-browser` 技能 / `opencli browser --help`）。OpenCLI 经扩展接管你**现有**登录态 Chrome，非新建会话，允许。
2. **没 OpenCLI 但在 Codex（有 Computer Use）→ 走 Computer Use**：用 Computer Use 读状态 / 点击 / 输入操作当前可见 Chrome（下文「用 Computer Use …」步骤即此通道）。
3. **既没 OpenCLI 又没 Computer Use（非 Codex 驱动）→ 停手，引导装 OpenCLI**：参考 <https://github.com/jackwener/opencli/> —— 装 OpenCLIApp（<https://opencli.info/download>）或 `npm i -g @jackwener/opencli`（Node≥20），再装浏览器扩展，`opencli doctor` 验证；装好后回到第 1 层。

> **下文步骤以 Computer Use 通道书写**；若当前是 OpenCLI 通道，把每处「用 Computer Use 读取/点击/输入」替换为等价的 `opencli browser main state / click / type`。

## 核心规则

- **始终禁止** headless browser、Playwright、Puppeteer、browser-use MCP、Node REPL 浏览器自动化、系统 Chrome 自动化脚本或任何**新建**自动化浏览器会话访问小红书（曾触发 `300012 IP存在风险`）。OpenCLI / Computer Use 操作的是你已登录的可见 Chrome，不在此列。
- 优先用选定通道读取页面状态检测登录态，关键节点才做截图。
- 若选定通道无法操作当前 Chrome，重试一次；仍不行则停止并说明阻塞，不得切换到 headless/Playwright 兜底。
- 每个动作最多重试 1 次，第二次失败切稳健路径并汇报用户。

## 1) 登录流程

### 1.1 打开当前 Chrome 并进入小红书

1. 用 Computer Use 读取当前可见 Chrome 状态。
2. 在地址栏输入 `https://creator.xiaohongshu.com` 并回车。
3. 等待页面加载完成（最多 15 秒），再读取窗口状态。

### 1.2 判断登录状态

用 Computer Use 窗口状态检测页面特征：

- **已登录**：页面包含用户昵称、创作者中心导航栏（笔记管理、数据看板等），URL 为 `creator.xiaohongshu.com` 且无登录弹窗。
- **未登录 / 会话过期**：出现扫码登录页面、登录弹窗，或被重定向到登录页。

### 1.3 已登录 → 提取账号信息

用 Computer Use 可见文本提取：

| 字段 | 来源 |
|------|------|
| 昵称 | 页面顶部或侧边栏用户名 |
| 小红书号 | 个人信息区域 |
| 粉丝数 | 数据概览 |
| 关注数 | 数据概览 |
| 获赞与收藏 | 数据概览 |

做一次 Computer Use 状态读取或截图记录登录状态，作为确认证据。

输出格式：

```
✅ 登录状态正常
昵称: xxx
小红书号: xxx
粉丝: xxx | 关注: xxx | 获赞与收藏: xxx
```

### 1.4 未登录 → 引导扫码

1. 确认扫码二维码可见（Computer Use 截图或窗口状态发给用户）。
2. 明确告知用户：**"请用小红书 App 扫描屏幕上的二维码完成登录"**。
3. 每隔 10 秒用 Computer Use 检测页面是否已跳转到创作者中心（最多等待 120 秒）。
4. 检测到登录成功后，按 1.3 步骤提取账号信息并确认。
5. 超时未登录：告知用户"扫码超时，请重新触发登录流程"。

## 2) 会话验证（快速检查）

当其他技能需要确认登录态时调用，不执行完整登录流程：

1. 用当前可见 Chrome 打开 `https://creator.xiaohongshu.com`（复用已有 tab）。
2. 用 Computer Use 检测是否存在用户昵称或创作者导航。
3. 有 → 返回 `✅ 会话有效`。
4. 无 → 返回 `❌ 会话已过期，需要重新登录`，并自动触发 1.4 扫码流程。

## 3) 故障处理

| 故障 | 处理 |
|------|------|
| 浏览器未启动 | 引导用户打开 Chrome；不要启动自动化浏览器 |
| 页面加载超时 | 等待 5 秒后重试一次，仍失败则报告网络问题 |
| 二维码无法显示 | 用 Computer Use 截图给用户，建议刷新页面或检查网络 |
| 选定通道不可用 | 告知用户当前无法操作可见 Chrome，停止；不得改用 headless/Playwright。若在 Codex 用 Computer Use 受阻，可提示本地安装 OpenCLI 改走 OpenCLI 通道 |

## 4) 其他登录入口

除创作者中心外，以下页面也可用于登录验证：

- `https://www.xiaohongshu.com` — 小红书主站
- `https://creator.xiaohongshu.com/publish/publish` — 发布页（需已登录）

默认使用创作者中心作为登录入口，因为它登录后信息最完整、状态最直观。

## 5) 运行经验

### 浏览器启动时序

- 只复用用户当前可见 Chrome。
- 若当前没有 Chrome 窗口，提示用户打开 Chrome 或用选定通道拉起可见 Chrome 窗口；不要启动 Playwright/headless。

### 模型行为注意

- 使用模型时，login skill 的状态读取可能被模型"省略"——模型输出"已检测登录状态"但实际没有调用工具
- **必须严格遵守"每步必须真实 tool call"约束**，不可在文本中假装完成了操作

### Session 与 Cookie 复用

- 依赖用户当前 Chrome 的真实登录态和 Cookie。
- 长时间不操作后小红书 session 可能过期（通常 24-48 小时），需要重新扫码
