# Action plan: 1 December 2026 audit

Ordered by likely impact. Every patient-facing change goes through the AHPRA and brand checks in CLAUDE.md before it ships. Items marked **James** need a person.

## Needs James (decisions and logins)

1. **Fix the Search Console data feed.** `/api/seo-data/` returns 401 for the secret the routines use (also failed 30 Nov). Check that `SEO_DATA_SECRET` in the routine's cloud environment matches the one in Vercel, or rotate both. Until then the weekly runs have no data and the 14 Dec CTR re-check can't happen.
2. **Fix off-site NAP on directories.** Search results show wrong or old details for the clinic (an address "244 Greenway Drive", "26 Minjungbal Drive", mixed phone numbers). Open the MapQuest and Fresha listings, plus any others, and correct to: Banora Chiropractic, 2/44 Greenway Drive, Tweed Heads South NSW 2486, (07) 5599 2322.
3. **Decide on the protected homepage title** (70 characters, cut off in results). It's held back for measurement but there's no data to measure with. Either fix item 1 first, or approve a shorter title.
4. **Keep asking patients for Google reviews.** The clinic has 75; Nurture Chiropractic shows 600+. A review request in the post-visit message is the cheapest local-ranking lever. Don't quote reviews on the site (AHPRA).
5. *(Optional)* AHPRA registration numbers on team pages (skipped 16 Nov; stays your call).

## Medium (routine can do)

6. **Speed up the sciatica blog post on mobile.** LCP 3.6 s against 1.4–1.5 s elsewhere. Likely an oversized image. This post gets most of the site's clicks.
7. **Trim 3 unprotected long titles by 1–2 characters:** `/services/paediatric-chiropractic/` (62), the cervicogenic headache post (62), the hip pain post (61).

## Low (backlog)

8. Adjust the 2 team-page descriptions (162, 164) down, and lift the 12 under 150 characters, starting with `/conditions/jaw-pain-tmj/` (134).
9. Short intro paragraphs on `/services/` and `/areas/` (and `/contact/` if wanted).
10. HSTS `includeSubDomains` and a Content-Security-Policy (touches `vercel.json`, flag first).

## To measure next time

- Search Console: 28 and 90-day clicks, CTR and position, especially for the 16 Nov retitled pages and the 16 suburb pages ("chiropractor <suburb>").
- Real-user Core Web Vitals (CrUX) for the sciatica post after any fix.
- Open the competitors' inner pages (services, suburbs) and Google rank for the four tracked searches.
