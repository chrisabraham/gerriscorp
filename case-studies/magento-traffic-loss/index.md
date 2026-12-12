> A Magento 2 store lost 44 percent of its clicks. A crawl of 12,263 URLs showed it was not broken but diluted, with thousands of clone and orphan pages.
>
> Source: https://gerriscorp.com/case-studies/magento-traffic-loss/ · Updated 2026-12-09 · By Chris Abraham, Gerris Corp

# Magento store: a traffic loss diagnosed as dilution, not damage

A family-run Magento 2 store selling technical hardware components had lost ground for months: clicks down 44% from the July 2025 peak, impressions down 64%, organic sessions down 38%. The Stage 1 diagnosis, delivered as a written report on October 30, 2026, found a store that was not broken. It was diluted: thousands of clone and orphan URLs were spending the crawl and index attention the product pages needed.

## The engagement

A fixed-scope Stage 1 diagnosis at an hourly rate with a firm cap: written findings, a prioritized action list, and a findings call. Implementation was a separate decision, and the client kept it in-house.

## What the crawl showed
- **12,263 URLs crawled.** The sitemap carried about 6,110 URLs, and 6,153 of them were orphans, present in the sitemap with no internal links pointing at them.
- **6,036 email-a-friend URLs.** The store's send-to-a-friend feature generated a clone URL for much of the catalog. Those URLs were kept out of the index only by canonical tags, the weakest of the available controls. The fix is at the source: turn the feature off.
- **1,284 pages sat in "Discovered, currently not indexed."** Google knew the pages existed and was rationing its attention, which fits the dilution pattern: category pages, the healthiest group on the site, were down 49% with no defect of their own.
- **Guides fell hardest.** Organic sessions to the store's technical guides dropped 66%, against 10% for product pages.
- **The money data was blind.** Analytics recorded thousands of purchase transactions at $0 revenue, and 5,370 products showed no views, add-to-carts, or purchases at all. The real sales ledger lived only in Magento's order data, so no traffic decision could be checked against revenue until that gap was named.
- **The spam suspicion did not hold.** Manual Actions and Security in Search Console were clean, and 1,096 external links from 115 sites were mostly enthusiast and community links. The recommendation was no disavow. The decline was internal.

## What was delivered
- The full written diagnosis, delivered October 30, 2026, with the findings call the same day.
- A closing summary memo and an instructional guide for doing the content work in-house, both delivered November 12, 2026.
- A prioritized fix order: disable the email-a-friend feature at the source, repair the sitemap and orphan structure, add the missing Article and breadcrumb structured data to guides and categories, and fix the single Core Web Vitals failure (layout shift, 0.11 against a 0.1 threshold).

## Status

Stage 1 closed on November 28, 2026, at the client's word, with implementation in the client's hands. This study claims the diagnosis and its evidence. Any recovery belongs to the implementation that followed, which was the client's own work.

## Suggested next

Where to go from here: [Magento store: product content Googlebot never saw](https://gerriscorp.com/case-studies/ecommerce-rendering/) covers the neighboring ground.

Written by [Chris Abraham](https://gerriscorp.com/about/), founder of Gerris Corp in Arlington, Virginia, from his own client engagements, with every technical claim checked against the documentation listed. Websites since 1994, digital marketing since 2002. [Editorial standards](https://gerriscorp.com/standards/) · [Upwork profile](https://www.upwork.com/freelancers/chrisjabraham)

Updated December 9, 2026
