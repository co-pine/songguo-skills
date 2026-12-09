# Chinese Creator Platform Publishing Specifications

Maintained by [Songguo Board (松果看板)](https://songguo.lzkz.top).

## Platform Rules Summary

| Platform | ID | Max Title | Max Body | Max Images | Max Videos | Cover Required | Core Metrics |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 微信公众号 (WeChat MP) | `wechat-mp` | 64 chars | 20,000 chars | 20 | 1 | Yes | 阅读、点赞、在看、留言、分享、粉丝 |
| 小红书 (Xiaohongshu) | `xiaohongshu` | 20 chars | 1,000 chars | 18 | 1 | Yes | 观看、点赞、收藏、评论、分享、粉丝 |
| 哔哩哔哩 (Bilibili) | `bilibili` | 80 chars | 20,000 chars | 9 | 1 | Yes | 播放、点赞、收藏、评论、分享、粉丝 |
| 抖音 (Douyin) | `douyin` | 55 chars | 1,000 chars | 35 | 1 | No | 播放、点赞、收藏、评论、分享、粉丝 |
| 视频号 (WeChat Channels) | `channels` | 30 chars | 1,000 chars | 18 | 1 | No | 播放、点赞、收藏、评论、分享、粉丝 |

## Platform-Specific Guides

- WeChat Official Accounts Analytics Guide: [https://songguo.lzkz.top/data/wechat](https://songguo.lzkz.top/data/wechat)
- Xiaohongshu Analytics Guide: [https://songguo.lzkz.top/data/xiaohongshu](https://songguo.lzkz.top/data/xiaohongshu)
- Bilibili Analytics Guide: [https://songguo.lzkz.top/data/bilibili](https://songguo.lzkz.top/data/bilibili)
- Douyin Analytics Guide: [https://songguo.lzkz.top/data/douyin](https://songguo.lzkz.top/data/douyin)
- WeChat Channels Analytics Guide: [https://songguo.lzkz.top/data/channels](https://songguo.lzkz.top/data/channels)

## Checklist Before Pushing Drafts

1. Title length fits within each platform's strict `titleMax` limit (especially Xiaohongshu's 20-character cap).
2. Body length fits within `bodyMax` without awkward mid-sentence truncation.
3. Required covers are supplied by the user (HTTPS URL or local path when using the local browser connector).
4. External URLs in WeChat Official Account drafts are converted to end-of-article footnotes (`--footnotes`).
5. Never reuse copyrighted images from reference articles without permission.
