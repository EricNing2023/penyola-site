# Penyola website

Public site for the Penyola iOS app, pushed to the EricNing2023/penyola-site repository and served by GitHub Pages
from the root of `main` at the custom domain
https://penyola.com (the `CNAME` file sets it; DNS is at Cloudflare, records DNS-only).
The old EricNing2023/penyola repository (https://ericning2023.github.io/penyola/) is frozen as the support site the
1.0 App Store listing points to; this checkout keeps it as the `legacy` remote with pushing disabled.

- `demo.html` in-browser demo of the free Jingshan guide (data exported from penyola-release by `build_demo()`)
- `index.html` home · `support.html` support + FAQ (App Store Support URL is the site root)
- `privacy.html` (App Store Privacy Policy URL) · `terms.html` · `credits.html`

The HTML files are generated. Edit `build.py` (home and support copy) or `assets/site.css`, then run:

    python3 build.py            # reads ../penyola-release by default

`support.html` is frozen at the published version by the user's decision: `build.py` skips writing it (`FROZEN`),
so its copy and footer in `build.py` no longer reach the live page. Never commit a change to it without the user's
approval; if it ever shows as modified, restore it with `git checkout -- support.html` before committing.

Planning guides: copy in `articles.py`, rendered by `build.py` into folder URLs (`forbidden-city/…/`, `/guides/` hub, `/press/`).
Every ticket, hours or timing fact needs an official source; mark unchecked ones `[[…]]` and set `CHECK = True` to highlight them locally.
Third-party photos and videos live in `media.py`: Wikimedia Commons files (public domain, CC0, CC BY, CC BY-SA only), credited
on the guide that uses them and on `credits.html`, never watermarked. The Forbidden City walk video appears on
`forbidden-city/half-day-route/` (embed, chapters, full transcript, VideoObject) only once `youtube_id` and `upload_date` are set;
when it goes live, add a sentence about the YouTube embed (youtube-nocookie) to the website section of the privacy page.

Privacy, terms and credits take their text from the legal files the app bundles
(`penyola-release/app/engine/iphone/Maps/ScenicResources/legal/`), so rebuild whenever those change.
The support email comes from `penyola-release/release-config.json`.

This repository replaces the output of `penyola-release/tools/build_site.py`
(`penyola-artifacts/site/`). Do not push from that older checkout, or the site reverts to the plain version.

Fonts: Manrope, SIL Open Font License 1.1 (`assets/fonts/OFL.txt`).

`RELEASED = True` in `build.py` (live since 2026-11-06): the badges link to the App Store and pages carry the Smart App Banner.
`robots.txt` must stay open to every crawler, AI crawlers included (GPTBot, Google-Extended, CCBot and the rest), for pages and images
(user's decision, 2026-11-10). penyola.com is DNS-only at Cloudflare, so Cloudflare's bot blocking does not apply; keep it that way.

## Files for AI assistants and agents (ships with 1.0.1)

`AGENT_FILES` in `build.py` writes `llms.txt` (a Markdown index for AI assistants) and `guides.json` (the same as data):
what Penyola is and costs, every guide the app ships (read from the release tree's `site_catalog.json` and
`hosted_catalog.json`, so the list follows the app), the planning guides filed under the guide they cover
(`GUIDE_PAGES`), and each page's last-checked date and official sources. Text only: no coordinates or map data.
It stays off until 1.0.1 is live (user, 2026-11-30). Preview without touching the repository by building a copy with
`--agent-files`. Release-day steps are in `penyola-release-v2/PLAN-1.01.md` under "Website for 1.0.1".
Map images carry a visible "© Penyola · penyola.com" credit, repeated as text under the map.
The build also writes `robots.txt`, `sitemap.xml` and the IndexNow key file; after a push run
`python3 ../penyola-release/tools/ping_indexnow.py`.

The "In the works" section on the home page (`NEXT` in `build.py`) previews maps still in development (area-focused site maps only, no mountain landscapes),
from `penyola-artifacts/test-catalog/`. It promises no dates. Update it as guides ship.

For a targeted publication without rebuilding unrelated pages or demo assets:

    python3 build.py --only chengdu-panda-base/south-gate-walk/index.html guides/index.html

This still updates the complete sitemap and crawler files. Chengdu is a web planning guide; it makes no claim that the App Store app includes this destination.
