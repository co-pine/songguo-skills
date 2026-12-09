# Songguo Skills (松果看板 Agent Skills)

[![Website](https://img.shields.io/badge/Website-songguo.lzkz.top-F0662F?style=flat-square)](https://songguo.lzkz.top)
[![WeChat Formatter](https://img.shields.io/badge/Free_Tool-WeChat_Formatter-07A35A?style=flat-square)](https://songguo.lzkz.top/tools/wechat-formatter)
[![npm](https://img.shields.io/npm/v/songguo?style=flat-square&color=2F6BFF)](https://www.npmjs.com/package/songguo)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

Official Agent Skills for Chinese content creators — WeChat Official Account (微信公众号) Markdown formatting, multi-platform creator analytics & AI reviews, and cross-platform draft adaptation across WeChat, Xiaohongshu (小红书), Bilibili (B站), Douyin (抖音), and WeChat Channels (视频号).

Built by **[Songguo Board (松果看板)](https://songguo.lzkz.top)** — compatible with Claude Code, Cursor, Codex, OpenClaw, Antigravity, Windsurf, and any agent supporting the open `SKILL.md` standard.

> 面向中文自媒体创作者的官方 Agent Skills：支持**免费免登录公众号 Markdown 排版**、**五平台数据 AI 复盘**与**一稿多平台规则校验/草稿适配**。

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
- **AI & MCP Integration Guide (MCP 接入指南)**: [https://songguo.lzkz.top/agents](https://songguo.lzkz.top/agents)
- **Peer WeChat Account Monitor (同行公众号监控)**: [https://songguo.lzkz.top/wechat-peers](https://songguo.lzkz.top/wechat-peers)
- **Obsidian Creator Dashboard Plugin (Obsidian 插件)**: [https://songguo.lzkz.top/obsidian](https://songguo.lzkz.top/obsidian)
- **CLI & MCP Package on npm**: [https://www.npmjs.com/package/songguo](https://www.npmjs.com/package/songguo)

## License

MIT © [Songguo Board](https://songguo.lzkz.top)
