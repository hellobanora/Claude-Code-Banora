# SEO ranking-report action plan

Standing list kept by the weekly SEO ranking and AI-visibility report routine (separate from `docs/seo-agent/TODO.md`, which belongs to the other routine). Done items marked "by hand" were done outside this routine; all others were implemented and build-verified by this routine.

## Open

1. **Finish the directory clean-up: exact NAP "Banora Chiropractic · 2/44 Greenway Drive, Tweed Heads South NSW 2486 · (07) 5599 2322"** · High · ~20 min left · since 2026-11-24 · Who: James or Sarah
   - Checked on the live pages 24 Nov and 1 Dec (not search snippets). Remaining:
     - **Localsearch has two Banora listings**, both on (07) 5599 2322: `profile/banora-chiropractic/clz6b8djm003408mj6nbf5m1c` (managed, clean) and `profile/banora-chiropractic/cmqugw0b101fk02ju4vxog4f0` (1 review; About says "expert spinal care" and "relief from discomfort", AHPRA-sensitive). Ask Localsearch to merge them into one, keeping the review, and fix or drop that wording.
     - **MapQuest** `banora-chiropractic-795650026`: change requested 24 Nov. Shows "44 Greenway Dr" without the "2/" and Wednesday as "2 am - 6 pm". Re-check it has updated.
     - **Local Business Guide**: correction request prepared 24 Nov (move the listing from Banora Point to 2/44 Greenway Dr, Tweed Heads South; "over 30 years"; remove the old "Kenyon Graham J, (07) 5524 7400, 2/44 Greenway Dr" listing). James to confirm it was submitted. The 30 Nov "244 Greenway Drive" / (07) 5524 7400 snippet is that Kenyon listing plus the MapQuest address.
   - Not problems (verified on the live pages, so don't re-add them from snippets): the MapQuest "Grant Phillips" entry is a separate practitioner at 12-18 Greenway Dr; Local Business Guide's Banora listing has the correct phone, and the Advanced Health (26 Minjungbal Dr) and Kingscliff details on that page belong to neighbouring listings. Fresha and Word of Mouth are correct. ZoomInfo's company page is gone; the old Leisure Dr address on a personal profile was dropped on purpose.
   - Search snippets mix up neighbouring listings. Confirm any new directory problem on the live page before adding it here.

2. **Get onto ThreeBestRated and check the Healthdirect profile** · High · ~1 hr · since 2026-11-24 · Who: James
   - Why: no ThreeBestRated page for Tweed Heads found. Banora is already on Localsearch's "best chiropractors in Tweed Heads South" page (checked 1 Dec). Healthdirect listing was requested 19 Oct and marked done 20 Nov in `docs/seo-agent/TODO.md`; listings can take weeks to appear, so check it shows for "chiropractor tweed heads south".

3. **Keep asking every patient for a Google review** · High · ~5 min/day · since 2026-11-24 · Who: Sarah
   - Why: Google shows 86 at 4.9 (Search Console `reviewStats`, 21 Dec; 82 on 14 Dec, 77 on 30 Nov, 75 on 24 Nov). The homepage badge file `reviews.ts` still says 75 (owned by the other routine). Last known nearest competitor: 101 (19 Oct). No incentives, no on-site quotes (AHPRA).

4. **Head-term ranking is still sliding and brand is slipping: "chiropractor tweed heads" averages position 40.4 (377 impressions, 3 clicks; 40.6 on 14 Dec, 21.7 on 24 Nov), "chiropractor banora point" 30.3 (133 imp; was 25.5), "chiropractor near me" 21.9, brand "banora chiropractic" 4.2 (was 1.4)** · High · ~1 hr · since 2026-11-24 · Who: James (decision) then Claude Code on/after 2027-01-11
   - Why: four windows in a row of decline, now including the brand query (position 4.2 on 112 impressions, 33 clicks), which is new and worth a look in Search Console for a Google update or a competing listing. The homepage ranks for every head term and its title is protected, so James should decide whether to unprotect it. The service-page local links (PR #21, unmerged) need 4+ weeks to read once live.

5. **Watch kids and pregnancy queries after the edits** · Medium · ~15 min · since 2026-11-24 · Who: Claude Code on/after 2027-01-18
   - Why: "chiropractic care for kids" (pos 13.5, 97 imp), "chiropractic care for children" (16.1, 67 imp) and "chiropractic care during pregnancy" (10.0, 106 imp) all have 0 clicks. Kids FAQs and the kids post were edited 21 Dec; pregnancy edits are in PR #21. Re-measure CTR after 4 weeks.

6. **Sciatica post: re-measure CTR after the 21 Dec title/meta change** · Medium · ~15 min · since 2026-11-24 · Who: Claude Code on/after 2027-01-18
   - Why: 229 clicks on 22,934 impressions (1.0%), position 8.1 (21 Nov to 18 Dec); top queries "sciatica stretches" 6.5 (37 clicks of 2,187) and "sciatica exercises" 7.5. New title leads with "Sciatica Stretches". If CTR stays ~1% at position 6-8, the lever is the results page, not wording.

7. **Add a hedged local FAQ to the Kingscliff and Murwillumbah area pages** · Medium · ~30 min · since 2026-11-24 · Who: Claude Code next run
   - Why: suburb pages rewritten 16 Nov, now 5 weeks old. 21 Nov to 18 Dec: Kingscliff 29.4 (201 imp, 0 clicks), Murwillumbah 30.0 (263 imp, 0 clicks), Coolangatta 15.2 (135 imp, 1 click), Banora Point 22.1 (239 imp), Tweed Heads South 13.8 (547 imp, 2 clicks), Terranora 39.4 (41 imp).

8. **Homepage CTR is 3.1% at page position 32.3 (94 clicks, 2,999 impressions)** · Low · needs James · since 2026-11-30 · Who: James (homepage title is protected)
   - Why: the homepage carries every head term; position slid from 23.9 (30 Nov) to 32.3. Only a decision on the protected title can change this; see item 4.

9. **Homepage review badge is stale: `reviews.ts` says 75, Google shows 86 at 4.9** · Low · ~2 min · since 2026-12-14 · Who: the other weekly routine (it owns `reviews.ts`)
   - Why: weekly routine updates this from `reviewStats`; flag only if still 75 after its next run.

10. **Approve the security-header change** · Low · see `docs/seo-agent/TODO.md` · Who: James (tracked by the other routine).

## Done

- [x] **Kids post, paediatric FAQs, sciatica retitle** · 2026-12-21 · all in `banora-website/src/data/`.
  - `blog.ts` kids post body: "Yes — paediatric chiropractic care uses techniques..." became "All health care carries some risk, so it's a fair question... we only treat when we think it's appropriate"; closing link /about/ became /book/, plus a "results vary" line. Title and meta untouched.
  - `services.ts` paediatric page: 5 to 7 FAQs (sore back from sport or school bag, hedged; no referral needed, with address and phone). The FAQPage JSON-LD picks them up.
  - `blog.ts` sciatica post meta only: title "6 Sciatica Exercises & Stretches | Banora Chiropractic" became "Sciatica Stretches: 6 Exercises to Try | Banora Chiropractic" (60 chars); description now 157 chars, "may ease", adds "when to get assessed". Build and sitemap check passed (67 URLs).
- The three 14 Dec items below are in PR #21, unmerged as of 21 Dec, so they are not live on `main`.

- [x] **Link service pages to /areas/tweed-heads-south/ (head-term internal links)** · 2026-12-14 · `src/data/services.ts`: added a "nearby areas" block to chiropractic-adjustments, posture-correction and pregnancy-chiropractic. Before: none of these linked to the Tweed Heads South, Banora Point or Terranora area pages. After: each has a short paragraph with the clinic address and three descriptive links. Build and sitemap check passed (66 URLs); site check: no blocking problems.
- [x] **Add "Can I go to a chiropractor while pregnant?" FAQ to the pregnancy service page** · 2026-12-14 · `src/data/services.ts`. Before: 5 FAQs. After: 6, hedged, with "Results vary between individuals" and a midwife/GP referral line (the page's FAQPage JSON-LD picks it up). Targets the many "can you go to a chiropractor while pregnant" queries at positions 6-10. Build passed.
- [x] **Link the pregnancy blog post to the service page and booking, and soften the safety claim** · 2026-12-14 · `src/data/blog.ts` (that post only; title and meta untouched). Before: "Yes — chiropractic care is widely considered safe" and no link to /services/pregnancy-chiropractic/ or /book/. After: "Every pregnancy is different, but many women find gentle chiropractic care a reasonable option... check with your midwife or doctor", plus links to the service page and /book/. Build passed.

- [x] **Apple Maps place card** · 2026-11-24, by hand (not this routine) · Hours corrected (Mon/Tue/Thu 8:30-6 with no lunch break, Fri 12-2, Sat 8-11:30), About text, "Schedule" button to /book/, logo, cover photo and 5 clinic photos added (Apple review up to 5 business days). Duplicate unclaimed listing reported from the Maps app.
- [x] **Google Business Profile** · 2026-11-24, by hand · Description rewritten (AHPRA-safe; Palm Beach line removed), 5 services added (Chiropractic adjustments, Sports, Pregnancy, Paediatric, Posture correction), "Appointment not required" set. "Pain control clinic" category kept by choice; two older photo graphics with flagged claims kept by choice.
- 2026-11-30 run: nothing implemented. Every Open item that Claude Code can do is blocked by the 4-week rule (pages edited 16 Nov) or is a protected page; no item was marked done.

- [x] **Send sciatica-post readers to local pages** · 2026-11-24, by hand (not this routine) · `banora-website/src/data/blog.ts`, body only: early link to /conditions/sciatica/ in the intro; closing CTA changed from /about/ to /book/ plus phone. Title and meta untouched. Logged in `docs/seo-agent/CHANGELOG.md`.
- [x] **Point the llms.txt "Book online" link at the site's /book/ page** · 2026-11-24 · `banora-website/src/pages/llms.txt.ts`: "Book online" changed from the raw IconPractice URL (`clinic.bookingUrl`) to `https://banorachiropractic.com.au/book/`. `npm run build` and sitemap check passed (66 URLs); built llms.txt line verified. (`/book/` still opens the unchanged IconPractice flow.)
