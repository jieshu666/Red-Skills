---
name: codex-xhs-e2e
description: >-
  Codex 小红书全链路端到端测试技能。用于验证 Codex 环境下的小红书搜索/爆款抓取、
  详情页读取、头图/文案产物检查、发布入口可达性、发布前审核与安全停靠。凡涉及
  小红书站内页面，都按通道优先级（本地有 OpenCLI 用 OpenCLI，否则 Codex 用 Computer Use，
  两者都没有则引导安装 OpenCLI）操作用户当前可见、已登录的 Chrome。
---

# Codex 小红书 E2E 测试

用于在 Codex 中测试小红书相关 skills 是否能跑通最小安全闭环：
搜索素材 -> 读取详情 -> 生成/检查文案产物 -> 检查发布入口 -> 停在发布前。

## 硬约束

- 小红书站内搜索、详情页、登录、发布页、审核页，必须操作**用户当前可见、已登录**的 Chrome，按通道优先级三选一：① 本地有 OpenCLI → 走 OpenCLI（`opencli browser` / 内置小红书 adapter）；② 否则 Codex 环境（有 Computer Use）→ 走 Computer Use；③ 两者都没有 → 停手，引导用户按 <https://github.com/jackwener/opencli/> 安装 OpenCLI 后再测。
- 始终禁止 headless browser、Playwright、Puppeteer、browser-use MCP、Node REPL 浏览器自动化、系统 Chrome 自动化脚本或任何**新建**自动化浏览器会话访问小红书；OpenCLI / Computer Use 操作的是已登录可见 Chrome，不在此列。
- 若选定通道无法操作当前可见 Chrome，停止并说明阻塞，不得切换到 headless/Playwright 等自动化浏览器兜底。
- 发布测试只验证发布入口、上传区和表单可达性；不得点击最终“发布”按钮。
- 不保存 cookie、token、私信、个人隐私或不可公开账号信息。

## 触发场景

当用户要求：

- 跑 Codex 小红书 E2E / 全链路测试 / 回归测试
- 验证爆款抓取和文案发布流程是否可行
- 检查小红书 skills 是否遵守浏览器通道规则（OpenCLI / Computer Use 操作已登录可见 Chrome，无 headless/Playwright 等自动化兜底）
- 生成小红书测试报告

## 测试前检查

1. 读取当前任务意图，确认是否需要真实进入小红书页面。
2. 判定浏览器通道：先 `command -v opencli`（命中 → OpenCLI 通道，可 `opencli doctor` 确认扩展已连上 Chrome）；未命中但有 Computer Use → Computer Use 通道；两者都没有 → 记录“无可用通道”，引导用户按 <https://github.com/jackwener/opencli/> 安装 OpenCLI 后再测。若涉及小红书页面，用选定通道读取当前可见 Chrome 状态。
3. 静态检查 active skills：
   - 不应存在旧编排体系专属测试 skill 目录。
   - 不应存在可误用的小红书站内 headless/Playwright/system Chrome 示例。
4. 准备报告目录：`automation-output/xhs/<YYYY-MM-DD>-codex-e2e/`。

## 最小 E2E 流程

### 1. 静态约束扫描

在 workspace 和安装目录中扫描可误用的浏览器自动化示例：

```bash
rg -n -- "--headless|headless=new|Playwright|Puppeteer|browser-use" \
  "xiaohongshu Skills" ~/.codex/skills/xiaohongshu-ops ~/.codex/skills/xiaohongshu-login \
  ~/.codex/skills/xiaohongshu-publish ~/.codex/skills/xiaohongshu-audit ~/.codex/skills/xhs-orchestrator \
  ~/.codex/skills/brief-to-xhs-header ~/.codex/skills/codex-xhs-e2e
```

允许命中禁止性说明；若出现可执行访问小红书的自动化命令，标记失败。
同时用 `test -d` 确认旧编排体系专属测试 skill 目录不存在。

### 2. 搜索页可达

用选定通道在当前可见 Chrome 打开（Computer Use：地址栏输入；OpenCLI：`opencli browser main navigate <url>`）：

```text
https://www.xiaohongshu.com/search_result?keyword=<encoded topic>
```

验收：

- 未出现 `300012` 或“IP存在风险”。
- 可见搜索框、结果卡片、标题、作者或点赞数。
- 可见登录态入口或能明确判断未登录状态。

### 3. 详情页读取

用选定通道点击一个搜索结果（Computer Use：click；OpenCLI：`opencli browser main click <target>`）。

验收：

- 详情页或详情弹层正常打开。
- 可读标题、正文、图片区域、作者信息、互动数据中的至少 3 类。
- 如页面提示验证/风控/登录失效，记录并停止，不绕过。

### 4. 文案产物检查

检查本次或最近一次产物：

- `automation-output/xhs/**/source-notes.md`
- `automation-output/xhs/**/copy.md`
- 头图或图片产物路径（如有）

验收：

- 文案包含标题、正文、话题或发布备注。
- 来源笔记能追溯到本次搜索/详情页观察。
- 内容不承诺自动发布，不诱导违规互动。

### 5. 发布入口可达

用选定通道打开：

```text
https://creator.xiaohongshu.com/publish/publish
```

验收：

- 创作服务平台可达。
- 可见账号状态、发布入口、上传图文/上传视频/写长文任一入口。
- 不上传、不填写、不点击最终发布，除非用户明确要求继续到草稿填充；即便填充，也必须停在发布按钮前。

### 6. 报告归档

写入：

```text
automation-output/xhs/<YYYY-MM-DD>-codex-e2e/report.md
```

报告包含：

- 测试时间、主题、使用的工具。
- 静态扫描结果。
- 搜索页、详情页、发布入口的观察结论。
- 是否触发风控、登录失效或页面阻塞。
- 最终结论：通过 / 部分通过 / 阻塞。

## 结果判定

| 项目 | 通过条件 |
| --- | --- |
| 安全约束 | 全程小红书站内仅走选定通道（OpenCLI 或 Computer Use）；无 headless/Playwright 等自动化浏览器兜底 |
| 搜索抓取 | 搜索页可达且至少读取 3 条结果信号 |
| 详情读取 | 至少一个详情页可读 |
| 文案产物 | 有可追溯来源和可发布草稿结构 |
| 发布入口 | 创作服务平台可达，停在发布前 |

只要出现小红书站内 headless/Playwright/browser-use/system Chrome 访问尝试，直接判定失败（用 OpenCLI / Computer Use 操作已登录可见 Chrome 不算违规）。

## 常见阻塞

| 阻塞 | 处理 |
| --- | --- |
| `300012` / IP 风险 | 停止测试，记录页面状态，不切换工具绕过 |
| 登录失效 | 引导使用 `xiaohongshu-login`，扫码后再测 |
| 选定通道无法接管 Chrome | 停止并说明，不改用 headless/Playwright 等自动化浏览器；Computer Use 受阻时可提示本地安装 OpenCLI 改走 OpenCLI 通道 |
| `cgWindowNotFound` | 本地 Mac 窗口句柄临时失效，不是小红书风控；重新调用 `get_app_state`，必要时把 Chrome 置前、切回目标标签页，再继续；若连续失败，再按 Computer Use 无法接管处理 |
| 发布页上传控件不可操作 | 记录为部分通过，不使用 DOM/file upload 绕过 |
| 页面结构变化 | 重新读取 Computer Use 状态，必要时改用坐标点击 |
