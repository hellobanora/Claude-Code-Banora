# Action plan: 2 January 2027 audit

Ordered by likely impact. Every patient-facing change goes through the AHPRA and brand checks in CLAUDE.md before it ships.

## Since the 16 November 2026 plan

- Done and confirmed live: suburb page rewrites (1), shorter titles (2) and descriptions (3), "May Help" blog title (5), blog author schema (6), "THS" spelled out (8), empty-alt logos resolved (7).
- Skipped by choice: AHPRA registration numbers (4).
- Still open: hub page intros (9), HSTS and CSP (10).

## High

1. **Fix the SEO data secret.** The endpoint `banorachiropractic.com.au/api/seo-data/` returned 401 for `SEO_DATA_SECRET` on 30 Nov and again on 2 Jan. Without it, the weekly routine makes no data-backed changes, can't check the Google review count, and the after-14-Dec CTR re-check of the retitled pages can't happen. **Needs James** (about 10 minutes: compare the value in Vercel with the routine's cloud environment).
2. **Re-check click-through on pages retitled on 16 Nov** (sciatica post, the 12 suburb pages, services, tweed-heads-south) as soon as data is back. Decide then about the three protected titles (homepage 66 characters, `/areas/tweed-heads/` 64, forward-head-posture post 72).

## Medium

3. **Lengthen the 13 descriptions under 150 characters** to 150–160 (list in the report). Jaw pain (134) and knee pain (144) first. The weekly routine can do these in batches of three.
4. **Add short intros to the hub pages** `/areas/` (235 words), `/services/` (258), `/conditions/` (454) and `/patient-resources/` (466), and add detail to `/contact/` (280).
5. **Improve the Coolangatta opportunity.** The suburb page has 844 words but isn't on page one for "chiropractor coolangatta". Confirm Coolangatta is in the Google Business Profile service area and keep the review routine going. Needs James.
6. **Confirm the Healthdirect listing is live and matches** "Banora Chiropractic · 2/44 Greenway Drive, Tweed Heads South NSW 2486 · (07) 5599 2322". It didn't appear in a search for "chiropractor tweed heads south". Needs James.

## Low

7. Look at the new sleep-position post's mobile LCP (2.6 s, just over the 2.5 s line) and the homepage accessibility score (92).
8. Extend Terranora, Casuarina and Murwillumbah to about 800 words.
9. HSTS `includeSubDomains` and a Content-Security-Policy (touches tracking, booking and the chatbot, so James approves first).
10. Optional: AHPRA registration numbers on the team pages (a trust signal; competitors don't show them).

## To measure next time

- Search Console 28- and 90-day queries, impressions, CTR and position (needs the secret fixed).
- Core Web Vitals again, with real-user data if Google has any by then.
- Competitor rankings for the four tracked queries, ideally from a rank tracker rather than one-off searches.
