> A label printer maker implemented a 432 rule redirect plan. A QA pass checked 1,080 live URLs against the workbook and returned a short punch list.
>
> Source: https://gerriscorp.com/case-studies/redirect-qa/ · Updated 2026-12-09 · By Chris Abraham, Gerris Corp

# Label printer manufacturer: a redirect plan checked rule by rule after implementation

A B2B manufacturer of industrial color label printers rebuilt its redirect layer from a workbook delivered on August 1, 2026: 432 redirect rules and rulings on 728 former-404 URLs. After the developer implemented the plan, a post-implementation QA pass checked 1,080 live URLs against it on November 7, 2026. Most of the plan was in place exactly as written. The rest came back as a five-item punch list, each item named rule by rule.

## The standard

The workbook carried its own test: every redirect should be one hop, return a 301, land on a page that returns 200, and preserve the visitor's intent. The QA pass scored the live site against that standard and nothing else. Rows that asked for a decision rather than a fixed end state were recorded, not scored.

## What checked out
- **264 of 338 checkable redirect rules** behaved live exactly as the workbook specified.
- **All 33 external-destination rules** were correct, and 70 of 78 duplicate eliminations were clean.
- **381 spam and technical 404 rows** were exactly as prescribed: the junk URLs return 404, and none of them had been redirected anywhere.

## The punch list
- **14 rules still sent visitors to a placeholder URL** that itself returns 404, including product and case-study pages.
- **28 rules redirected correctly onto pages that return 404.** The rule was right and the destination page was missing, including the manufacturer's flagship product page, which is where its predecessor model's redirect now delivers traffic.
- **32 rules landed on a live page different from the planned target**, in nearly every case a page renamed during implementation.
- **None of the 19 planned chain collapses was collapsed.** Sixteen still reach the correct final page by the old two-to-three-hop route.
- **Visitor-page treatments from the 404 plan were largely open:** 12 of 196 main-host visitor pages had received the prescribed treatment, and 19 of 22 legitimate documents were still gone.

## What was delivered

The full QA report went to the client on November 8, 2026: a 66-page PDF, a Word version, and the rule-by-rule results spreadsheet, with a step-by-step playbook for each remaining job. The QA pass itself was billed at $0, under a promise made when the workbook was delivered. The verdict in the report was plain: the foundation is sound, the bulk of the plan verifies live, and what remains is finite and mechanical.

## Suggested next

Where to go from here: [WordPress media site: a consent banner hiding every article](https://gerriscorp.com/case-studies/consent-blocking/) covers the neighboring ground.

Written by [Chris Abraham](https://gerriscorp.com/about/), founder of Gerris Corp in Arlington, Virginia, from his own client engagements, with every technical claim checked against the documentation listed. Websites since 1994, digital marketing since 2002. [Editorial standards](https://gerriscorp.com/standards/) · [Upwork profile](https://www.upwork.com/freelancers/chrisjabraham)

Updated December 9, 2026
