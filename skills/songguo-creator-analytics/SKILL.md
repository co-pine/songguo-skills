---
name: songguo-creator-analytics
description: Analyze multi-platform Chinese creator metrics across WeChat Official Accounts (公众号), Xiaohongshu (小红书), Bilibili (B站), Douyin (抖音), and WeChat Channels (视频号) using Songguo Board MCP or CLI. Use when the user asks to review creator analytics, generate weekly/monthly performance reports, find viral outliers, compare platforms, or plan next content topics based on historical data.
license: MIT
metadata:
  author: songguo-board
  homepage: https://songguo.lzkz.top/agents
  version: "1.0.0"
---

# Songguo Creator Analytics & AI Review (松果多平台数据复盘)

Run structured, data-grounded content reviews and topic planning across five major Chinese creator platforms (微信公众号、小红书、B站、抖音、视频号) with [Songguo Board (松果看板)](https://songguo.lzkz.top).

- Official website: [https://songguo.lzkz.top](https://songguo.lzkz.top)
- MCP & AI integration guide: [https://songguo.lzkz.top/agents](https://songguo.lzkz.top/agents)
- Peer WeChat Official Account tracking: [https://songguo.lzkz.top/wechat-peers](https://songguo.lzkz.top/wechat-peers)
- Obsidian plugin: [https://songguo.lzkz.top/obsidian](https://songguo.lzkz.top/obsidian)

## Connecting Songguo MCP

If Songguo MCP tools are not yet available in the current AI client, guide the user to connect in one of two ways:

1. **Remote Streamable HTTP MCP (Recommended)**
   - Endpoint: `https://songguo.lzkz.top/mcp`
   - Header: `Authorization: Bearer <SONGGUO_TOKEN>`
   - Create a token at [https://songguo.lzkz.top/agents](https://songguo.lzkz.top/agents) (read-only analytics queries are free forever).
2. **Local Stdio MCP via npm**
   ```json
   {
     "mcpServers": {
       "songguo": {
         "command": "npx",
         "args": ["-y", "songguo", "mcp"],
         "env": {
           "SONGGUO_TOKEN": "sg_your_token_here"
         }
       }
     }
   }
   ```
3. **CLI Fallback**
   ```bash
   export SONGGUO_TOKEN=sg_your_token_here
   npx -y songguo overview --range 30d
   npx -y songguo works --sort views --limit 10
   ```

## Workflow 1: Structured Content Review (周报 / 月报 / 数据复盘)

When the user asks for a performance review ("复盘最近 30 天", "写一份自媒体周报", "哪篇数据最好"):

1. Call `get_overview` (or `review_period`) for the requested range (`7d`, `30d`, `90d`, or `all`).
2. Call `list_works` sorted by `views` (and optionally `likes` or `collects`) to inspect top and bottom posts.
3. Call `get_work_detail` for the top 1–2 viral outliers (`isHit: true`, defined as >= 1.5x the account's platform average) and 1–2 notable underperformers.
4. Present a concise **4-part review**:
   - **Overview**: Total views/reads, engagement rate, follower delta, and publishing cadence across connected platforms.
   - **Viral Outlier Attribution**: Which posts outperformed (>= 1.5x average), exact metrics, and likely topic/format/timing drivers.
   - **Underperformers & Diagnosis**: Posts below average with actionable improvement hypotheses.
   - **Next Actions**: Concrete publishing-time recommendations and 3–5 follow-up topic ideas.
5. Only call `save_note` if the user asks to save the review back to their Songguo workspace.

## Workflow 2: Cross-Platform Comparison & Topic Ideation (选题建议)

When the user asks "下期写什么", "哪个平台表现更好", or "同行最近爆了什么":

1. Call `list_works` over `90d` sorted by `views` to identify proven themes.
2. Call `compare_platforms` to contrast how the same topic performed across WeChat, Xiaohongshu, Bilibili, Douyin, and WeChat Channels.
3. Call `get_peers_status` to check whether peer WeChat Official Account monitoring is enabled:
   - If enabled and peers exist, call `list_peer_articles` (`days: 14, hotOnly: true`) and optionally `status: "inspire"` to pull saved inspiration posts.
   - If not enabled, skip peer tools cleanly without upselling repeatedly.
4. Propose **5 concrete topic pitches**, each with:
   - Suggested working title
   - Best-fit platform(s)
   - Data-backed rationale citing real numbers from the creator's history or peer benchmarks

## Strict Data Integrity Rules

- **Never fabricate metrics**: Every view count, engagement rate, average multiple, or date must come directly from tool output.
- **Respect platform terminology**: Use 阅读/在看/留言 for WeChat Official Accounts, 观看/点赞/收藏 for Xiaohongshu, and 播放/点赞/收藏/评论 for Bilibili, Douyin, and WeChat Channels.
- **Security boundary**: Songguo never stores platform cookies on its servers (browser extension keeps sessions local), and AI tokens can be revoked anytime in the dashboard.
