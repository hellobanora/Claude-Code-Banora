# SEO audit: banorachiropractic.com.au

**Date:** 1 December 2026 · **Tool:** Claude SEO skill pack v2.6.2 (free tier), crawl script plus manual checks · **Pages crawled:** 66 of 66 in the sitemap, 0 errors

## Summary

**SEO health score: 88 / 100** (up from 82 on 16 Nov). Performance is now measured, so it counts at its full 10% weight. On the old basis (performance left out) the score is about 87.

The 16 Nov fixes worked. The suburb pages are no longer thin, titles and descriptions are almost all within length, and no technical issue was found. What's left is small. The one real gap is data: **Search Console returned 401 Unauthorized again**, so this audit has no click, impression or ranking numbers, and the weekly routine hasn't had any since 23 Nov.

| Category | Weight | Score |
|---|---|---|
| Technical SEO | 22% | 90 |
| Content quality | 23% | 80 |
| On-page SEO | 20% | 90 |
| Schema / structured data | 10% | 88 |
| Performance (Core Web Vitals) | 10% | 97 |
| AI search readiness | 10% | 85 |
| Images | 5% | 95 |

**Business type:** local service, single brick-and-mortar location (health practice).

**Not covered:** Search Console data (401, see below), real-user Core Web Vitals (CrUX), the Google Business Profile itself, backlinks (no paid tools).

## Since last audit (16 Nov)

| 16 Nov finding | Status now |
|---|---|
| 12 thin, near-identical suburb pages (335–405 words) | **Fixed.** All 16 suburb pages are now 870–1,138 words (Elanora 870 lowest, Tweed Heads 1,138 highest). Closeness of wording between pages was not re-measured. |
| 36 titles over 60 characters | **Mostly fixed.** 6 remain (see On-page). |
| 29 descriptions over 160 characters | **Fixed down to 2** (team pages, 162 and 164). 12 are now under 150. |
| Blog title "Helps Back Pain" | Fixed per the action plan. |
| Blog author schema not linked | Fixed per the action plan. |
| Hub pages short (`/services/` 252, `/areas/` 235, `/conditions/` 440 words) | **Improved:** `/services/` 476, `/areas/` 455, `/contact/` 498 are now the only pages under 500 words. |
| No CSP, no `includeSubDomains` on HSTS | Unchanged (both flagged as needing care; touch `vercel.json`). |
| Page speed, competitors, Search Console not measured | Page speed and competitors now covered. Search Console still missing. |

Unchanged and good: 66 URLs (none added or removed), all return 200, one H1 and one self-referencing canonical per page, no `noindex`, no invalid JSON-LD, no images missing alt text, phone number present on every page.

## Search Console data: not available

`GET /api/seo-data/` returned **401 Unauthorized** with the configured `SEO_DATA_SECRET` (64 characters long), and also 401 with no header, so the endpoint is up but rejects the secret. The 30 Nov weekly run hit the same error. Most likely the value in the cloud environment no longer matches the one in Vercel. The secret was not printed or stored. Until this is fixed there's no way to see whether the 16 Nov retitling changed click-through, and the Google review badge (75 reviews, 4.9) can't be checked.

## Technical SEO: 90

What works:
- `robots.txt` allows everything except `/thank-you`, `/drafts`, `/api/`, `/forms/`, and declares the sitemap.
- `sitemap.xml` lists 66 URLs, all 200. HTTPS enforced. Static HTML, no rendering gap.
- `llms.txt` is live with NAP and AHPRA wording.

| Severity | Finding | Fix |
|---|---|---|
| Low | No Content-Security-Policy header | Needs care (GTM, IconPractice, chatbot). `vercel.json` is protected, so James to decide. |
| Low | HSTS `max-age=63072000` has no `includeSubDomains` | Same file, same caution. |
| Info | No Permissions-Policy header | Optional. |

## Performance: 97 (measured with PageSpeed Insights, Lighthouse 13.6)

| Page | Mobile | Desktop | Mobile LCP |
|---|---|---|---|
| Homepage | 100 | 100 | 1.5 s |
| `/conditions/sciatica/` | 100 | 100 | 1.4 s |
| `/areas/banora-point/` | 100 | 100 | 1.5 s |
| `/blog/sciatica-exercises-and-stretches/` | **90** | 100 | **3.6 s** |

CLS and total blocking time are effectively zero everywhere. Accessibility scores 92–96 and SEO 100 on all four pages.

| Severity | Finding | Fix |
|---|---|---|
| Medium | The sciatica blog post is the site's biggest traffic page (about 315 of 434 monthly clicks as of 24 Nov), and its mobile LCP of 3.6 s is over Google's 2.5 s "good" line. | Find the LCP element (probably a large hero or in-body image) and size, compress or preload it. Other pages are at 1.4–1.5 s with the same template, so it's likely content-specific. |

Lab data only; real-user (CrUX) data was not collected.

## Content quality: 80

What works:
- Suburb pages now carry real local content (870–1,138 words each), matching the larger pages.
- Average page is about 1,130 words. Condition and service pages have FAQs, related links and hedged wording.

| Severity | Finding | Fix |
|---|---|---|
| Medium | No AHPRA registration numbers on team pages (skipped by James on 16 Nov) | Still the strongest trust signal available for a health site. Kept as an open decision, no action unless James changes his mind. |
| Low | `/services/` (476), `/areas/` (455) and `/contact/` (498) are the thinnest pages | A short intro paragraph on each. `/contact/` is probably fine as a form page. |

## On-page SEO: 90

What works:
- One H1 and a unique title and description on every page. Titles and descriptions are within range on most pages.

| Severity | Finding | Fix |
|---|---|---|
| Low | 6 titles over 60: homepage (70), `/areas/tweed-heads/` (64), `/blog/forward-head-posture-causes-and-exercises/` (76), `/services/paediatric-chiropractic/` (62), `/blog/cervicogenic-headache-causes-and-treatment/` (62), `/blog/hip-pain-causes-and-when-to-see-a-chiropractor/` (61) | The first three are protected experiments. Trim the other three by 1–2 characters in a weekly run. |
| Low | 12 descriptions under 150, 2 over 160 (team pages, 162 and 164) | Adjust in weekly runs, 134–149 characters is a minor miss. Lowest: `/conditions/jaw-pain-tmj/` (134). |

The homepage title is 70 characters and will be cut off in results. It's protected "while click data is measured", but without Search Console access that measurement can't happen. See decisions in the action plan.

## Schema: 88

- Every page carries a full `MedicalClinic` block (NAP, hours, geo, `areaServed`, practitioners). Condition pages add `MedicalWebPage` + `FAQPage`; inner pages add `BreadcrumbList`. No invalid JSON-LD on any of the 66 pages.
- Google no longer shows FAQ rich results for clinics. Keep the markup for AI answer engines.

## AI search readiness: 85

`llms.txt` live, no AI crawlers blocked, question-style headings on condition pages. The suburb-page gap from last month is closed, so the earlier Medium finding is resolved.

## Local SEO

- On-site NAP is consistent across all 66 pages.
- **Off-site NAP is inconsistent.** Directory results for the clinic show a wrong address ("244 Greenway Drive" on a search snippet), "26 Minjungbal Drive" (which is Advanced Health and Chiropractic's address, a neighbouring competitor), and several different phone numbers (MapQuest and Fresha were among the listings seen). This was seen only through search-result snippets and directory pages, and I did not open each listing, so please verify. Inconsistent citations can hurt local pack ranking.
- Google Business Profile not audited (no access).

## Competitors (public pages only)

Clinics that showed up for the tracked searches. Rankings were not measured (no rank tool in the free tier), so this is who appears, not who outranks us.

| Clinic | Homepage words | Schema | Internal suburb pages | Notes |
|---|---|---|---|---|
| **Banora Chiropractic (us)** | 1,237 | `MedicalClinic` with `areaServed`, `Person`, `FAQPage`, breadcrumbs | 16 suburb pages, 870–1,138 words | Best structured data in the set. 4.9 stars on Google (75 reviews per last check). |
| Advanced Health & Chiropractic (tweedchiropractor.com.au) | 1,395 | `Organization`, `WebSite`, breadcrumbs. No clinic or local type. | None found on the homepage | Targets "Tweed Heads Chiropractic Clinic" in the title. |
| Tweed Coast Chiropractic (Chinderah) | 1,462 | `Organization`, `WebSite`, breadcrumbs. No H1 on the homepage. | None found | Title is "Local Chiropractor Tweed Heads". |
| Nurture Chiropractic (Tweed Heads South) | 1,480 | `LocalBusiness`, `Organization` | None found | 4.9 stars with 600+ reviews according to a directory listing. Five H1s on the homepage. Positions itself on family, pregnancy and infant care. |
| Origin Chiropractic | 1,064 | `LocalBusiness`, `PostalAddress` | None found | Weak title ("Home"). Directories give conflicting addresses (Tweed Heads and Coolangatta). |

Where we're ahead: structured data depth, suburb coverage, page speed and a clean heading structure. None of the four has dedicated suburb pages from what's visible on their homepages.

Where they're ahead: **review volume**. Nurture shows 600+ Google reviews against our 75, and that is likely the biggest local-pack gap. We could not open their sites' inner pages in this run, so content depth beyond the homepage was not compared. Nurture's family and pregnancy positioning is something to be aware of: our paediatric page and the pregnancy post are the matching content. Coolangatta clinics (Kirra Chiropractic, Lifeforce) were seen only in directories, and their sites didn't load here.

## Limitations of this run

- Search Console unavailable (401), so no queries, CTR or position data.
- The `seo-audit` skill's specialist subagents were not spawned; the crawl, PageSpeed, header, schema and competitor checks were run directly. Setup of the skill runtime succeeded.
- Competitor rankings and backlinks not measured (paid tools out of scope).
