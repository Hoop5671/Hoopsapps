# Hoopsapps

The landing page for **hoopsapps.com**: one tile per app. Each app lives in its own repository and Cloudflare Pages project on its own subdomain.

| App | Address | Repository |
|---|---|---|
| Wave Residences Portal | waves.hoopsapps.com | wave-desk |

**Add an app:** copy the `<a class="app">` block in `index.html`, change the name, description and address, and commit. Cloudflare redeploys in a minute or two.

**Cloudflare setup (once):** Workers & Pages → Create application → Pages → Import an existing Git repository → `Hoopsapps`. Production branch `main`, framework preset None, build command empty, build output directory `/`. Then Custom domains → Set up a custom domain → `hoopsapps.com` (and `www.hoopsapps.com` if you want it).
