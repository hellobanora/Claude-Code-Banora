# SEO audit: banorachiropractic.com.au

**Date:** 2 January 2027 · **Tool:** Claude SEO skill pack (runtime set up by `claude-seo setup`), run by the monthly routine · **Pages crawled:** 68 of 68 in the sitemap, 0 errors

## Summary

**SEO health score: 89 / 100** (up from 82). Performance is now measured, so it counts at its full 10% weight. On the same basis as the November audit (performance left out and the rest rescaled) the score is **87**, so the like-for-like gain is +5.

The November content problems are mostly fixed. The suburb pages are no longer thin and are no longer near-identical. The one big gap in this audit is **missing Search Console data**: the private endpoint rejected the routine's `SEO_DATA_SECRET` with **401 Unauthorized** again, so there are no impressions, clicks, CTR or position numbers in this report, and the changed pages can't be measured yet.

| Category | Weight | Nov 2026 | Jan 2027 |
|---|---|---|---|
| Technical SEO | 22% | 90 | 90 |
| Content quality | 23% | 72 | 82 |
| On-page SEO | 20% | 78 | 88 |
| Schema / structured data | 10% | 88 | 90 |
| Performance (Core Web Vitals) | 10% | not measured | 99 |
| AI search readiness | 10% | 85 | 87 |
| Images | 5% | 85 | 95 |

**Business type:** local service, single brick-and-mortar location (health practice).

**Not covered by this run:** Search Console data (401, see above), real-user Core Web Vitals (Google has no field data for the site, lab data only), and the Google Business Profile itself.

## Since last audit (16 Nov 2026)

**Fixed** (checked on the live site today):
- **Suburb pages:** the 12 pages now run 652–767 words (was 335–405). Wording overlap between them measured 37% on a 5-word-phrase basis (max 43% for any pair); November measured 68% by a different method, so treat the comparison as directional.
- **Titles:** 3 of 68 are over 60 characters (was 36 of 66). All three are the protected ones: the homepage (66), `/areas/tweed-heads/` (64) and the forward-head-posture post (72).
- **Descriptions:** none over 160 (was 29).
- **Blog title** now reads "How Chiropractic May Help Back Pain".
- **Blog author schema** is now linked to the practitioner's `@id` and `url`.
- **Images:** 0 images without an `alt` attribute across the crawl.
- Other Nov items (hub page intros for `/areas/`, `/services/`, `/conditions/`) are **not** done; see below.

**What moved:** nothing can be confirmed. Search Console is unavailable, so the CTR and position re-check planned for after 14 Dec (sciatica post, retitled pages, the 12 suburb pages) has not been possible.

**New since November:**
- Two new blog posts: `/blog/back-pain-long-drives-road-trip-tips/` and `/blog/sleep-position-and-back-pain/`. Both have a title, single H1, canonical and schema.
- 13 meta descriptions are now **under** 150 characters (range 134–149). The Nov shortening overshot on some pages, including the new sleep-position post (148).
- Still no Content-Security-Policy, and HSTS is still `max-age=63072000` without `includeSubDomains` (awaiting James's approval).
- AHPRA registration numbers: skipped by choice in November, still not shown.

## Technical SEO: 90

What works:
- `robots.txt` allows all crawlers, blocks only `/thank-you`, `/drafts`, `/api/` and `/forms/`, and declares the sitemap.
- `sitemap.xml` lists 68 URLs, all returning 200. Unknown URLs return a real 404.
- No `noindex` anywhere. Every canonical points to itself. No duplicate titles or descriptions. Exactly one H1 on every page.
- `llms.txt` returns 200.
- Headers: HSTS, `X-Content-Type-Options`, `X-Frame-Options: SAMEORIGIN` and a referrer policy are present.

| Severity | Finding | Fix |
|---|---|---|
| Low | No Content-Security-Policy header | Needs James's approval (touches GTM, IconPractice and the chatbot). Test on a preview deployment first. |
| Low | HSTS has no `includeSubDomains` | Same change as above. |
| Info | No Permissions-Policy header | Optional. |

## Performance: 99

Google PageSpeed Insights (Lighthouse 13.9), lab data:

| Page | Mobile perf | Mobile LCP | Desktop perf | Desktop LCP | CLS | TBT |
|---|---|---|---|---|---|---|
| Homepage | 100 | 1.2 s | 100 | 0.4 s | ≤0.01 | 0 ms |
| `/conditions/sciatica/` | 100 | 1.5 s | 100 | 0.3 s | ≤0.001 | 0 ms |
| `/areas/banora-point/` | 100 | 1.4 s | 100 | 0.3 s | ≤0.004 | 0 ms |
| `/blog/sleep-position-and-back-pain/` | 97 | 2.6 s | 100 | 0.5 s | ≤0.01 | 0 ms |

All are inside Google's "good" thresholds (LCP under 2.5 s is the line; the new blog post's mobile LCP of 2.6 s is marginally over). Accessibility scores 92–96 and SEO 100 on every page. Field (real-user) data is empty, which is normal for a low-traffic site.

| Severity | Finding | Fix |
|---|---|---|
| Low | Blog post mobile LCP 2.6 s (just over 2.5 s) | Check the size and loading of the post's hero image (preload or smaller file). |
| Low | Homepage accessibility 92 | Review the PageSpeed accessibility list for the homepage. |

## Content quality: 82

What works:
- Suburb pages now run 652–767 words (`tweed-heads`, `coolangatta`, `tweed-heads-south` and `kingscliff` are 770–919).
- Condition and service pages are long, with FAQs and related links.
- 23 blog posts, each with a named practitioner as author.

| Severity | Finding | Fix |
|---|---|---|
| Medium | Hub and utility pages are short: `/areas/` (235 words), `/services/` (258), `/contact/` (280), `/conditions/` (454), `/patient-resources/` (466), `/team/dr-paul-cater/` (488) | Add a short intro to each hub; add practitioner detail to the Dr Paul Cater page. |
| Medium | No AHPRA registration number on the team pages | Skipped by James in November. Competitors don't show it either, so this is an optional trust signal. |
| Low | Suburb pages are still 650–770 words, below the 775–920 of the main four | Optional: extend Terranora, Casuarina and Murwillumbah first. |

## On-page SEO: 88

| Severity | Finding | Fix |
|---|---|---|
| Low | 3 titles over 60 characters (homepage 66, `/areas/tweed-heads/` 64, forward-head-posture post 72) | These are protected while click-through is measured. Re-check once Search Console data is back. |
| Low | 13 descriptions under 150 characters: `/`, `/contact/`, `/our-approach/`, `/services/posture-correction/`, `/services/paediatric-chiropractic/`, `/conditions/hip-pain/`, `/conditions/knee-pain/`, `/conditions/jaw-pain-tmj/`, `/conditions/mid-back-pain/`, `/blog/`, the home-office post, the lower-back-exercises post and the sleep-position post | Lengthen to 150–160. The weekly routine can take these. Jaw pain (134) and knee pain (144) are the shortest. |

## Schema / structured data: 90

- Every page has valid JSON-LD (`MedicalClinic` plus page types). 0 invalid blocks across 68 pages.
- Blog author schema is linked to the practitioners' `@id`.
- FAQ rich results no longer show for clinics in Google. Keep the markup for AI answer engines.

## AI search readiness: 87

- `llms.txt` is live and no AI crawler is blocked.
- Suburb pages now have enough body copy to quote for "chiropractor near [suburb]".
- Competitor pages are mostly thin on structured data (see below), so clear question-and-answer content is an advantage.

## Images: 95

0 images without an `alt` attribute in the 68-page crawl. Empty-alt decorative images are intentional.

## Local SEO

- NAP is consistent in the pages checked (name, address 2/44 Greenway Drive, phone (07) 5599 2322).
- In a search for "chiropractor tweed heads south", Banora appears four times in the top 10 (the suburb page, homepage, about page and Dr Paul Cater's page), alongside a Healthdirect page for a competitor and Nurture and Advanced Health. Banora's own Healthdirect listing did **not** show in those results, so the Healthdirect listing added in October isn't visibly ranking yet.
- For "chiropractor coolangatta", Banora does not appear on the first page. Results are Healthdirect, Facebook, Coolangatta-based clinics and Nurture's `/chiropractor-coolangatta` page.
- For "chiropractor tweed heads", Banora's homepage is in the top 10 but below Yelp and several competitors' sites in that listing.
- Search rankings here come from a single web search, not a rank tracker. Treat positions as rough.
- The "Banora-Tweed Family Chiropractic Centre" confusion and the directory clean-up remain open on James's to-do list.

## Competitors (public pages only)

Clinics appearing for the tracked searches: Advanced Health & Chiropractic (tweedchiropractor.com.au), Tweed Heads Chiropractic Centre (tweedheadschiro.com.au), Bonezone (Terranora), Origin Chiropractic, Nurture Chiropractic, and for Coolangatta also Coolangatta Chiropractic, Kirra Chiropractic and Nature's Way. Raw crawl in `raw/competitors.json`.

| Clinic | Home page words | Schema found | Title / description | Local pages |
|---|---|---|---|---|
| **Banora (us)** | 1,017 | `MedicalClinic`, `WebPage`, breadcrumbs, FAQ, practitioners | 66-char title, 149-char description | 16 suburb pages, 650–920 words |
| Advanced Health (tweedchiropractor.com.au) | 1,193 | Organization, WebPage, Breadcrumb (no clinic/address type found) | 131-char title repeated twice, 136-char description | Not found in the pages checked |
| Tweed Heads Chiropractic Centre | 1,306 | MedicalOrganization, Place | Description is 242 chars and names a different "Bundall Chiropractic" clinic and Gold Coast; H1 reads "TWEED HEADS" | None seen |
| Bonezone (Terranora) | 1,249 | WebPage, Breadcrumb (no local type) | 57-char title with ✔ symbols, 141-char description | None seen |
| Origin Chiropractic | 1,004 | LocalBusiness | Title "Home \| originchiropractic", no description, no H1 | None seen |
| Nurture Chiropractic | 1,259 | LocalBusiness | 47-char titles, descriptions 127–157 | About 10 area pages in its sitemap; the Coolangatta page is 364 words |
| Coolangatta Chiropractic | 507 | LocalBusiness ×2 | Title is the business name only | None seen |

What this means:
- **Content depth and local pages:** our 16 suburb pages (650–920 words) are deeper than anything found on competitors' local pages (Nurture's Coolangatta page is 364 words, others have none).
- **Schema:** we have the most complete markup. Only Nurture, Origin and Coolangatta Chiropractic use a `LocalBusiness` type, and none of them include hours, practitioners or `areaServed`.
- **Weak metadata on competitors** (duplicated titles, missing descriptions, no H1) gives us room to win even without more content.
- **Coolangatta is the gap.** Our `/areas/coolangatta/` page has 844 words, but the page doesn't appear on page one for the query, while Coolangatta-based clinics and Healthdirect do. Google is likely favouring clinics physically in Coolangatta; a Healthdirect/Google Business Profile category and review push matters more than copy here.
- **Reviews:** Nurture and others lead on review volume per the Oct to-do (nearest competitor 101 to our 71, and 75 by 23 Nov).
- Page speed for competitors was not measured (the PageSpeed run was limited to our pages to stay within quota).
- No competitor wording was copied.

## Data gaps to fix

1. `SEO_DATA_SECRET` returns 401 at `/api/seo-data/`. This has now blocked Search Console data on 30 Nov and 2 Jan. The review-badge check (last recorded 75 reviews, 4.9) could not be done either.
