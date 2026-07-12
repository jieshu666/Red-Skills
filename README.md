# Xiaohongshu Skills

一组小红书运营技能，覆盖选题、头图生成、登录态检查、发布前填充、合规审核和复盘沉淀。可在 Codex、Claude Code 等 agent runtime 中使用。

> **浏览器通道（每次站内操作前先判定）**：这些 skills 操作用户当前可见、已登录的 Chrome，按优先级择一——① **本地装了 OpenCLI 就用 OpenCLI**（经浏览器扩展接管你现有登录态 Chrome，通用于任意 runtime）；② 否则 **在 Codex 中用 Computer Use**；③ 两者都没有则**先引导你安装 OpenCLI**（参考 <https://github.com/jackwener/opencli/>）。发布、审核、登录相关流程**始终禁止** headless / Playwright / browser-use / 新建自动化浏览器会话访问小红书（曾触发 `300012 IP存在风险`；OpenCLI 与 Computer Use 操作的是已登录可见 Chrome，不在此列），并且**不会自动点击**小红书的“发布”按钮。

## Skills

| Skill | 用途 |
| --- | --- |
| `xhs-orchestrator` | 小红书全链路编排：搜索素材、生成头图、撰写文案，并可按用户确认进入发布流程。 |
| `brief-to-xhs-header` | 根据 brief / 网页 / 社媒素材动态生成小红书、微信、抖音等平台头图。 |
| `xiaohongshu-ops` | 通用运营 SOP：账号分析、推荐流分析、选题、爆款复刻、评论回复和知识库沉淀。 |
| `xiaohongshu-login` | 通过小红书创作者中心检查登录态，并引导扫码登录。 |
| `xiaohongshu-publish` | 上传本地图片，填写标题和正文，停在发布按钮前等待人工确认。 |
| `xiaohongshu-audit` | 读取发布页内容，检查标题、正文、图片和话题风险，必要时自动优化草稿。 |
| `codex-xhs-e2e` | Codex 小红书全链路端到端测试，验证搜索抓取、详情读取、文案产物和发布入口安全停靠。 |

## Install

复制需要的 skill 到 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R xhs-orchestrator ~/.codex/skills/
cp -R brief-to-xhs-header ~/.codex/skills/
cp -R xiaohongshu-ops ~/.codex/skills/
cp -R xiaohongshu-login ~/.codex/skills/
cp -R xiaohongshu-publish ~/.codex/skills/
cp -R xiaohongshu-audit ~/.codex/skills/
cp -R codex-xhs-e2e ~/.codex/skills/
```

## Requirements

- Agent runtime：Codex、Claude Code 或兼容 runtime
- 小红书站内浏览器通道（按优先级，至少具备其一）：
  - **OpenCLI**（首选，任意 runtime 通用）—— 经浏览器扩展操作你已登录的可见 Chrome。安装参考 <https://github.com/jackwener/opencli/>：OpenCLIApp（<https://opencli.info/download>）或 `npm i -g @jackwener/opencli`（Node ≥ 20）＋ Browser Bridge 扩展，`opencli doctor` 验证
  - **Computer Use**（Codex 等提供时的兜底）—— 操作用户当前可见 Chrome 完成登录、浏览、上传和审核
  - 两者都没有时，skill 会先引导你安装 OpenCLI 再继续
- Chrome 或 Chromium（登录态可见窗口 + 头图渲染截图）
- Node.js 20+（OpenCLI 需 Node ≥ 20；头图渲染与素材处理脚本建议 22+）

## Privacy

仓库默认忽略本地运行数据和账号记忆：

- `xiaohongshu-ops/knowledge-base/**` 中除 `README.md` 之外的细分记录不会提交
- `xhs-output/`、截图、日志、token、cookie、session 文件不会提交
- 发布类技能只填充草稿并停在发布前，最终发布应由人工确认

开源前请再检查自己的 fork 中是否误提交了账号昵称、小红书号、私信、评论内容、cookie、API key 或本地绝对路径。

## License

MIT
