audience: deployers
level: patch
---
The UI now serves the hashed files under `/assets/` with `Cache-Control: public, max-age=31536000, immutable`, instead of a one-day `must-revalidate` lifetime. Browsers and CDNs can keep these files until a new build changes their names. `.woff2` fonts now get this header too. Headers for `index.html` and `/static/env.js` are unchanged (no `Cache-Control` is set for them).
