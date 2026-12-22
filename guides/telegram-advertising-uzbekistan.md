# Telegram Advertising in Uzbekistan: Direct Placements vs. Telegram Ads

Practical guide to choosing between direct channel sponsorships (seeding) and official Telegram Ads in Uzbekistan. For channel vetting and campaign management, see [munaagency.uz](https://munaagency.uz/) and [munaads.uz](https://munaads.uz/).

## Direct Channel Placements vs. Official Telegram Ads

| Criterion | Direct Channel Placements | Official Telegram Ads |
|---|---|---|
| Format | Full native post (text + image/video + clickable CTA link) | Short sponsored text message (up to 160 chars) |
| Targeting | Channel-by-channel selection (regional, news, niche, creator) | Channel list, topics, language, and user cohorts |
| Creative Flexibility | High (long-form Uzbek/Russian storytelling, visuals, promo codes) | Compact copy only; strict moderation rules |
| Fraud Risk | Requires pre-booking TGStat audit (views curve + subscriber dynamics) | Platform-level impression billing (CPM) |
| Attribution | Dedicated UTM link per channel + 24h / 48h view screenshots | Platform click stats + UTM / bot start-parameter tracking |

## Pre-Launch UTM & Tracking Standard

1. Assign **one unique UTM link per channel** (`utm_source=telegram&utm_medium=cpc_or_post&utm_campaign=...&utm_content=channel_handle`).
2. Test every link on mobile iOS and Android before sending final copy to channel admins.
3. Capture timestamped screenshots and view counts at **24 hours** and **48 hours** after publication, then merge with client-side click data to calculate true CTR and CPC.
4. Use the open calculator in [`Muna-Media/uzbekistan-marketing-calculators`](https://github.com/Muna-Media/uzbekistan-marketing-calculators) to compute ERR24, CPM, CPC, and flag abnormal view spikes.
