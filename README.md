# Cover Studio V2.1

A static, client-side cover generator with four templates, local photo processing,
1080 × 1440 PNG export, saved text settings, and optional offline PWA support.

## Local usage

Open `index.html` directly on a desktop, or run:

```sh
python3 -m http.server 8080
```

Run the command inside this directory. Open http://localhost:8080.
For LAN testing, use the computer's LAN IP from the phone on the same Wi-Fi.
Plain HTTP over LAN does not enable service workers.

## HTTPS deployment

Publish this directory as a static site using GitHub Pages or Cloudflare Pages.
Keep all files in the same directory. Open the HTTPS URL in iPhone Safari,
then use Share > Add to Home Screen. Wait for the initial offline cache to load.
No backend or API key is required.

## Notes

Text settings are saved locally; uploaded photos are not persisted.
The included demo image is AI-generated. Replace sample sports metrics with actual data.
Use JPG or PNG if HEIC decoding fails. Native sharing depends on browser support;
the exported image preview provides a long-press saving fallback.
Fonts use system fallbacks. iOS installation and sharing require device testing.

## V2.1

Mobile typography, template tabs, collapsible advanced settings, photo drag/pinch, and fixed export controls. Replace index.html and sw.js in the existing repository. Reopen the app after the new service worker activates.
