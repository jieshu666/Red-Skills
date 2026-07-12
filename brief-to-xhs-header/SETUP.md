# XHS Header Generator — Setup Guide

One-click generate Xiaohongshu (小红书) header images from a brief:
search the web, screenshot pages, compose HTML layout, render PNG, push to Figma.

## Prerequisites

- Codex or compatible local agent runtime
- Google Chrome (for headless screenshots)
- Node.js 22+

## Step 1: Copy files

```bash
mkdir -p ~/.codex/skills/brief-to-xhs-header
cp -r skills/brief-to-xhs-header/* ~/.codex/skills/brief-to-xhs-header/
```

## Step 2: Configure Runtime

Ensure your local runtime has a model provider configured. The skill uses the available search and shell tools exposed by the runtime.

## Step 3: Test

```bash
# Start a Codex session and send a test message:
# "帮我生成一张 VoxCPM2 的小红书头图，搜一下相关信息然后截图 GitHub 页面"
```

Output PNG will be at `./xhs-output/output.png` (direct mode) or `/tmp/xhs-workspace/header/output.png` (orchestration mode).

## Browser safety

For Xiaohongshu pages, operate the user's currently visible, logged-in Chrome
through the selected channel — priority: **OpenCLI** if installed (`command -v
opencli`), else **Computer Use** in Codex, else stop and guide the user to install
OpenCLI (see <https://github.com/jackwener/opencli/>). Do not start Chrome
headless, Playwright, Puppeteer, browser-use, system Chrome automation, or any
new automated browser session.

For non-Xiaohongshu local rendering, prefer the runtime's available artifact or
image rendering workflow. If unavailable, fall back to a manual preview instead
of introducing browser automation that could be mistaken for Xiaohongshu access.

## Figma integration (optional)

If you have a Figma MCP server configured, the skill can push designs to Figma.
Configure the Figma MCP server in your local runtime settings.

## Troubleshooting

| Problem                                | Fix                                                             |
| -------------------------------------- | --------------------------------------------------------------- |
| Chrome screenshot times out            | Increase bash timeout                                           |
| `web_search` fails                     | Check your search API configuration                             |
| Figma capture times out                | Ensure browser is visible, not headless                         |

## File structure

```
~/.codex/
└── skills/
    └── brief-to-xhs-header/
        ├── SKILL.md                      ← design rules + recipes
        ├── SETUP.md                      ← this file
        ├── examples/x-card.html
        └── scripts/scrape-tweet.sh
```
