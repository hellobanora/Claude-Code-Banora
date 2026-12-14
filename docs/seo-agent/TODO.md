# SEO to-do list (for James)

Things that help rankings but need a person: listings on other sites, logins the routine doesn't have, and decisions only you can make. Ordered by impact, so the top item is the best use of your time.

**To tick something off:** change `- [ ]` to `- [x]` (edit this file on GitHub, or ask Claude). The weekly routine moves ticked items to "Done" and won't re-add them for 3 weeks, so listings have time to update. Unticked items carry over every week.

## Open

- [ ] **Fix the SEO data secret so the weekly routine can read Search Console** · High · ~10 min · since 30 Nov 2026
  - Why: on 30 Nov and again on 14 Dec the private endpoint (banorachiropractic.com.au/api/seo-data/) rejected the routine's `SEO_DATA_SECRET` with 401 Unauthorized. With no data, the weekly runs could make no SEO changes, could not check the Google review count, and the 4-week CTR check on the 16 Nov retitled pages is overdue.
  - Steps:
    1. In Vercel, open the banora-website project, then Settings, then Environment Variables, and note the value of `SEO_DATA_SECRET`.
    2. In the Claude Code cloud environment for the weekly routine, make sure `SEO_DATA_SECRET` holds exactly the same value (watch for stray spaces or an older value after a redeploy).
    3. If Vercel was changed recently, redeploy so the new value is live.

- [ ] **Clean up directory listings so every one says exactly "Banora Chiropractic"** · High · ~45 min · since 19 Oct 2026
  - Why: matching name, address and phone everywhere is a core local-ranking and AI-citation signal. A different business, "Banora-Tweed Family Chiropractic Centre", is still indexed, and AI tools can blend the two.
  - Steps:
    1. Check each of these for your own listing: Yelp, Localsearch, True Local, Healthshare, HealthEngine/Hotdoc, Word of Mouth, and the Chiropractic Australia / ACA "find a chiropractor" profile.
    2. Each should read exactly: Banora Chiropractic · 2/44 Greenway Drive, Tweed Heads South NSW 2486 · (07) 5599 2322 · banorachiropractic.com.au. Fix any that differ.
    3. Word of Mouth lists you under Banora Point: ask them to change the suburb to Tweed Heads South.
    4. On Yelp, leave the separate Banora-Tweed Family Chiropractic listing alone. Just make sure your own exists and is complete, so the two aren't merged.

- [ ] **Keep the Google review routine going (Sarah)** · Medium · ~5 min a day · since 19 Oct 2026
  - Why: reviews are a major map-pack factor. The nearest competitor had 101 to your 71 (19 Oct).
  - Steps:
    1. Send a same-day SMS to every patient, not only the happy ones, with the review link. Aim for about 10 new reviews a month.
    2. AHPRA: offer no incentive, and don't repost, quote or display reviews on the site, socials or ads.

- [ ] **Approve the security-header change (HSTS subdomains + Content-Security-Policy)** · Low · ~10 min · since 16 Nov 2026
  - Why: audit item 10. It touches tracking (GTM), booking (IconPractice) and the chatbot, so it needs your OK and a careful test.
  - Steps: reply "go ahead" to Claude and it will plan and test it on a preview deployment first.

## Done

(Ticked items move here with the date, newest first.)

- [x] **Move the Google sign-in for the SEO agent out of "Testing"** · done 20 Nov 2026: app published, new token in Vercel. To renew again: `bash banora-website/scripts/renew-google-login.sh <client JSON>`.
- [x] **Decide whether to keep the Google rating badge on the homepage** · done 20 Nov 2026: keep it. The weekly routine now updates the rating and count from Google.
- [x] **Get listed on Healthdirect (National Health Services Directory)** · done 20 Nov 2026 (added 19 Oct). Listings can take a few weeks to appear; the monthly audit should check that it ranks for "chiropractor tweed heads south".
