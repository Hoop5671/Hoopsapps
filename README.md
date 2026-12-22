# Hoopsapps

The landing page for **hoopsapps.com**: one tile per app. Each app lives in its own repository and Cloudflare Pages project on its own subdomain.

| App | Address | Repository |
|---|---|---|
| Wave Residences Portal | waves.hoopsapps.com | wave-desk |

**Add an app:** copy the `<a class="app">` block in `index.html`, change the name, description and address, and commit. Cloudflare redeploys in a minute or two.

**Deployment:** automatic. `.github/workflows/deploy.yml` deploys every push to `main` to the Cloudflare Pages project `hoopsapps` and connects `hoopsapps.com` and `www.hoopsapps.com`. It needs the repository secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` (Settings → Secrets and variables → Actions), the same values as in wave-desk.
