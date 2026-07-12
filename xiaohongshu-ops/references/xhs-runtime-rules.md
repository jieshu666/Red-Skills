# XHS 运行规则（引用自技能主文）

## 0.0 小红书站内浏览器通道选择（最高优先，每次站内操作前先判定一次）

小红书站内的搜索、浏览、详情、登录、上传、审核，都必须操作**用户当前可见、已登录**的 Chrome，复用真实登录态。**通道**按下面三层顺序择一（下文出现「用选定通道 …」即指用这一步选出的方式操作可见 Chrome）：

1. **本地已安装 OpenCLI → 走 OpenCLI 通道（首选）。**
   - 检测：`command -v opencli` 命中；可再跑 `opencli doctor` 确认 Browser Bridge 已连上可见 Chrome。
   - 读取类（搜索、详情、账号页）优先用内置小红书 adapter（`opencli list` 查可用命令，`opencli xiaohongshu --help`）。
   - 需要驱动页面（登录、上传、填写、审核修改）时用 `opencli browser main <state|navigate|click|type|verify>` 原语；具体用法以 `opencli-browser` 技能或 `opencli browser --help` 为准。
   - OpenCLI 经浏览器扩展接管你**现有**登录态 Chrome，**不是**新建自动化会话，允许使用。

2. **未装 OpenCLI，但运行环境提供 Computer Use（例如 Codex）→ 走 Computer Use 通道。**
   - 检测：当前工具集中存在可操作可见 Chrome 的 Computer Use 工具（或存在 `~/.codex` 目录）。
   - 用 Computer Use 读取窗口状态 / 点击 / 输入，操作用户当前可见 Chrome（本仓库既有的「用 Computer Use …」步骤即此通道）。

3. **既没有 OpenCLI，也没有 Computer Use（非 Codex 驱动，如普通终端）→ 先停手，引导用户安装 OpenCLI。**
   - 停止一切小红书站内操作，按 `## 0.3` 的《OpenCLI 安装引导》输出步骤，装好后回到第 1 层重试。

**始终禁止**（任何通道都不例外）：headless browser、Playwright、Puppeteer、browser-use MCP、Node REPL 浏览器自动化、系统 Chrome 自动化脚本、任何**新建**自动化浏览器会话访问小红书。原因：这些曾触发小红书 `300012 IP存在风险`，有账号风控风险。OpenCLI / Computer Use 操作的都是你**已登录的可见 Chrome**，不在此列。任何通道都**不自动点「发布」**。

## 0.1 低 token 与快照约束

- 优先读取选定通道的页面状态（OpenCLI `browser main state` / Computer Use 窗口树），减少无意义 dump 与重复抓取。
- 只在关键节点读取页面状态或截图：登录确认、到发布页、填写完成、发布前停顿。
- 每个动作最多重试 1 次；第二次失败改稳健路径并汇报。
- 记录关键证据：账号名、页面状态、按钮可见、字数等，返回可执行信号。

## 0.2 浏览器稳定规则（最高优先）

- 默认使用用户当前可见 Chrome，且通过 `## 0.0` 选定的通道（OpenCLI 或 Computer Use）操作。
- 每次动作前先用选定通道确认 Chrome 当前页面状态。
- 若选定通道无法附着或页面不可操作，重试一次；仍不可用则停止并告知用户，不得切换 headless/Playwright 兜底（若当前是 Computer Use 通道且本地可装 OpenCLI，可提示改用 OpenCLI 通道）。
- 连续 2 次点击/导航失败后改稳健路径（如地址栏输入、页面 UI 点击、键盘导航），不做盲重试。

## 0.3 通道动作映射 & OpenCLI 安装引导

### 通道动作映射（同一动作在两条通道下的等价写法）

| 目的 | Computer Use 通道 | OpenCLI 通道 |
| --- | --- | --- |
| 读取当前页面 / 元素 | `get_app_state("Google Chrome")` 或截图 | `opencli browser main state` |
| 打开 URL | 地址栏输入 URL 回车 | `opencli browser main navigate <url>` |
| 点击元素 | click 坐标 / 可见元素 | `opencli browser main click <target>` |
| 输入文本 | `type_text` / 粘贴 | `opencli browser main type <target> <text>` |
| 校验结果 | 再读窗口状态 / 截图 | `opencli browser main verify` 或再 `state` |
| 读取搜索/详情 | 打开页面后读窗口状态 | 优先内置 `opencli` 小红书 adapter 命令 |

> 具体 `opencli browser` 子命令和 target 选择器语法以 `opencli-browser` 技能或 `opencli browser --help` 为准，不要臆造参数。

### OpenCLI 安装引导（第 3 层触发时输出给用户；不代替用户执行安装 / 扫码）

参考 <https://github.com/jackwener/opencli/>，引导用户自行完成：

1. **装 OpenCLI**：macOS / Windows 推荐 OpenCLIApp（<https://opencli.info/download>，装后在 System 页安装 / 修复 `opencli` 命令）；CLI / 服务器可用 `npm i -g @jackwener/opencli`（需 Node ≥ 20）。
2. **装浏览器扩展（Browser Bridge）**：Chrome 应用商店搜 “OpenCLI” 安装；或从 GitHub Releases 下 `opencli-extension-v*.zip`，`chrome://extensions` 开发者模式「加载已解压的扩展程序」。
3. **验证**：`opencli doctor`（确认已连上可见 Chrome）。
4. **（AI agent 可选）**：`npx skills add jackwener/opencli` 安装 `opencli-browser` 等技能。
5. 装好后重跑本任务，会自动改走第 1 层 OpenCLI 通道。

## 3.5 搜索并浏览（核心约束）

1. 仅从搜索结果页点击进入帖子，禁止直接 `navigate` 到 `/explore/<id>`。
2. 默认跳过本账号作者内容（避免自刷）。
3. 进入后先校验：不是 404、可见评论/互动信息、可识别标题或作者。
4. 进入方式优先点卡片本体，避免点头像/作者名导致跳错。
5. 若评论控件为 `contenteditable` 或 `p.content-input`，需先触发输入事件再发送。
6. 两条点击失败或 404 后返回搜索页换下一条，不对同链接直跳重试。

## 6.0 回放与降级

- 若搜索结构变化先用选定通道读取页面状态或截图，再继续，不盲跑旧路径。
- 关键页（创作页、探索页、用户页）尽量复用已打开 tab，不重复 `open`。
- 先告诉用户“已达异常节点”，避免无意义继续操作导致误发。
- 发布页关键动作（切 tab、上传、点击发布）失败时：
  1) 先用选定通道确认页面状态
  2) 同动作最多再试 1 次
  3) 仍失败则切稳健路径（同义入口/用户手动最后一击）
- 轮播详情页抓图时，禁止取第一个 `.img-container`；必须优先抓取 `.swiper-slide-active:not(.swiper-slide-duplicate) .img-container img`。
- 抓图后要做一次人工核对：检查 URL 末段 key 是否与用户指定封面一致（例如 `.../1040g3k...`）。不一致则重新抓取 active 图。
- 图生图产物需要做“相似度体感检查”：若用户反馈元素过于雷同，切换到 style-only 提示词并重生，不争辩。
- 涉及文件上传时，使用当前可见 Chrome 的系统文件选择器或页面上传控件完成；不得用 Playwright/file_upload 工具。
