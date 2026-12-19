# BUG BUNTY

A mobile-friendly, permission-first website security check and responsible bug reporting demo.

## Deploy with GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then Save.
4. Wait for GitHub Pages to publish the site.

## What it does
- Validates a public HTTP(S) URL and blocks common localhost/private IPv4 targets in the browser.
- Checks whether the supplied URL uses HTTPS.
- Attempts one browser-based HEAD request to observe status and selected response headers when CORS permits.
- Saves submitted reports locally in the current browser using localStorage.

## Important limitations
This is a static front-end demo, not a penetration-testing scanner. Browser CORS prevents reliable inspection of many sites. “Not verified” does not mean a header is missing. It does not test for exploitable vulnerabilities, run payloads, crawl pages, or send reports to a server. Reports remain on the current device/browser only. A production service needs a secured backend, domain ownership verification, abuse controls, privacy policy, and a responsible disclosure process.

Only scan websites you own or have explicit permission to assess.