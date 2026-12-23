# YouTube sponsorships: which brands pay which channels

[![The YouTube sponsorship dataset, by Who Sponsors](cover.jpg)](https://whosponsors.org)

An open dataset of sponsored YouTube videos: the brand, the channel, when the ad runs, and the words, link or promo code that show it. Free for non-commercial use.

**Look up a channel or a brand: [whosponsors.org](https://whosponsors.org)**

| | On 23 December 2026 |
|---|---|
| Sponsorships | 488,984 |
| Brands | 37,770 |
| Channels | 36,691 |

The website is updated every day. The files here are dated copies.

## Download

| What | Format | Size |
|---|---|---|
| [Sponsorships](https://github.com/berkay-digital/youtube-sponsorships/releases/latest/download/verified.csv.gz) | CSV, gzip | 45 MB |
| [Sponsorships](https://github.com/berkay-digital/youtube-sponsorships/releases/latest/download/verified.parquet) | Parquet | 28 MB |
| [Creators advertising their own products](https://github.com/berkay-digital/youtube-sponsorships/releases/latest/download/own.csv.gz) | CSV, gzip | 0.8 MB |
| [1,000 rows to look at](sample.csv) | CSV | 0.3 MB |

Older copies are under [Releases](https://github.com/berkay-digital/youtube-sponsorships/releases). Today's files, and the whole database as SQLite, are at [whosponsors.org/data](https://whosponsors.org/data). The dataset is also on [Hugging Face](https://huggingface.co/datasets/whosponsors/youtube-sponsorships), [Kaggle](https://www.kaggle.com/datasets/berkaydigital/youtube-sponsorships-who-paid-which-channels) and [Zenodo](https://doi.org/10.5281/zenodo.25524587).

## What is in a row

One row is one brand in one marked ad.

| Column | What it holds |
|---|---|
| `video_id`, `url` | The video, and a link that opens it where the ad starts |
| `published_at` | When the video went up, in UTC |
| `channel_id`, `channel` | The channel |
| `brand_id`, `brand` | The brand |
| `start`, `end` | When the ad starts and ends, in seconds. Both are 0 when the whole video is marked |
| `disclosed` | Whether the video had YouTube's "Includes paid promotion" label when we checked |
| `links`, `promo_codes` | What the description links to, and the codes next to those links |
| `spoken_text`, `spoken_at` | The words that name the brand, and the second they are said |

The other columns are explained at [whosponsors.org/data](https://whosponsors.org/data). In the CSV, text that starts with `=`, `+`, `-` or `@` has an apostrophe in front, so that a spreadsheet does not run it as a formula. The Parquet file has none.

## Without downloading anything

- **[A channel's sponsors](https://whosponsors.org/channels)** or **[a brand's channels](https://whosponsors.org/brands)**, on the website
- **[A free API](https://whosponsors.org/api-docs)**, no key and no sign-up: `https://whosponsors.org/api/v1/tickets?brand=nordvpn&limit=5`
- **[Claude, ChatGPT or Cursor](https://whosponsors.org/mcp-setup)**, through the MCP server at `https://whosponsors.org/mcp`. Then ask "Who sponsors Linus Tech Tips?"

## Where it comes from

Viewers mark the ads in videos through [SponsorBlock](https://sponsor.ajay.app). For each marked ad, a language model reads the captions and the links in the description to work out who paid. Doubtful ads are left out. [How it is checked, and how often it is wrong](https://whosponsors.org/methodology)

Who Sponsors is independent. SponsorBlock, YouTube and the brands do not run or endorse it.

## What it can't tell you

- **It isn't every ad.** An ad nobody marked is missing. Small channels and channels not in English are thinner.
- **Some rows are wrong.** Each one links to the moment in the video, so you can check.
- **No prices.** The data does not say what a deal cost.
- **The newest weeks fill in late,** because viewers need time to mark new videos.

Found a wrong row? Open an issue with the video's address, or write to report@whosponsors.org.

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), the license of SponsorBlock's data. You may use and adapt it for non-commercial work if you credit SponsorBlock and Who Sponsors and share your changes under the same license.
