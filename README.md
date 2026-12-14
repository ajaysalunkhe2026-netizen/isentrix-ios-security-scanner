# iSentrix — iOS Security Scanner

A mobile-first landing page for a transparent, browser-based iPhone diagnostics prototype.

## Current scope

- Animated iPhone-inspired device visual and scanning interface.
- User-initiated browser diagnostics for secure context, Web Crypto availability, browser storage API availability, browser-reported platform, and online status.
- Results are presented locally in the browser with an explicit scope notice.

## Important limitation

A normal website cannot perform a full iOS device security scan. This prototype does not inspect iOS system files, installed apps, messages, device-wide malware, configuration profiles, or hardware. It does not establish a physical USB connection to an iPhone. The Connect iPhone control starts browser-visible checks in the current session; it must not be presented as a complete security verdict.

## Run locally

Open `index.html` in a modern browser. Some browser APIs, including Web Crypto, require a secure context such as HTTPS or localhost.

## Deployment

This is a static HTML page and can be hosted on GitHub Pages, Cloudflare Pages, or another static host.
