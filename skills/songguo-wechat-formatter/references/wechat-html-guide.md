# WeChat Official Account HTML & Theme Reference

Source: [Songguo Board WeChat Formatter](https://songguo.lzkz.top/tools/wechat-formatter)

## 14 Curated Built-in Themes

| Theme ID | Name | Accent | Best For | Visual Style |
| --- | --- | --- | --- | --- |
| `coral` | 松果橙 | `#F0662F` | Lifestyle, food, personal accounts | Warm coral accent bar headings & warm quotes |
| `ink` | 极简墨 | `#1D1D26` | Long-form essays, interviews | Minimalist monochrome typography with generous whitespace |
| `azure` | 科技蓝 | `#2F6BFF` | Product, internet, tech articles | Solid tag H2 headings, crisp blue highlights |
| `pine` | 松林绿 | `#2F7D5B` | Tutorials, reading notes | Underlined headings, calm green accents |
| `wechat` | 微信绿 | `#07A35A` | Service notices, official accounts | Square-accent headings matching native WeChat UI |
| `violet` | 雅致紫 | `#7357E8` | Courses, checklists, paid knowledge | Auto-numbered `01`, `02`, `03` H2 headings |
| `amber` | 暖阳黄 | `#E8A100` | Career, personal growth, tips | Highlighter-style headings and bold emphasis |
| `sakura` | 樱花粉 | `#E25B86` | Relationships, beauty, parenting | Centered headings with soft rounded quotes |
| `mint` | 薄荷 | `#159A8C` | Health, travel, family | Pill-shaped headings with airy margins |
| `navy` | 商务蓝 | `#1F4E8C` | Industry reports, B2B analysis | Bold vertical stripe headings, clean tables |
| `journal` | 报刊红 | `#B4322B` | News, commentary, finance | Double-ruled newspaper-style headings |
| `terminal` | 代码手记 | `#0E8F6E` | Coding tutorials, open-source | Monospace `##` prefix headings for code-heavy posts |
| `paper` | 书页 | `#8A5A36` | Essays, book reviews, storytelling | Warm cream paper background (`#FBF7EF`) with serif body |
| `grid` | 方格笔记 | `#3B6FB6` | Study notes, journals, exam prep | Subtle grid paper backdrop with highlighter emphasis |

## Recommended Typography Defaults

- **Body font size**: `16px` (`15px` for dense technical posts)
- **Line height**: `1.75`
- **Letter spacing**: `0.5px`
- **Paragraph vertical margin**: `16px 0`
- **Primary text color**: Dark charcoal (`#222`–`#333`), avoiding pure `#000000` for softer mobile reading

## Callout Syntax Supported

GitHub / Obsidian callouts render as styled cards in WeChat HTML:

```markdown
> [!TIP] Pro Tip
> Keep your WeChat title under 64 characters and lead with a clear takeaway.
```

Supported types: `NOTE`, `TIP`, `IMPORTANT`, `WARNING`, `CAUTION` (and common aliases like `INFO`, `SUMMARY`, `HINT`, `SUCCESS`, `DANGER`, `BUG`).

## Common WeChat Editor Pitfalls

1. **Nested `<ul>`/`<ol>` margin bugs**: WeChat's editor often resets list indentation. Using explicit `<section>` flex/table rows with custom markers guarantees consistent rendering on both iOS and Android WeChat clients.
2. **External URLs**: Non-`mp.weixin.qq.com` links cannot be clicked in ordinary Official Account posts. Always enable `--footnotes` so readers can still see the referenced URLs at the bottom.
3. **Leading H1 duplication**: WeChat displays the article title separately above the body. Enable `--hide-title` when your Markdown starts with `# Article Title`.
4. **Code wrapping**: Long lines wrap awkwardly in narrow mobile viewports. Always preserve `white-space: pre` or `nowrap` inside an `overflow-x: auto` container marked with `data-ignore-width=""`.
