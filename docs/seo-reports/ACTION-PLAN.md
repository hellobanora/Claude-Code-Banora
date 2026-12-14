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
   - Why: Google shows 82 at 4.9 (Search Console `reviewStats`, 14 Dec; 77 on 30 Nov, 75 on 24 Nov). The homepage badge file `reviews.ts` still says 75 (owned by the other routine). Last known nearest competitor: 101 (19 Oct). No incentives, no on-site quotes (AHPRA).

4. **Head-term ranking keeps sliding: "chiropractor tweed heads" averages position 40.6 (429 impressions, 3 clicks; 34.0 on 30 Nov, 21.7 on 24 Nov), "chiropractor banora point" 25.5 (was 13.8), "chiropractor near me" 20.9 (was 15.1), "chiropractor kingscliff" 31.0 (was 25.5)** · High · ~1 hr · since 2026-11-24 · Who: Claude Code next run on/after 2027-01-11 (service-page links added 14 Dec; wait 4 weeks)
   - Why: the 14 Nov–11 Dec window sits wholly after the 16 Nov retitling, so this is a clean read of a three-window decline (correlation only; Google updates and December seasonality not ruled out). Homepage is the ranking page for all three head terms (query-page position ~25) and its title is protected, so James should decide whether to unprotect it. Next step after 11 Jan 2027: re-measure; if still falling, add a short local section/FAQ to /areas/tweed-heads-south/ and review the protected homepage/areas titles with James.

5. **Kids searches: "chiropractic care for kids" (pos 15.4, 86 impressions) and the kids blog post (345 impressions, pos 19.8) get 0 clicks** · Medium · ~30 min · since 2026-11-24 · Who: Claude Code next run
   - Why: ranks near page two; add a hedged, AHPRA-safe FAQ and links between the kids post and /services/paediatric-chiropractic/ (service page at pos 45.8). The pregnancy half was done 14 Dec (see Done); watch "chiropractic care during pregnancy" (pos 10.1, 130 impressions, 0 clicks) next run.

6. **Sciatica post search CTR: 315 clicks on 29,790 impressions (1.1%), position 8.2** · Medium · ~30 min · since 2026-11-24 · Who: Claude Code next run
   - Why: by far the biggest traffic page, but 1.1% CTR. Now 246 clicks on 24,347 impressions (1.0%), position 8.2 (14 Nov–11 Dec). The internal-link half is done (see Done); the title/meta half is now eligible (last edited 16 Nov) and is the top Claude Code candidate next run; the title is not on the protected list.

7. **Re-test Kingscliff (pos 17.3), Murwillumbah (pos 28.8) and Coolangatta (7.3) suburb pages** · Medium · ~30 min · since 2026-11-24 · Who: Claude Code next run
   - Why: suburb pages rewritten 16 Nov, now 4 weeks old. 14 Nov–11 Dec: Kingscliff page 31.2 (200 imp, 1 click), Murwillumbah 31.9 (281 imp, 0 clicks), Coolangatta 12.6 (127 imp). Banora Point area page 21.4 (248 imp), Tweed Heads South 13.8 (573 imp, 1 click).

8. **Homepage CTR is 3.1% at page position 32.3 (94 clicks, 2,999 impressions)** · Low · needs James · since 2026-11-30 · Who: James (homepage title is protected)
   - Why: the homepage carries every head term; position slid from 23.9 (30 Nov) to 32.3. Only a decision on the protected title can change this; see item 4.

9. **Homepage review badge is stale: `reviews.ts` says 75, Google shows 82 at 4.9** · Low · ~2 min · since 2026-12-14 · Who: the other weekly routine (it owns `reviews.ts`)
   - Why: weekly routine updates this from `reviewStats`; flag only if still 75 after its next run.

10. **Approve the security-header change** · Low · see `docs/seo-agent/TODO.md` · Who: James (tracked by the other routine).

## Done

- [x] **Link service pages to /areas/tweed-heads-south/ (head-term internal links)** · 2026-12-14 · `src/data/services.ts`: added a "nearby areas" block to chiropractic-adjustments, posture-correction and pregnancy-chiropractic. Before: none of these linked to the Tweed Heads South, Banora Point or Terranora area pages. After: each has a short paragraph with the clinic address and three descriptive links. Build and sitemap check passed (66 URLs); site check: no blocking problems.
- [x] **Add "Can I go to a chiropractor while pregnant?" FAQ to the pregnancy service page** · 2026-12-14 · `src/data/services.ts`. Before: 5 FAQs. After: 6, hedged, with "Results vary between individuals" and a midwife/GP referral line (the page's FAQPage JSON-LD picks it up). Targets the many "can you go to a chiropractor while pregnant" queries at positions 6-10. Build passed.
- [x] **Link the pregnancy blog post to the service page and booking, and soften the safety claim** · 2026-12-14 · `src/data/blog.ts` (that post only; title and meta untouched). Before: "Yes — chiropractic care is widely considered safe" and no link to /services/pregnancy-chiropractic/ or /book/. After: "Every pregnancy is different, but many women find gentle chiropractic care a reasonable option... check with your midwife or doctor", plus links to the service page and /book/. Build passed.

- [x] **Apple Maps place card** · 2026-11-24, by hand (not this routine) · Hours corrected (Mon/Tue/Thu 8:30-6 with no lunch break, Fri 12-2, Sat 8-11:30), About text, "Schedule" button to /book/, logo, cover photo and 5 clinic photos added (Apple review up to 5 business days). Duplicate unclaimed listing reported from the Maps app.
- [x] **Google Business Profile** · 2026-11-24, by hand · Description rewritten (AHPRA-safe; Palm Beach line removed), 5 services added (Chiropractic adjustments, Sports, Pregnancy, Paediatric, Posture correction), "Appointment not required" set. "Pain control clinic" category kept by choice; two older photo graphics with flagged claims kept by choice.
- 2026-11-30 run: nothing implemented. Every Open item that Claude Code can do is blocked by the 4-week rule (pages edited 16 Nov) or is a protected page; no item was marked done.

- [x] **Send sciatica-post readers to local pages** · 2026-11-24, by hand (not this routine) · `banora-website/src/data/blog.ts`, body only: early link to /conditions/sciatica/ in the intro; closing CTA changed from /about/ to /book/ plus phone. Title and meta untouched. Logged in `docs/seo-agent/CHANGELOG.md`.
- [x] **Point the llms.txt "Book online" link at the site's /book/ page** · 2026-11-24 · `banora-website/src/pages/llms.txt.ts`: "Book online" changed from the raw IconPractice URL (`clinic.bookingUrl`) to `https://banorachiropractic.com.au/book/`. `npm run build` and sitemap check passed (66 URLs); built llms.txt line verified. (`/book/` still opens the unchanged IconPractice flow.)
