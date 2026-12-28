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
   - Why: no ThreeBestRated page for Tweed Heads found. Banora is already on Localsearch's "best chiropractors in Tweed Heads South" page (checked 1 Dec). A Healthdirect profile for Banora Chiropractic (Unit 2, 44 Greenway Drive) now appears in search results (28 Dec); James to confirm hours and phone on it match CLAUDE.md. Localsearch still shows Banora with only 2 reviews on its Tweed Heads South page.

3. **Keep asking every patient for a Google review** · High · ~5 min/day · since 2026-11-24 · Who: Sarah
   - Why: Google shows 86 at 4.9 (Search Console `reviewStats`, 28 Dec; 77 on 30 Nov, 75 on 24 Nov). Last known nearest competitor: 101 (19 Oct). No incentives, no on-site quotes (AHPRA).

4. **Improve head-term ranking: "chiropractor tweed heads" averages position 32.3 (213 impressions, 3 clicks; was 34.0 on 30 Nov), "chiropractor banora point" 29.0 (90 imp; was 13.8); /areas/tweed-heads-south/ page-level 12.6 (443 imp, 2 clicks)** · High · ~1 hr · since 2026-11-24 · Who: Claude Code next run, no earlier than 2027-01-25 (areas page edited 28 Dec; homepage title is protected)
   - Why: head terms are still off page one. 28 Dec run added a "Care for the whole family" section with 7 internal links to the areas page. Re-measure after ~4 weeks; next steps are a local FAQ and links from service pages to /areas/tweed-heads-south/. Overall 28-day impressions also fell 16% (holiday season is a likely factor; not confirmed).
5. **Pregnancy and kids searches: "chiropractic care during pregnancy" 76 imp (pos 10.1), "chiropractic care for kids" 105 imp (12.7), "chiropractic care for children" 91 imp (16.3), all 0 clicks; /services/pregnancy-chiropractic/ pos 35 and /services/paediatric-chiropractic/ pos 32.6** · Medium · ~45 min · since 2026-11-24 · Who: Claude Code next run (blog CTAs fixed 28 Dec; FAQ/answer work still open)
   - Why: queries rank near page one but get no clicks. Next: sharper hedged, AHPRA-safe answer blocks near the top of the two posts (both still say "Yes -- ... safe", which needs an AHPRA softening review) and FAQ additions on both service pages. Competitors Nurture and Tweed Coast own the local versions.

6. **Sciatica post search CTR: 205 clicks on 20,501 impressions (1.0%), position 7.6 (was 1.1% at 8.2)** · Medium · ~30 min · since 2026-11-24 · Who: Claude Code next run (title/meta last edited 16 Nov, now outside the 4-week window)
   - Why: still the biggest traffic page (60% of page-level clicks). Test a title/meta change, but note "sciatica stretches" at pos 5.8 gets only 1.9% CTR, so SERP features may cap gains.

7. **Re-test Kingscliff (page pos 26.5, 171 imp), Murwillumbah (24.7, 185 imp) and Coolangatta (17.4, 145 imp) suburb pages** · Medium · ~30 min · since 2026-11-24 · Who: Claude Code next run
   - Why: suburb pages were rewritten 16 Nov, now 6 weeks old and not yet on page one. Kingscliff slid from 17.3 to 26.5 since 24 Nov. Consider unique local detail and links from the matching service pages.

8. **Condition pages with high impressions and no clicks: /conditions/shoulder-pain/ (1,011 imp, pos 21.4), /conditions/jaw-pain-tmj/ (620 imp, 17.9, 1 click), /conditions/back-pain/ (403 imp, 29.5), /services/chiropractic-adjustments/ (366 imp, 51.7)** · Medium · ~1 hr · since 2026-12-28 · Who: Claude Code next run
   - Why: queries like "chiropractic for shoulder pain" (147 imp, pos 22.5) and "chiro shoulder pain" (144 imp, 25.5) show demand. Add hedged FAQ answers and internal links from related posts.

9. **Update `reviews.ts` from 75 to 86 reviews (4.9)** · Low · ~5 min · since 2026-12-28 · Who: the other routine's weekly run (file is owned by it; this routine only reads it)
   - Why: Search Console `reviewStats` shows 86 on 28 Dec; the homepage badge still shows 75 (last checked 23 Nov). The count rose 11 since 30 Nov; the other routine caps a single update at +20, so this should pass its check.

10. **Approve the security-header change** · Low · see `docs/seo-agent/TODO.md` · Who: James (tracked by the other routine).

## Done

- [x] **Link the pregnancy blog post to the pregnancy service page and /book/** · 2026-12-28 · `banora-website/src/data/blog.ts` (`chiropractic-care-during-pregnancy`), body only. Before: closing paragraph linked only to /areas/tweed-heads-south/. After: adds descriptive links to /services/pregnancy-chiropractic/ and /book/ plus the phone number. Build and sitemap check passed (67 URLs).
- [x] **Fix the kids blog post's closing CTA** · 2026-12-28 · `blog.ts` (`chiropractic-care-for-kids`), body only. Before: "book a consultation at Banora Chiropractic" linked to /about/. After: "book your child's appointment online" links to /book/ with the phone number. Build passed.
- [x] **Add a service and condition link section to /areas/tweed-heads-south/** · 2026-12-28 · `banora-website/src/data/areas.ts`. Before: one link pair (sciatica, back pain) in the body. After: new hedged "Care for the whole family, close to home" section linking 7 service and condition pages (adjustments, neck pain, headaches, sports, posture, pregnancy, paediatric). Build passed. Title/meta untouched.

- [x] **Apple Maps place card** · 2026-11-24, by hand (not this routine) · Hours corrected (Mon/Tue/Thu 8:30-6 with no lunch break, Fri 12-2, Sat 8-11:30), About text, "Schedule" button to /book/, logo, cover photo and 5 clinic photos added (Apple review up to 5 business days). Duplicate unclaimed listing reported from the Maps app.
- [x] **Google Business Profile** · 2026-11-24, by hand · Description rewritten (AHPRA-safe; Palm Beach line removed), 5 services added (Chiropractic adjustments, Sports, Pregnancy, Paediatric, Posture correction), "Appointment not required" set. "Pain control clinic" category kept by choice; two older photo graphics with flagged claims kept by choice.
- 2026-11-30 run: nothing implemented. Every Open item that Claude Code can do is blocked by the 4-week rule (pages edited 16 Nov) or is a protected page; no item was marked done.

- [x] **Send sciatica-post readers to local pages** · 2026-11-24, by hand (not this routine) · `banora-website/src/data/blog.ts`, body only: early link to /conditions/sciatica/ in the intro; closing CTA changed from /about/ to /book/ plus phone. Title and meta untouched. Logged in `docs/seo-agent/CHANGELOG.md`.
- [x] **Point the llms.txt "Book online" link at the site's /book/ page** · 2026-11-24 · `banora-website/src/pages/llms.txt.ts`: "Book online" changed from the raw IconPractice URL (`clinic.bookingUrl`) to `https://banorachiropractic.com.au/book/`. `npm run build` and sitemap check passed (66 URLs); built llms.txt line verified. (`/book/` still opens the unchanged IconPractice flow.)
