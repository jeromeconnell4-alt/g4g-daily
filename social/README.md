# Social media leads (written by Muse)

Muse scans social media every morning for Las Vegas casino and gaming-bar promotions that may not be on the web,
and saves one file per day here **before 6:00 AM Pacific**:

`social/YYYY-MM-DD.json` – a JSON array, one object per promotion:

```json
[
  {
    "property": "Ellis Island",
    "what": "Short summary in plain words",
    "when": "Days, dates and times as posted",
    "requirements": "Card, points, age, etc., or \"not listed\"",
    "post_url": "https://www.instagram.com/p/...",
    "account": "@ellisislandlv",
    "official": true,
    "posted": "2026-12-27",
    "notes": "Anything uncertain"
  }
]
```

Rules for Muse:
- Only write inside the `social/` folder. Never change `daily/`, `.github/` or any other file — `daily/` feeds the live website.
- `official` is `true` only when the post is from the casino's or bar's own verified account.
- Las Vegas area only, running now or starting within the next 14 days, 21+.
- Summaries in your own words; no hype; never present a long-shot top prize as what people will get.

How they are used: the 6:42 AM roundup reads today's file as leads. A lead goes into the roundup and onto the website
only if it comes from the property's own official account (or is confirmed on its official website). Everything else is skipped.
