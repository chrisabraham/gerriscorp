> Plain definitions of technical SEO, AI search, site speed, and email terms: AEO, GEO, canonical tags, Core Web Vitals, DMARC, IndexNow, llms.txt, and many more.
>
> Source: https://gerriscorp.com/guides/glossary/ · Updated 2026-12-29 · By Chris Abraham, Gerris

# Glossary of SEO, AI search, and technical website terms

By [Chris Abraham](https://gerriscorp.com/about/) · Published October 5, 2026 · Updated December 29, 2026

Plain definitions of the terms that come up in my work, written so each one makes sense on its own. The [index](https://gerriscorp.com/site-index/) lists every page where a term comes up.

**301 redirect**
A permanent redirect from one URL to another. Search engines transfer the old URL's ranking signals to the new one. The 308 status code is also permanent; 302 and 307 are temporary.

**Acceptance criteria**
The plain statements a finished change has to satisfy before anyone calls it done, written before the work starts. They turn a request into something a developer can build and a reviewer can check.

**AEO ([answer engine optimization](https://gerris.ai/guides/what-is-answer-engine-optimization/))**
Shaping content so it directly answers the questions people ask, in a form that search features and AI assistants can quote.

**AGENTS.md**
A Markdown file at the root of a repository holding the build steps, checks, and house rules that AI coding agents read before they work. Codex, Cursor, Gemini CLI, and many other agents look for it. See [Several AI agents, one repository](https://gerriscorp.com/guides/ai-agents-one-repository/).

**AI citation**
When an AI answer names its source with a link, the linked page holds a citation. Citation counts are reported per prompt set, because one answer proves nothing about the next.

**AI Mode**
Google Search's conversational, AI-generated search experience, which answers questions with a written response and links, built on Google's search index.

**AI Overviews**
The AI-generated summaries that appear at the top of many Google search results, with links to the pages they draw on.

**AI washing**
Claiming artificial intelligence a product doesn't really use, or overstating what its AI does. The SEC brought its first AI washing cases in March 2024; see [how to vet an AI vendor's pitch](https://gerriscorp.com/guides/ai-vendor-pitch/).

**Alt text**
A text description of an image in the HTML alt attribute, read aloud by screen readers and used by search engines to understand the image.

**Amara's law**
Roy Amara's observation that people overestimate a technology's effect in the short run and underestimate it in the long run. It's the first test in [hype or real shift](https://gerriscorp.com/guides/hype-or-shift/).

**Answer engine**
Any system that answers a question directly instead of returning documents to read: AI Overviews, Perplexity, ChatGPT search, and their peers. The unit of success is being quoted inside the answer.

**Backlink**
A link on someone else's website that points to a page on yours. Links are one of the signals search engines use to judge which pages deserve to rank, so a migration or redesign has to carry them to the new addresses.

**BIMI**
Brand Indicators for Message Identification: a DNS record that lets supporting inboxes show a brand's logo beside authenticated email. It requires DMARC enforcement.

**Bing Webmaster Tools**
Microsoft's free service for monitoring a site in Bing, whose index also feeds Microsoft Copilot and other AI assistants.

**Blogger outreach**
Personal contact with independent publishers, historically bloggers, to earn coverage of a product or finding. It predates the term digital PR and still describes the same emails, sent one publisher at a time.

**Brand mention**
Any reference to a brand in text another system can read, linked or unlinked. Models learn which companies belong to a market largely from mentions, which is why uncited mentions still move AI answers.

**Brand SERP**
What a search for the company's own name returns: website, social profiles, review platforms, press, and the knowledge panel. Prospects read it as a reference check, so it is maintained like one.

**Canonical tag**
A link element that tells search engines which URL is the preferred version of a page when several URLs show the same or similar content. Google treats it as a strong hint.

**CDN (content delivery network)**
A network of servers around the world that stores copies of a site's files close to visitors, making pages faster and absorbing traffic spikes and attacks. Cloudflare is the best-known example.

**Citation gap**
A page AI assistants cite when answering your buyers' questions that names your competitors and leaves you out. Finding them is the job of a [citation gap analysis](https://gerriscorp.com/guides/citation-gap-analysis/).

**Cloudflare**
A network that sits in front of many websites, providing DNS, caching, a content delivery network, and protection from attacks. Its settings can help or hurt search and AI crawlers; see [Cloudflare settings that help or hurt SEO and AI crawlers](https://gerriscorp.com/guides/cloudflare-seo/).

**CLS (Cumulative Layout Shift)**
A Core Web Vital measuring how much visible content moves unexpectedly while a page loads. Good is 0.1 or less.

**Confabulation**
NIST's term for a generative AI system stating false information with confidence. The reason AI-assisted work needs a human check. See [AI use policy](https://gerriscorp.com/guides/ai-use-policy/).

**Consent Mode**
Google's system for adjusting what GA4 and Google's other tags may store and measure, based on the consent each visitor gave. See [Google Consent Mode v2 for GA4](https://gerriscorp.com/guides/ga4-consent-mode/).

**Content brief**
A one-page instruction that settles a page's question, answer, evidence, and limits before anyone writes. See [writing a content brief](https://gerriscorp.com/guides/content-briefs/).

**Content-Signal**
A preference a site declares in robots.txt for how crawlers may use its content, stated as values such as search=yes, ai-input=yes, and ai-train=no. It expresses the site's terms in machine-readable form; which crawlers honor it is their decision.

**Core update**
A broad recalibration of Google's ranking systems, announced a few times a year and logged on the Search Status Dashboard. Losses after one reflect being outranked, and Google says recovery can take months.

**Core Web Vitals**
Google's three page experience metrics: Largest Contentful Paint, Interaction to Next Paint, and Cumulative Layout Shift, measured from real Chrome users.

**Corroboration**
The step in Google's AI pipeline where a candidate answer is checked against independent web results, data feeds, and the Knowledge Graph before it is shown. A claim several independent sources support carries more weight than the same claim repeated on one page.

**Crawl budget**
How many URLs a search engine is willing and able to crawl on a site in a given period. It matters mostly for large sites and sites with many low-value URLs.

**Crawled, currently not indexed**
A Google Search Console status meaning Google fetched a page and chose not to index it. See the [full guide](https://gerriscorp.com/guides/crawled-not-indexed/).

**Crawler Hints**
A free Cloudflare feature that watches content change as it passes through Cloudflare's cache and notifies IndexNow engines such as Bing. Google doesn't take part.

**Data broker**
A company that collects personal information from public records and other sources and sells it or publishes it in people-search listings. Getting a name out takes an opt-out at each broker; see [how to remove your personal information from data brokers and search](https://gerriscorp.com/guides/personal-information-removal/).

**Discovered, currently not indexed**
A Search Console status meaning Google knows a URL exists and hasn't crawled it yet, usually a sign of crawl priority problems.

**DKIM**
DomainKeys Identified Mail: a cryptographic signature on outgoing email, verified against a public key published in DNS.

**DMARC**
A DNS policy telling receiving mail servers what to do with mail that fails SPF and DKIM alignment, and where to send reports. Policies are none, quarantine, and reject.

**DNSSEC**
Signatures added to DNS records so resolvers can reject forged answers. Turn it off or move the keys before changing DNS hosts. See [domain security](https://gerriscorp.com/guides/domain-account-security/).

**E-E-A-T**
Experience, expertise, authoritativeness, and trustworthiness: the qualities Google's quality rater guidelines ask raters to assess, and a useful description of what makes content credible.

**Email blocklist**
A list of IP addresses and domains that spam filters consult to reject or junk mail, also called a DNSBL. Getting off one starts with fixing the cause; see [blocklist recovery](https://gerriscorp.com/guides/email-blocklist-recovery/).

**Endorsement Guides**
The FTC's guidance on testimonials and influencer posts, 16 CFR Part 255, last revised in 2023. They hold the advertiser answerable for what paid endorsers say. Covered in [the creator vetting guide](https://gerriscorp.com/guides/vet-an-influencer/).

**Entity**
A distinct thing that search engines and AI systems keep as its own record: a person, a business, a place, or a product, with facts and profiles attached to it. Facts that agree across a site, its listings, and its profiles are how machines stay sure which entity a page describes.

**[European Accessibility Act](https://gerriscorp.com/guides/european-accessibility-act/)**
EU Directive 2019/882, applied since June 28, 2025, requiring accessible e-commerce, banking, e-books, and other consumer services, including from sellers outside the EU. See [the EAA guide](https://gerriscorp.com/guides/european-accessibility-act/).

**[Faceted navigation](https://gerriscorp.com/guides/faceted-navigation/)**
The filter links on a catalog or listing site that combine choices such as size, color, and price into new URLs. Every combination can become a page, so the crawl needs rules; see [faceted navigation SEO](https://gerriscorp.com/guides/faceted-navigation/).

**Featured snippet**
The extracted passage Google lifts from a page and displays above the ordinary results for a question. The passage is chosen from pages that already rank, and its wording often reappears inside AI answers.

**Force push**
A Git push that overwrites the shared branch even when it holds commits the pusher never saw, which deletes other people's work. `--force-with-lease` refuses if the branch moved. See [Several AI agents, one repository](https://gerriscorp.com/guides/ai-agents-one-repository/).

**GA4 (Google Analytics 4)**
Google's current analytics system, which records visits, searches, and conversions as events. It replaced Universal Analytics, and most measurement questions on a business site now start with its reports.

**GEO ([generative engine optimization](https://gerris.ai/guides/what-is-generative-engine-optimization/))**
Making a business and its content easy for AI systems to find, understand, and cite in generated answers.

**Git**
The version control system almost every software team uses. It records each change to a set of files, who made it, and why, so any version can be restored.

**GitHub Pages**
GitHub's hosting for static websites, which serves a site straight from a repository at no charge. This site runs on it; see [a real business website for the price of a domain name](https://gerriscorp.com/guides/github-pages-website/).

**[Google Business Profile](https://gerris.ai/guides/google-business-profile-ai-answers/)**
The free Google listing that controls how a business appears in local search results and on Google Maps: address, hours, photos, reviews, and services. See [Google Business Profile hard cases](https://gerriscorp.com/services/google-business-profile/).

**Google-Extended**
A robots.txt policy token with no crawler of its own. Disallowing it limits training and grounding in Gemini Apps and Vertex AI. It has no effect on Google Search inclusion or on AI Overviews in either direction, and confusing it with the Search Console Search generative AI setting is a common audit finding.

**Google Search Console**
Google's free service for monitoring how a site appears in Google Search: indexing, queries, clicks, Core Web Vitals, and errors.

**Grounding**
The step in an AI search pipeline where the model's answer is tied to retrieved sources: web results, data feeds, and the Knowledge Graph. Grounding is what makes a citation possible; a page the system never retrieved cannot be cited.

**hreflang**
An annotation that tells search engines which language or regional version of a page to show to which users.

**HSTS (HTTP Strict Transport Security)**
A response header that commits browsers to HTTPS for a site for a chosen length of time. Add preload only once every subdomain serves HTTPS, because preload is slow to reverse.

**Hype cycle**
Gartner's curve for a new technology's reputation: a trigger, a peak of inflated expectations, a trough of disillusionment, a slope of enlightenment, and a plateau of productivity.

**Indexing**
The step where a search engine stores a crawled page in its index, the database its answers are drawn from. A page can be crawled and still left out, and a page outside the index cannot appear in results.

**IndexNow**
An open protocol that lets a site notify Bing, Yandex, and other participating search engines immediately when pages are added, changed, or removed.

**INP (Interaction to Next Paint)**
A Core Web Vital measuring how quickly a page responds to taps, clicks, and key presses. Good is 200 milliseconds or less. It replaced First Input Delay in March 2024.

**Internal linking**
Links between pages of the same website. They carry readers to the next useful page and show crawlers which pages matter and how the topics connect. See [internal linking strategy and implementation](https://gerriscorp.com/services/internal-linking/).

**JSON-LD**
A format for adding structured data to a page in a script block, recommended by Google for schema.org markup.

**Knowledge graph**
A search engine's structured store of entities and the facts and relationships between them. Google's graph draws on sources including Wikipedia, Wikidata, and licensed data, and it supplies the knowledge panel.

**Knowledge panel**
The summary box shown for an entity search, carrying name, description, address, and identifiers drawn from the knowledge graph. A claimed panel accepts suggested edits from the entity's verified representative.

**LCP (Largest Contentful Paint)**
A Core Web Vital measuring how long the largest visible element, usually a hero image or headline, takes to appear. Good is 2.5 seconds or less.

**Link earning**
Acquiring backlinks because the target page is the best source for a claim, rather than by payment, exchange, or placement networks. Earned links are slower to win and harder for a spam update to discount.

**llms.txt**
A proposed convention, introduced in 2024, for a plain Markdown file at a site's root that summarizes the site and links to its key pages for language models. Adoption by AI companies is still emerging. This site publishes [one](https://gerriscorp.com/llms.txt).

**Manual action**
A human-applied penalty recorded in Search Console under Security and Manual actions. Each one names the violation and the page scope, and lifting it requires fixing the pages and filing for reconsideration.

**Material connection**
Any tie between an endorser and a brand that the audience wouldn't expect, such as payment, free product, family, or employment. The FTC expects it disclosed in each post. See [vetting a creator before a sponsorship](https://gerriscorp.com/guides/vet-an-influencer/).

**Meta description**
A short summary of a page in its HTML head, often shown under the title in search results. Usually 140 to 160 characters.

**Migration**
Moving a website to a new domain, platform, or structure. The search work is the inventory of old URLs, the redirect map, and the checks in the weeks after launch; see [the website migration SEO checklist](https://gerriscorp.com/guides/migration-checklist/).

**NAP consistency**
Name, address, and phone number stated identically across a business's website, profiles, and directory listings. Disagreements between listings read to engines as different businesses or as unreliable data about one.

**noindex**
A meta robots instruction, or an X-Robots-Tag response header, telling search engines to keep a page out of the index. The page can still be crawled, and the links on it can still be followed.

**OAI-SearchBot**
OpenAI's crawler for ChatGPT search. It's controlled separately from GPTBot, the training crawler, so a site can appear in ChatGPT answers while declining to be used for training.

**Online reputation management (ORM)**
Planned work on the public record of a person or company: listings, reviews, coverage, and search results. Durable ORM changes the underlying record; cosmetic ORM only rearranges the first page for a while.

**Orange cloud (proxied)**
A Cloudflare DNS record whose traffic runs through Cloudflare's network, gaining caching, compression, and attack protection. Gray means Cloudflare answers DNS and steps aside.

**Programmatic SEO**
Building many pages from one template and a data set, such as a page for every location or product. The pages earn their place when each one answers its own query in full; see [programmatic SEO, where it works and why Google ignores it](https://gerriscorp.com/guides/programmatic-seo/).

**Pull request**
A proposed set of changes to a repository, presented for review and comment before it's merged. Requiring one for every change gives an owner a complete history; see [hiring developers](https://gerriscorp.com/guides/hiring-developers/).

**Query fan-out**
What an AI search system does with one question: it runs several related searches of its own, then grounds its answer in the combined results. A page can be cited for a question nobody typed, because the system's own follow-up search found it.

**README**
The introductory file at the top of a code repository. On a public GitHub repository it's a public page that AI assistants with web search read, so it should describe the live site; see [your README is a source AI reads](https://gerriscorp.com/guides/readme-ai-source/).

**Registrar lock**
Status codes such as clientTransferProhibited that tell the registry to refuse transfers, deletions, or updates until the account holder lifts them. Registry Lock is the stricter, registry-level version.

**Repository**
The folder of code and content Git tracks, along with its full history. Owning the repository, in an account the business controls, is owning the website.

**Restore drill**
Rebuilding a website from its backup on a separate server, timed and written down, to prove the backup is complete before an emergency. See [restore drills](https://gerriscorp.com/guides/restore-drills/).

**Review management**
The operating routine for customer reviews: request, monitor, respond, and route complaints to whoever can fix them. Selective solicitation of satisfied customers is gating and breaches both platform policy and the FTC review rule.

**robots.txt**
A file at a site's root that tells crawlers which paths they may fetch. It controls crawling, not indexing; a blocked page can still appear in results if other sites link to it.

**sameAs**
In schema markup, the property that ties an entity to its authoritative profiles elsewhere, from a LinkedIn page to a Wikidata item. It closes the loop between a website's claims about itself and the records engines already hold.

**Scaled content abuse**
The spam policy covering mass-produced pages made mainly to rank, by any method, human or machine. Google's 2026 spam updates focused on it.

**Schema.org**
The shared vocabulary search engines use for structured data, describing organizations, people, products, services, articles, events, and much more.

**Search Generative AI**
The Search Console property control for inclusion in Google's covered Search generative AI experiences. Exclusion changes eligibility for those experiences; it is not a way to hide reporting data and does not prevent ordinary Search results. It is separate from Google-Extended.

**AI feature impression share**
Google's five-band estimate of the percentage of generative AI answers in a qualifying query group that link to your property. Not the proportion of all Search impressions, and not a precise market share. See the [measurement guide](https://gerriscorp.com/guides/measure-ai-search/).

**Generative AI reporting scope**
The Search Analytics API option `scope=generativeAi`, available from December 2026 with historical data beginning May 18. This scope supports AI performance reporting but not query-level rows or average position.

**Search intent**
The job behind a query, classed as informational, navigational, commercial, or transactional. Ranking systems reward the page whose format matches the dominant intent, which is why a product page rarely wins a how-to query.

**Sentiment**
Measured tone toward a brand across reviews, press, forums, and generated answers. Sentiment is an input to reputation work, not a vanity score: the sources engines retrieve carry their tone into the answers built from them.

**SEO (search engine optimization)**
The work of making a website easy for search engines to crawl, understand, and rank for the questions buyers ask. It covers the technical health of the site, content that answers in full, and the links and listings that confirm the business behind it.

**SERP**
The results page itself, short for search engine results page. A modern SERP mixes organic links with maps, shopping, video, and AI-generated text, and each element competes for the same attention.

**Server-side rendering**
Generating a page's full HTML on the server before sending it, so browsers and crawlers receive the content without running JavaScript. Static generation does the same at build time.

**Site reputation abuse**
Hosting third-party pages on an established site so they ride its reputation in search. Google introduced the policy in 2024 and updated it in August 2026.

**Soft 404**
A page that tells visitors it doesn't exist or has nothing to show, while returning a 200 success status. Google treats it as an error.

**Spam update**
An upgrade to the systems that detect violations of Google's spam policies. Unlike a core update, it targets specific behavior, and the sites it catches tend to fall fast.

**Speculation rules**
A JSON block in a script tag that tells Chrome and Edge which links to prefetch or prerender before the reader clicks, so the next page opens at once. See [speculation rules](https://gerriscorp.com/guides/speculation-rules/).

**SPF**
Sender Policy Framework: a DNS record listing the servers allowed to send email for a domain. It allows at most ten DNS lookups.

**Static site**
A website served as finished HTML files, with no database or application building each page as it is requested. Static sites load fast, cost little to host, and leave little to break.

**Structured data**
Machine-readable information about a page, usually schema.org in JSON-LD, describing what the page is about and how it relates to people, organizations, and other pages.

**Title tag**
The HTML title of a page, shown in browser tabs and usually as the headline of a search result. Usually 50 to 60 characters.

**Topical authority**
Evidence, accumulated across a site, that it covers a subject thoroughly: depth on the central questions, coverage of the supporting ones, and internal links that show the structure. Engines reward it with rankings across the whole subject.

**TTFB (time to first byte)**
How long a browser waits for the first byte of a server's response. Slow TTFB delays everything else, and caching and CDNs reduce it.

**WCAG (Web Content Accessibility Guidelines)**
The W3C accessibility standard, now at version 2.2. Level AA is the benchmark US courts and EU standards most often point to. See [accessibility remediation](https://gerriscorp.com/services/accessibility/).

**Wikipedia**
The open encyclopedia edited under notability and conflict-of-interest rules. Its articles are primary inputs to knowledge graphs and model training, so their accuracy matters commercially, and subjects may request corrections through talk pages rather than editing directly.

**Worktree**
An extra working folder attached to the same Git repository, on its own branch, so two jobs can change files without touching each other's copy. See [Several AI agents, one repository](https://gerriscorp.com/guides/ai-agents-one-repository/).

**XML sitemap**
A file listing the URLs a site wants search engines to crawl, with optional last-modified dates.

Want these applied to your site? See [services](https://gerriscorp.com/services/).

## Want me to handle this for you?

This guide shows you how to do it yourself. If you'd rather hand it to someone who does this work for clients, I'm glad to help: tell me what's happening and I'll tell you where I'd start.

[Book a 30 minute call](https://calendly.com/chrisabraham/30) [Call +1 202-352-5051](tel:+12023525051) [Email chris@gerriscorp.com](mailto:chris@gerriscorp.com)

If your company hires through Upwork, you'll find me [there as well](https://www.upwork.com/freelancers/chrisjabraham).

Written by [Chris Abraham](https://gerriscorp.com/about/), founder of Gerris in South Arlington, Virginia, from his own client engagements, with every technical claim checked against the documentation listed. Websites since 1994, digital marketing since 2002. [Editorial standards](https://gerriscorp.com/standards/) · [Upwork profile](https://www.upwork.com/freelancers/chrisjabraham)
