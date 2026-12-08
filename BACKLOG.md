# Website backlog (future work, not scheduled)

## W1 — Move the domain to Cloudflare
**Status:** backlog, owner decides when. Today the site is GitHub Pages with the custom domain `junguyen.me` (`CNAME`).

Steps:
1. Buy or transfer the domain to Cloudflare (or point the existing domain's nameservers at Cloudflare) and add the zone.
2. DNS records, **DNS-only (grey cloud) at first** so GitHub can issue the certificate:
   - `CNAME www → diraclol.github.io`
   - apex `A` records `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
     and `AAAA` `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
     (GitHub Pages addresses — re-check against GitHub's docs at the time).
3. If the domain name changes: update `CNAME` in this repo and the Pages setting
   (`gh api -X PUT repos/Diraclol/Diraclol.github.io/pages -f cname=<domain>`).
4. Wait for the certificate, then re-enable **Enforce HTTPS** in the Pages settings.
5. Optional, after HTTPS works: turn on the Cloudflare proxy (orange cloud) with SSL mode **Full (strict)**, plus caching
   and analytics. Verify that the Pages certificate keeps renewing.
6. Update links in `README.md` and any page that mentions the old domain; keep the old domain redirecting until it lapses.

## W2 — Maybe later: host it outside GitHub Pages
Cloudflare Pages could build and serve the same static files with preview deployments. Only worth it if Pages
limits something. Not decided.
