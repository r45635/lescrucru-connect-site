# lescrucru-connect-site

Public home page, privacy policy and terms of **Les CruCru Connect**, served by GitHub Pages at
<https://connect.lescrucru.com/>. Google requires these pages to publish the OAuth app in production.

Plain static HTML: no build step, no tracker, no external font or script. Edit the files and push to `main`.

| File | URL |
|---|---|
| `index.html` | `/` (OAuth consent screen "App home page") |
| `privacy.html` | `/privacy.html` (OAuth "Privacy policy"), carries the exact Limited Use sentence |
| `terms.html` | `/terms.html` (OAuth "Terms of service") |
| `CNAME` | custom domain for GitHub Pages |

DNS: `connect.lescrucru.com` CNAME `r45635.github.io.` at Netim.

Never put an account address, a client ID or any secret in this repository: it is public.
