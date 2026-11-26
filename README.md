# Gallantri Industries website

Corporate website and **Hemp Academy** for **Gallantri Industries Inc** (gallantriindustries.com). It's a static site served by GitHub Pages; the domain and its DNS stay at Bluehost.

Plain HTML, CSS and a little JavaScript: no build step, no WordPress, no plugins, no tracking.

## Site map

| File | Page |
|---|---|
| `index.html` | Home: purpose, brand wall, value chain, why hemp (sourced stats), Academy, impact, partner call |
| `company.html` | Our Company: story, mission, vision, values, veteran & minority owned, Roadmap to 2030 |
| `businesses.html` | Businesses & Brands: HempTex, Gallantri Materials, Gallantri Building, Seeds & Farms, MyMomsHemp, Advisory, Zion Ventures |
| `capabilities.html` | Value chain, the four raw materials, markets, quality & compliance |
| `impact.html` | Planet & Society: UN SDGs, climate, Housing Our Heroes, community & workforce |
| `partner.html` | Ways to partner + Gallantri Advisory |
| `contact.html` | Contact details |
| `legal.html` | Disclosures, privacy, **image credits** |
| `academy/` | Hemp Academy: `index`, `hemp-101`, `history`, `uses`, `sustainability`, `policy`, `facts` (52 facts with topic filter), `sources` |
| `assets/css/site.css` | All styling. Brand colors are at the top (`--forest`, `--gold`, ...) |
| `assets/js/site.js` | Mobile menu, scroll reveal, fact filter |
| `assets/img/` | Photos and logos |

## How to edit

1. Open the file on github.com, click the pencil icon, change the text and **Commit changes**.
2. The live site updates in about a minute.

Tips:
- **Header and footer** are repeated in every page. To change a menu item, edit it in each `.html` file (GitHub's search helps).
- **Citations** like `[6]` link to `academy/sources.html#S6`. Add a new source there with the next number.
- **New image:** upload it to `assets/img/` and reference it as `assets/img/name.jpg` (or `../assets/img/name.jpg` inside `academy/`). If it isn't Gallantri's own photo, add its credit and license to `legal.html`.
- **New page:** copy an existing page, change the content, and add it to `sitemap.xml`.

## Content rules

- **Industrial hemp only.** No intoxicating or cannabis products, and no health claims.
- **Policy pages are dated.** Federal hemp rules change on Dec 11, 2026, and the 2026 Farm Bill is pending. Review `academy/policy.html`, Hemp 101's "Law update" box and policy facts (6, 39, 40, 51) whenever the law changes.
- **No investment details.** Never post fund terms, target returns or "invest now" language (Zion Ventures, company stock).
- **Don't publish unfiled inventions.** Describe R&D in general terms only until patent applications are filed.
- Keep image credits in `legal.html` for every Creative Commons photo.

## Going live on gallantriindustries.com (Bluehost)

The domain currently points to a WordPress + WooCommerce site on Bluehost hosting.

1. **Back up WordPress first:** WordPress admin → Tools → Export (all content), and a Bluehost backup. Export any WooCommerce orders or customers and newsletter subscribers.
2. In Bluehost: **Domains → gallantriindustries.com → DNS**:
   - `@` **A records**: remove `50.6.3.220`, add `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www`: CNAME → `keyston7.github.io` (it currently points to the bare domain)
   - **Leave the `mail` A record, MX and TXT records alone**, so `info@gallantriindustries.com` keeps working.
3. In GitHub: repo **Settings → Pages → Custom domain** = `gallantriindustries.com` → Save. When the certificate is issued, tick **Enforce HTTPS**.
4. Later: cancel Bluehost *hosting* only if nothing else uses it; keep the domain and email.

DNS changes can take up to an hour.
