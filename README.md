# PixSync site

The PixSync website: a home page that shows off the app, plus the privacy policy and support pages. Served by GitHub Pages at https://pixsync.app. PixSync is by small hour.

| Page | Address | File |
| --- | --- | --- |
| Home | https://pixsync.app/ | `index.html` |
| Privacy policy | https://pixsync.app/privacy/ | `privacy/index.html` |
| Support | https://pixsync.app/support/ | `support/index.html` |

The app's About section in Settings links to the privacy and support addresses, so keep those paths as they are.

## Editing

Plain HTML with one shared stylesheet, `style.css`. There is no build step: push to `main` and Pages publishes it.

- Colours: warm near-black `#0D0C0F` from the app icon, paper `#ECE8E1`, PixSync orange `#DE5301`.
- Type: Instrument Serif for headings, Work Sans (the app's typeface) for text. Both are served from `assets/fonts/` under the SIL Open Font License (the `OFL-*.txt` files), so the site loads nothing from other sites.
- The phone screens on the home page are drawn in HTML and CSS from the app's design. The gallery thumbnails are plain tones, not photos.
- `assets/og-pixsync.png` is the picture shown when the site is shared on social media or in messages.
- `robots.txt` and `sitemap.xml` help search engines find the three pages.
- When the app is on the App Store, replace the two "Coming soon for iPhone" buttons on the home page with the App Store link.

When the privacy policy changes, update its effective date. Sections to add if they ship:

- In-app purchases for PixSync Pro
- Any Location permission
- The demo camera, which downloads sample photos from Amazon S3 (PIX-63)

Support page items to add back when they ship: the Wi-Fi-only cameras (PIX-9), iPad (PIX-74), the demo camera (PIX-63) and Settings > About for the version (PIX-68).

## Hosting

- GitHub Pages deploys from `main`, root folder.
- The `CNAME` file sets the custom domain, `pixsync.app`. Enforce HTTPS is on in the Pages settings.
- DNS for `pixsync.app`:
  - A records on `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
  - AAAA records on `@`: 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
  - CNAME on `www`: hrithviksood.github.io
