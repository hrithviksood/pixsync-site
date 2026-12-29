# PixSync site

Privacy policy and support pages for the PixSync app, served by GitHub Pages at https://pixsync.app.

| Page | Address | File |
| --- | --- | --- |
| Home | https://pixsync.app/ | `index.html` |
| Privacy policy | https://pixsync.app/privacy/ | `privacy/index.html` |
| Support | https://pixsync.app/support/ | `support/index.html` |

The app's About section in Settings links to the privacy and support addresses, so keep those paths as they are.

## Editing

Plain HTML with one shared stylesheet, `style.css`. There is no build step: push to `main` and Pages publishes it.

When the privacy policy changes, update its effective date. Sections to add if they ship:

- Connection and usage events sent to Honeycomb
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
