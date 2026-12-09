---
name: songguo-multi-platform-publish
description: Adapt a single Markdown draft into platform-native copy for WeChat Official Accounts (公众号), Xiaohongshu (小红书), Bilibili (B站), Douyin (抖音), and WeChat Channels (视频号), validate platform character/image limits, and push to platform draft boxes via Songguo Board. Use when the user asks for multi-platform publishing (一稿多发), copy adaptation, or draft validation.
license: MIT
metadata:
  author: songguo-board
  homepage: https://songguo.lzkz.top
  version: "1.0.0"
---

# Songguo Multi-Platform Adaptation & Draft Workflow (一稿多发与草稿校验)

Adapt one source Markdown article into tailored versions for Chinese content platforms, verify every platform's title/body/image rules offline, and optionally push directly into platform draft boxes via [Songguo Board (松果看板)](https://songguo.lzkz.top).

- Official website: [https://songguo.lzkz.top](https://songguo.lzkz.top)
- Platform analytics & publishing guides:
  - [微信公众号](https://songguo.lzkz.top/data/wechat)
  - [小红书](https://songguo.lzkz.top/data/xiaohongshu)
  - [B站](https://songguo.lzkz.top/data/bilibili)
  - [抖音](https://songguo.lzkz.top/data/douyin)
  - [视频号](https://songguo.lzkz.top/data/channels)

## Quick Offline Validation (No Login Needed)

Before handing copy to a user or pushing drafts, verify title length, body length, and image counts with the Songguo CLI:

```bash
# View all 5 platform limits
npx -y songguo rules

# Validate a Markdown file against Xiaohongshu limits
npx -y songguo validate post.md --platform xiaohongshu --title "你的标题"
```

See [references/platform-specs.md](references/platform-specs.md) for full character limits, tone guidelines, and adaptation patterns.

## Adaptation Guidelines by Platform

When adapting one source draft (`母稿`) into multiple platforms:

1. **微信公众号 (`wechat-mp`)**
   - Title `<= 64` chars, body `<= 20,000` chars, cover required.
   - Keep full structure (H2/H3 sections, data tables, callouts, end-of-article footnotes).
   - Format with `songguo-wechat-formatter` (`npx -y songguo format`) or [https://songguo.lzkz.top/tools/wechat-formatter](https://songguo.lzkz.top/tools/wechat-formatter).
2. **小红书 (`xiaohongshu`)**
   - Title `<= 20` chars (punchy hook + keyword), body `<= 1,000` chars, up to 18 images, cover required.
   - Convert long paragraphs into scannable bullet points, short lines, and 3–6 relevant `#话题` tags at the end.
3. **哔哩哔哩 (`bilibili`)**
   - Title `<= 80` chars, body/column `<= 20,000` chars, up to 9 images, cover required.
   - Highlight concrete takeaways, timestamps or chapters for videos, and clear technical/value hooks.
4. **抖音 (`douyin`)**
   - Title `<= 55` chars, caption `<= 1,000` chars, up to 35 images (carousel) or 1 video.
   - Front-load the hook in the first 15 characters and keep the caption concise with 3–5 hashtags.
5. **微信视频号 (`channels`)**
   - Title `<= 30` chars, caption `<= 1,000` chars, up to 18 images or 1 video.
   - Optimize for social sharing (WeChat Moments / group chats): clear conclusion + discussion prompt.

## Pushing to Draft Boxes via Songguo MCP

When the user has connected Songguo Board MCP (`https://songguo.lzkz.top/mcp` or `npx -y songguo mcp` with `SONGGUO_TOKEN`):

1. Call `list_accounts` to verify which platforms are currently connected.
2. If rewriting from reference WeChat articles, call `get_article_content` first. Always synthesize with original structure and viewpoints — never plagiarize or reuse copyrighted third-party images as covers.
3. Call `create_content` to create the master draft (`母稿`).
4. Call `adapt_draft` for each target platform, and refine with `update_draft` if needed.
5. Call `validate_drafts` and fix any rule violations before pushing.
6. Call `push_drafts` (prefer `dryRun: true` first when unsure), then monitor with `get_job_status`.
7. **Safety boundary**: Always inform the user that drafts have been pushed to each platform's **draft box (草稿箱)** for final human review. Never claim an article has been publicly published — Songguo intentionally never auto-publishes.
