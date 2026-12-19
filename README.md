# Pouchh website

Marketing site + Privacy Policy + Terms of Use for the Pouchh family money app.

## Live URLs

- Home: https://pouchh.app/
- Hebrew home: https://pouchh.app/he/
- About: https://pouchh.app/about.html
- Facts: https://pouchh.app/facts.html
- Privacy Policy: https://pouchh.app/privacy.html
- Terms of Use: https://pouchh.app/terms.html
- Confirm / reset email bridge: https://pouchh.app/auth.html (noindex)
- Open the app: https://pouchh.app/open.html (noindex)
- Delete account: https://pouchh.app/delete-account.html
- robots.txt: https://pouchh.app/robots.txt
- sitemap: https://pouchh.app/sitemap.xml
- llms.txt: https://pouchh.app/llms.txt
- Android app: https://play.google.com/store/apps/details?id=app.pouchh.family

Cloudflare Pages deploys replace the whole site from this folder. Keep `auth.html`, `open.html`, and `delete-account.html` in the repo so confirm-email and welcome links can open the app.

Do not upload `.env`, `.wrangler/`, or `.git/` with `wrangler pages deploy`. Deploy a clean copy of the public files only. Wrangler does not skip `.env` just because Git ignores it.

## Contact

hello@pouchh.app
