# X (Twitter) limits

Character, media and daily activity limits on X, each with a link to the X page that states it. Last checked: 2026-12-30.

The same data is in [`limits.json`](limits.json) for use in code.

## Posts

| Limit | Value | Note | Source |
|---|---|---|---|
| Post length | 280 weighted characters |  | [docs.x.com](https://docs.x.com/fundamentals/counting-characters) |
| Post length, Premium tiers | 25,000 characters |  | [help.x.com](https://help.x.com/en/using-x/x-premium) |
| Characters used by any link | 23 characters |  | [docs.x.com](https://docs.x.com/fundamentals/counting-characters) |
| Characters used by one emoji or CJK character | 2 characters |  | [docs.x.com](https://docs.x.com/fundamentals/counting-characters) |
| Time to edit a post, Premium tiers | 1 hour | X says the number of edits is limited but gives no figure. | [help.x.com](https://help.x.com/en/using-x/x-premium) |

## Daily activity

| Limit | Value | Note | Source |
|---|---|---|---|
| Original posts per day, unverified accounts | 50 posts | Split into smaller semi-hourly windows. The same page also mentions 2,400 updates per day in its troubleshooting section. | [help.x.com](https://help.x.com/en/rules-and-policies/x-limits) |
| Replies per day, unverified accounts | 200 replies | Split into smaller semi-hourly windows. | [help.x.com](https://help.x.com/en/rules-and-policies/x-limits) |
| Direct messages sent per day | 500 messages |  | [help.x.com](https://help.x.com/en/rules-and-policies/x-limits) |
| Follows per day | 400 follows | Technical limit. X has separate rules against aggressive following. | [help.x.com](https://help.x.com/en/rules-and-policies/x-limits) |

## Account

| Limit | Value | Note | Source |
|---|---|---|---|
| Accounts you can follow before a follower ratio applies | 5,000 accounts | The ratio differs per account and X does not publish it. | [help.x.com](https://help.x.com/en/rules-and-policies/x-limits) |
| Email address changes per hour | 4 changes |  | [help.x.com](https://help.x.com/en/rules-and-policies/x-limits) |

## Profile

| Limit | Value | Note | Source |
|---|---|---|---|
| Username length | 15 characters | Must be more than 4 characters. Letters, numbers and underscores only. | [help.x.com](https://help.x.com/en/managing-your-account/change-x-handle) |
| Bio length | 160 characters |  | [help.x.com](https://help.x.com/en/managing-your-account/how-to-customize-your-profile) |
| Recommended profile photo | 400x400 pixels |  | [help.x.com](https://help.x.com/en/managing-your-account/how-to-customize-your-profile) |
| Recommended header image | 1500x500 pixels |  | [help.x.com](https://help.x.com/en/managing-your-account/how-to-customize-your-profile) |

## Media

| Limit | Value | Note | Source |
|---|---|---|---|
| Photos per post | 4 photos | The API media guide (docs.x.com/x-api/media/quickstart/best-practices) says 20, while the help center and the API post guide say 4. | [help.x.com](https://help.x.com/en/using-x/how-to-post) |
| Photo file size | 5 MB | GIF, JPEG and PNG. | [help.x.com](https://help.x.com/en/using-x/posting-gifs-and-pictures) |
| Animated GIF file size on the web | 15 MB | 5 MB on mobile. | [help.x.com](https://help.x.com/en/using-x/posting-gifs-and-pictures) |
| Image description (alt text) | 1,000 characters |  | [help.x.com](https://help.x.com/en/using-x/picture-descriptions) |
| Video length, no subscription | 140 seconds | Limits for posting through the API are different. | [help.x.com](https://help.x.com/en/using-x/x-videos) |
| Video file size, no subscription | 512 MB |  | [help.x.com](https://help.x.com/en/using-x/x-videos) |
| Video length, Premium tiers | 3 hours | Approximate. On x.com and X for iOS only. | [help.x.com](https://help.x.com/en/using-x/x-premium) |
| Video file size, Premium tiers | 8 GB |  | [help.x.com](https://help.x.com/en/using-x/x-premium) |

## Polls and lists

| Limit | Value | Note | Source |
|---|---|---|---|
| Poll choices | 4 choices | Minimum 2. | [help.x.com](https://help.x.com/en/using-x/x-polls) |
| Characters per poll choice | 25 characters |  | [help.x.com](https://help.x.com/en/using-x/x-polls) |
| Shortest poll | 5 minutes |  | [help.x.com](https://help.x.com/en/using-x/x-polls) |
| Longest poll | 7 days |  | [help.x.com](https://help.x.com/en/using-x/x-polls) |
| List name length | 25 characters | Cannot begin with a number. | [help.x.com](https://help.x.com/en/using-x/x-lists) |

## What is not here

Limits that X does not publish are left out, including the follow ratio above 5,000 and any verified account posting limit. Blog posts and forum answers are not used as sources.

## Corrections

X changes these numbers without notice. If one is out of date, open an issue with a link to the X page that shows the new value.

## Free tools that use these limits

- [Character Counter](https://twigor.com/tools/twitter-character-counter/) counts links, emoji and CJK the way X does.
- [Image Resizer](https://twigor.com/tools/twitter-image-resizer/) crops images to X sizes.

Maintained by [Twigor](https://twigor.com/tools/), an X growth service that also publishes free X tools. Not affiliated with X Corp. MIT license.
