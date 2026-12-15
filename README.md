# Mapleknot content drop (public)

Written by the Mapleknot cloud director (Claude scheduled task, repo mapleknot-ops). Read once a day by the public site job in
github.com/mapleknotco/mapleknotco (ops/daily.py `ingest_drop`), which validates everything before using it.

- `drop/manifest.json`: {"books": {slug: {title, ages, count, isbn, board, feed?, asin?}},
  "pins": [{id, book, kind, title (<=100), description (<=500), image: "drop/pins/<id>.png" (1000x1500 PNG), printable?: "drop/printables/<id>.pdf"}],
  "config": {verified_live: {slug: ASIN}, release_after: {slug: "YYYY-MM-DDTHH:MM"}, daily: 1-6, priority: [slugs]}}
- Pins are append-only: ids already ingested are ignored. To retire a pin, stop adding it; never reuse an id.
Mapleknot only. No credentials, no personal data.
