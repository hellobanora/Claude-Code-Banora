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
   - Why: Google shows 82 at 4.9 (Search Console `reviewStats`, 7 Dec; 77 on 30 Nov, 75 on 24 Nov). The homepage badge file still says 75; the other routine's Tuesday run should update it. Last known nearest competitor: 101 (19 Oct). No incentives, no on-site quotes (AHPRA).

4. **Improve head-term ranking: "chiropractor tweed heads" averages position 37.6 (387 impressions, 3 clicks; 34.0 on 30 Nov, 21.7 on 24 Nov), /areas/tweed-heads-south/ page-level 12.8 with 0 clicks (521 impressions)** · High · ~1 hr · since 2026-11-24 · Who: Claude Code next run on/after 2026-12-14 (homepage title is protected; areas page edited 16 Nov)
   - Why: 7 Dec data shows the head term still slipping (three windows in a row). 30 Nov data showed it slipping after the 16 Nov retitling (could be noise or the retitle; correlation only). The areas page sits just off page one. Re-measure after the 16 Nov retitling settles, then add a short local section/FAQ and internal links to /areas/tweed-heads-south/ from service pages.

5. **Pregnancy and kids searches: ~85 impressions each for "chiropractic care during pregnancy" (pos 9.7) and "chiropractic care for kids" (pos 14.6), 0 clicks** · Medium · ~45 min · since 2026-11-24 · Who: Claude Code next run on/after 2026-12-14 (service/blog pages changed 16 Nov)
   - Why: queries already rank near page one; sharper hedged, AHPRA-safe FAQ answers on the pregnancy and paediatric pages may lift CTR. Competitors Nurture and Tweed Coast Chiropractic own the local versions.

6. **Sciatica post search CTR: 315 clicks on 29,790 impressions (1.1%), position 8.2** · Medium · ~30 min · since 2026-11-24 · Who: Claude Code next run on/after 2026-12-14 (title/meta edited 10 and 16 Nov)
   - Why: by far the biggest traffic page, but 1.1% CTR. The internal-link half of this item is done (see Done); the title/meta half waits for the 14 Dec re-check.

7. **Re-test Kingscliff (pos 17.3), Murwillumbah (pos 28.8) and Coolangatta (7.3) suburb pages** · Medium · ~30 min · since 2026-11-24 · Who: Claude Code next run on/after 2026-12-14
   - Why: suburb pages were rewritten 16 Nov; wait ~4 weeks before changing again.

8. **Add the missing Search Console follow-up: homepage CTR is 3.1% at page position 23.9 (79 clicks, 2,538 impressions) and /services/pregnancy-chiropractic/ is at position 40.1 while the pregnancy blog post gets 849 impressions at 14.7 with 0 clicks** · Medium · ~30 min · since 2026-11-30 · Who: Claude Code next run on/after 2026-12-14
   - Why: the blog post outranks the service page for pregnancy queries; link the post to the service page and book page and tighten its FAQ. Waits for the 14 Dec window (both edited 16 Nov).

9. **Cervicogenic headache and conditions pages sit at positions 40+: /blog/cervicogenic-headache-causes-and-treatment/ 617 impressions at 42.3 and ~340 impressions across "cervicogenic headache" queries (pos 27-76), 0 clicks; /conditions/neck-pain/ 248 impressions at 40.0; /conditions/back-pain/ 251 at 30.9** · Medium · ~45 min · since 2026-12-07 · Who: Claude Code next run on/after 2026-12-14 (all edited 16 Nov)
   - Why: impressions without clicks; add hedged FAQ/internal links from the blog post to /conditions/headaches-migraines/ and the neck-pain page once the 4-week window ends.

10. **Approve the security-header change** · Low · see `docs/seo-agent/TODO.md` · Who: James (tracked by the other routine).

## Done

- 2026-12-07 run: nothing implemented. The only page outside the 4-week window (the surfing post, 3 Nov) already links to the sports service and condition pages and has no evidenced gap; all else was edited 16 Nov or is protected. No item marked done.

- [x] **Apple Maps place card** · 2026-11-24, by hand (not this routine) · Hours corrected (Mon/Tue/Thu 8:30-6 with no lunch break, Fri 12-2, Sat 8-11:30), About text, "Schedule" button to /book/, logo, cover photo and 5 clinic photos added (Apple review up to 5 business days). Duplicate unclaimed listing reported from the Maps app.
- [x] **Google Business Profile** · 2026-11-24, by hand · Description rewritten (AHPRA-safe; Palm Beach line removed), 5 services added (Chiropractic adjustments, Sports, Pregnancy, Paediatric, Posture correction), "Appointment not required" set. "Pain control clinic" category kept by choice; two older photo graphics with flagged claims kept by choice.
- 2026-11-30 run: nothing implemented. Every Open item that Claude Code can do is blocked by the 4-week rule (pages edited 16 Nov) or is a protected page; no item was marked done.

- [x] **Send sciatica-post readers to local pages** · 2026-11-24, by hand (not this routine) · `banora-website/src/data/blog.ts`, body only: early link to /conditions/sciatica/ in the intro; closing CTA changed from /about/ to /book/ plus phone. Title and meta untouched. Logged in `docs/seo-agent/CHANGELOG.md`.
- [x] **Point the llms.txt "Book online" link at the site's /book/ page** · 2026-11-24 · `banora-website/src/pages/llms.txt.ts`: "Book online" changed from the raw IconPractice URL (`clinic.bookingUrl`) to `https://banorachiropractic.com.au/book/`. `npm run build` and sitemap check passed (66 URLs); built llms.txt line verified. (`/book/` still opens the unchanged IconPractice flow.)
