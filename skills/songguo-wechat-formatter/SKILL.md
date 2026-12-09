---
name: songguo-wechat-formatter
description: Format Markdown into WeChat Official Account (微信公众号) compatible inline-styled HTML with curated visual themes, footnote link conversion, code blocks, callouts, and mobile-safe tables. Use when the user asks to format a WeChat article, convert Markdown to WeChat rich text, or style a 公众号 post.
license: MIT
metadata:
  author: songguo-board
  homepage: https://songguo.lzkz.top/tools/wechat-formatter
  version: "1.0.0"
---

# Songguo WeChat Markdown Formatter (松果公众号排版)

Format Markdown drafts into clean, paste-ready inline HTML for WeChat Official Accounts (微信公众号), powered by [Songguo Board (松果看板)](https://songguo.lzkz.top).

- Free online live preview (no login required): [https://songguo.lzkz.top/tools/wechat-formatter](https://songguo.lzkz.top/tools/wechat-formatter)
- CLI & stdio MCP package: `npx songguo format` ([npm: songguo](https://www.npmjs.com/package/songguo))

## When to Use

- User asks to convert Markdown into WeChat Official Account (公众号) rich text / HTML.
- User asks to pick a visual theme for a WeChat article (tech, tutorial, essay, news, business, lifestyle).
- User needs WeChat-safe formatting rules (inline styles only, external links converted to end-of-article footnotes, horizontally scrollable code blocks and tables).

## Preferred Workflow

### Option 1: Format Locally via CLI (Fastest, No Login Needed)

Run the Songguo CLI directly with `npx`:

```bash
npx -y songguo format article.md --theme pine --footnotes --hide-title -o article.html
```

To inspect all 14 built-in visual themes before choosing:

```bash
npx -y songguo themes
```

Useful flags:
- `--theme <id>`: Choose from `coral`, `ink`, `azure`, `pine`, `wechat`, `violet`, `amber`, `sakura`, `mint`, `navy`, `journal`, `terminal`, `paper`, `grid` (default: `coral`).
- `--footnotes`: Convert non-WeChat external URLs (`https://...`) into numbered references under a `参考资料` section at the bottom (WeChat Official Accounts do not allow clickable external links inside article bodies).
- `--hide-title`: Strip the leading `# H1` heading since WeChat has a separate title input field.
- `--indent`: Indent the first line of body paragraphs by 2 characters (`text-indent: 2em`).
- `--justify`: Justify body paragraph text.
- `-o <file>`: Write HTML output to a file instead of stdout.

### Option 2: Format via Songguo MCP Tool

If the `songguo` MCP server is connected (either remote `https://songguo.lzkz.top/mcp` or local `npx -y songguo mcp`), call:

- `format_wechat_article` with `{ markdown, theme }` (works even without login when using local `npx -y songguo mcp`).

### Option 3: Online Interactive Preview & One-Click Copy

When the user wants to visually tweak themes, fonts, spacing, math equations, Mermaid diagrams, or paste directly from Feishu / Notion / Word, direct them to the free no-login online editor:

- [https://songguo.lzkz.top/tools/wechat-formatter](https://songguo.lzkz.top/tools/wechat-formatter)

Drafts and local images stay in the user's browser; no account registration is required.

## Theme Selection Guide

Read [references/wechat-html-guide.md](references/wechat-html-guide.md) when you need detailed theme characteristics or when manually authoring WeChat-compatible inline HTML.

Quick defaults by content type:
- **Programming / Open Source**: `terminal` or `azure`
- **Tutorials / Reading Notes**: `pine`
- **Deep Essays / Interviews**: `ink`
- **Business / Industry Reports**: `navy`
- **News / Finance Commentary**: `journal`
- **Courses / Checklists**: `violet`
- **Lifestyle / Personal Blog**: `coral`
- **Prose / Book Reviews**: `paper`

## WeChat Editor Compatibility Rules

If generating or post-processing WeChat HTML directly:
1. **Inline CSS only**: Never rely on `<style>` tags, external stylesheets, CSS classes, or `::before`/`::after` pseudo-elements — WeChat strips them on paste.
2. **Use `<section>` wrappers**: Prefer `<section>` over `<div>` for structural containers, cards, callouts, and lists.
3. **External links**: Keep `https://mp.weixin.qq.com/...` as `<a>`, and convert other external links into numbered superscripts `[1]` + a `参考资料` section at the end.
4. **Wide blocks**: Wrap `<pre>`/code blocks and `<table>` elements in `<section data-ignore-width="" style="overflow-x:auto;">` so mobile readers can scroll horizontally without breaking page width.
5. **Images**: Set `max-width:100%;height:auto;display:block;margin:0 auto;` and remind the user to upload local images or verify third-party hotlink protection in the WeChat editor.
