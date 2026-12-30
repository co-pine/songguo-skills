# Songguo Skills (松果看板 Agent Skills)

[![Website](https://img.shields.io/badge/Website-songguo.lzkz.top-F0662F?style=flat-square)](https://songguo.lzkz.top)
[![WeChat Formatter](https://img.shields.io/badge/Free_Tool-WeChat_Formatter-07A35A?style=flat-square)](https://songguo.lzkz.top/tools/wechat-formatter)
[![npm](https://img.shields.io/npm/v/songguo?style=flat-square&color=2F6BFF)](https://www.npmjs.com/package/songguo)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

Official Agent Skills for content creators — WeChat Official Account (微信公众号) Markdown formatting (14 dark-mode-safe themes + `mp-darkmode` preview), 7-platform creator analytics & AI reviews (WeChat, Xiaohongshu 小红书, Bilibili B站, Douyin 抖音, WeChat Channels 视频号, X, and YouTube), and 20-channel silent article / 6-platform video draft adaptation.

Built by **[Songguo Board (松果看板)](https://songguo.lzkz.top)** — compatible with Claude Code, Cursor, Codex, OpenClaw, Antigravity, Windsurf, and any agent supporting the open `SKILL.md` standard.

> 面向中文与跨平台自媒体创作者的官方 Agent Skills：支持**免费免登录公众号 Markdown 排版**（14 套主题、微信夜间模式适配）、**7 平台真实数据 AI 复盘**与**20 渠道图文 / 6 平台视频草稿箱静默分发校验**（Cookie 只留本地浏览器、绝不代点公开发布）。

---

## Install (一键安装)

Install all skills with the [Skills CLI](https://skills.sh/):

```bash
npx skills add co-pine/songguo-skills
```

Or install a single skill:

```bash
# WeChat Official Account Markdown Formatter (zero login required)
npx skills add co-pine/songguo-skills --skill songguo-wechat-formatter

# Multi-platform Creator Analytics & AI Review
npx skills add co-pine/songguo-skills --skill songguo-creator-analytics

# Multi-platform Adaptation & Draft Validation
npx skills add co-pine/songguo-skills --skill songguo-multi-platform-publish
```

---

## Included Skills (技能清单)

| Skill | Description | Requires Login? |
| --- | --- | --- |
| [`songguo-wechat-formatter`](skills/songguo-wechat-formatter/SKILL.md) | Format Markdown into WeChat Official Account inline HTML with 14 curated themes, footnote link conversion, code blocks, callouts, and mobile-safe tables. | **No (100% Free)** |
| [`songguo-creator-analytics`](skills/songguo-creator-analytics/SKILL.md) | Run data-grounded weekly/monthly creator reviews, detect >= 1.5x viral outliers, compare platforms, and generate topic ideas via Songguo MCP / CLI. | Optional (Read-only MCP is free) |
| [`songguo-multi-platform-publish`](skills/songguo-multi-platform-publish/SKILL.md) | Adapt one Markdown draft for WeChat, Xiaohongshu, Bilibili, Douyin & WeChat Channels, validate character/image limits offline, and push to draft boxes. | Offline validation: **No**; Draft push: Songguo Token |

---

## Companion CLI & MCP Server (`songguo` on npm)

These skills pair seamlessly with the open-source [`songguo`](https://www.npmjs.com/package/songguo) npm package ([GitHub](https://github.com/co-pine/songguo)):

```bash
# Format Markdown to WeChat Official Account HTML offline (no login needed)
npx -y songguo format article.md --theme pine --footnotes --hide-title -o article.html

# Validate copy against Xiaohongshu / Douyin / WeChat / Bilibili / Channels rules
npx -y songguo validate post.md --platform xiaohongshu --title "你的标题"

# Start local stdio MCP server (works offline for formatting/rules, or proxies Songguo MCP with SONGGUO_TOKEN)
npx -y songguo mcp
```

---

## Useful Links (官方资源)

- **Songguo Board (松果看板官网)**: [https://songguo.lzkz.top](https://songguo.lzkz.top)
- **Free Online WeChat Markdown Formatter (免费免登录公众号排版工具)**: [https://songguo.lzkz.top/tools/wechat-formatter](https://songguo.lzkz.top/tools/wechat-formatter)
- **Multi-Platform Distribution (20 渠道图文与视频静默分发)**: [https://songguo.lzkz.top/distribute](https://songguo.lzkz.top/distribute)
- **6-Platform Video Draft Distribution (多平台视频一键分发与覆盖重推)**: [https://songguo.lzkz.top/distribute/video-multi-platform](https://songguo.lzkz.top/distribute/video-multi-platform)
- **7-Platform Creator Analytics (全平台自媒体数据分析)**: [https://songguo.lzkz.top/data](https://songguo.lzkz.top/data)
- **AI & MCP Integration Guide (MCP 接入指南)**: [https://songguo.lzkz.top/agents](https://songguo.lzkz.top/agents)
- **Obsidian Creator Dashboard Plugin (Obsidian 插件)**: [https://songguo.lzkz.top/obsidian](https://songguo.lzkz.top/obsidian)
- **Changelog & RSS (产品更新日志)**: [https://songguo.lzkz.top/changelog](https://songguo.lzkz.top/changelog)
- **CLI & MCP Package on npm**: [https://www.npmjs.com/package/songguo](https://www.npmjs.com/package/songguo)

## License

MIT © [Songguo Board](https://songguo.lzkz.top)
