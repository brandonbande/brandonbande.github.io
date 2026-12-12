# DNS at WebZim: add the IPv6 (AAAA) records

The domain `brandonbande.co.zw` is registered with WebZim, and its DNS is hosted on
`ns1.webzim.net` and `ns2.webzim.net`. The site itself is served by GitHub Pages.

## Why

Google Search Console reported **"Robots.txt unreachable"** and **"Not available due
to a site-wide issue"**. The site and `robots.txt` load correctly. However, public
resolvers (Google `8.8.8.8`, Cloudflare `1.1.1.1`) timed out on IPv6 (`AAAA`) lookups
for the domain, which had no AAAA records. When Googlebot's DNS lookup fails, it treats
robots.txt as unreachable and crawls nothing.

Adding GitHub Pages' IPv6 addresses gives those lookups a real answer, and lets IPv6
visitors reach the site directly.

## The records

Keep the four existing `A` records. Add four `AAAA` records:

| Type | Name / Host | Value | TTL |
|---|---|---|---|
| A | `@` (brandonbande.co.zw) | `185.199.108.153` | 3600 (keep) |
| A | `@` | `185.199.109.153` | 3600 (keep) |
| A | `@` | `185.199.110.153` | 3600 (keep) |
| A | `@` | `185.199.111.153` | 3600 (keep) |
| **AAAA** | `@` | `2606:50c0:8000::153` | 3600 |
| **AAAA** | `@` | `2606:50c0:8001::153` | 3600 |
| **AAAA** | `@` | `2606:50c0:8002::153` | 3600 |
| **AAAA** | `@` | `2606:50c0:8003::153` | 3600 |

Leave the `www` record as it is. It already redirects to `https://brandonbande.co.zw`.

The addresses come from GitHub's own instructions:
[Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site#configuring-an-apex-domain).

## Steps in WebZim

WebZim's menu names may differ slightly from these. Look for "DNS", "Zone Editor" or
"Manage DNS".

1. Sign in to the WebZim client area.
2. Open **Domains → My Domains**, then choose `brandonbande.co.zw`.
3. Open the DNS management page. In cPanel this is **Zone Editor → Manage**. In the
   client area it is **DNS Management** or **Manage DNS**.
4. Click **Add Record** and set:
   - **Type:** `AAAA`
   - **Name / Host:** `@`, or `brandonbande.co.zw.` if the form wants the full name
     (note the trailing dot)
   - **Address / Value:** `2606:50c0:8000::153`
   - **TTL:** `3600`, or the default
5. Save, then repeat for `2606:50c0:8001::153`, `2606:50c0:8002::153` and
   `2606:50c0:8003::153`.
6. Don't delete or change the `A` records or the `www` record.

If the panel offers no `AAAA` type, ask WebZim support to add the four records above,
or to fix why AAAA queries for the domain time out.

## Check that it worked

Changes can take up to a few hours to spread across the internet.

```sh
nslookup -type=AAAA brandonbande.co.zw 8.8.8.8     # should list the four 2606:50c0:... addresses
nslookup -type=AAAA brandonbande.co.zw 1.1.1.1     # same, with no "timed out"
curl.exe -6 -I https://brandonbande.co.zw/robots.txt   # 200 over IPv6, if your network has IPv6
# In PowerShell, type curl.exe: plain "curl" runs a different PowerShell command.
```

Then, in Google Search Console:

1. Use **URL Inspection → Test live URL** on `https://brandonbande.co.zw/`. It should say
   "URL is available to Google".
2. Click **Request indexing**.
3. Under **Sitemaps**, submit `https://brandonbande.co.zw/sitemap.xml`.
4. Over the next few days, check **Settings → Crawl stats → Host status** to confirm
   robots.txt fetch and DNS resolution show no failures.

## If it still fails

Move the DNS hosting, not the domain, to Cloudflare's free plan:

1. Add the site in Cloudflare.
2. Recreate the A, AAAA and `www` records there. Set them to **DNS only** (grey cloud)
   so GitHub Pages can manage the HTTPS certificate.
3. At WebZim, change the nameservers to the two Cloudflare gives you.

The domain stays registered with WebZim.
