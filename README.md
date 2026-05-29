# Xiaohongshu Skills

一组用于 PilotDeck / Codex 类 agent 环境的小红书运营技能，覆盖选题、头图生成、登录态检查、发布前填充、合规审核和端到端编排测试。

> 这些 skills 依赖浏览器自动化能力。发布、审核、登录相关流程默认使用 browser-use MCP / Playwright，并且不会自动点击小红书的“发布”按钮。

## Skills

| Skill | 用途 |
| --- | --- |
| `xhs-orchestrator` | 小红书全链路编排：搜索素材、生成头图、撰写文案，并可按用户确认进入发布流程。 |
| `brief-to-xhs-header` | 根据 brief / 网页 / 社媒素材动态生成小红书、微信、抖音等平台头图。 |
| `xiaohongshu-ops` | 通用运营 SOP：账号分析、推荐流分析、选题、爆款复刻、评论回复和知识库沉淀。 |
| `xiaohongshu-login` | 通过小红书创作者中心检查登录态，并引导扫码登录。 |
| `xiaohongshu-publish` | 上传本地图片，填写标题和正文，停在发布按钮前等待人工确认。 |
| `xiaohongshu-audit` | 读取发布页内容，检查标题、正文、图片和话题风险，必要时自动优化草稿。 |
| `pilotdeck-xhs-e2e` | 验证 PilotDeck tokenSaver + autoOrchestrate 的端到端编排链路。 |

## Install

复制需要的 skill 到本地 PilotDeck skills 目录：

```bash
mkdir -p ~/.pilotdeck/skills
cp -R xhs-orchestrator ~/.pilotdeck/skills/
cp -R brief-to-xhs-header ~/.pilotdeck/skills/
cp -R xiaohongshu-ops ~/.pilotdeck/skills/
cp -R xiaohongshu-login ~/.pilotdeck/skills/
cp -R xiaohongshu-publish ~/.pilotdeck/skills/
cp -R xiaohongshu-audit ~/.pilotdeck/skills/
```

如果要运行 E2E 测试，再复制：

```bash
cp -R pilotdeck-xhs-e2e ~/.pilotdeck/skills/
```

## Requirements

- PilotDeck 或兼容的 agent runtime
- browser-use MCP / Playwright，用于小红书网页登录、浏览、上传和审核
- Chrome 或 Chromium，用于头图渲染截图
- Node.js 22+，仅 `pilotdeck-xhs-e2e` 测试脚本需要

## Privacy

仓库默认忽略本地运行数据和账号记忆：

- `xiaohongshu-ops/knowledge-base/**` 中除 `README.md` 之外的细分记录不会提交
- `xhs-output/`、截图、日志、token、cookie、session 文件不会提交
- 发布类技能只填充草稿并停在发布前，最终发布应由人工确认

开源前请再检查自己的 fork 中是否误提交了账号昵称、小红书号、私信、评论内容、cookie、API key 或本地绝对路径。

## License

MIT
