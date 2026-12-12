> Practical answers about working with Chris Abraham at Gerris Corp: how projects start, timelines, payment, access, platforms, and confidentiality.
>
> Source: https://gerriscorp.com/faq/ · Updated 2026-12-08 · By Chris Abraham, Gerris Corp

# Frequently asked questions

Practical answers about process, timing, payment, and how I work.

## Starting out

### How does a project start?

With an email or a short call about your site and the problem. If I'm the right person, I send a written scope for a paid diagnostic: the questions, the deliverable, the access needed, the timeline, and the price.

### Do you offer a free audit?

The first conversation is free and short, enough to tell whether I can help and where I'd start. The diagnosis itself is paid work, because that's where the real value is.

### Who does the work?

I do, personally, on every engagement. Gerris Corp is my consultancy.

### What kinds of clients do you work with?

Funded companies, established businesses, agencies that need a specialist, and individuals whose public record matters, in any industry and any country.

## Timing

### How long does a diagnostic take?

Usually one to three weeks, depending on the size of the site and the number of separate problems. The timeline is agreed in writing before work starts.

### How soon can you start?

Usually within one to two weeks of a signed scope and payment. Urgent problems, such as a sudden traffic collapse or a failed launch, get priority when I have capacity.

### How long until results show in Google?

Fixes take effect as Google recrawls the affected pages: days for important pages, weeks or months for large sites. I track the change in Search Console and report it.

## Payment

### How do you charge?

New engagements are quoted as a flat fee, settled in conversation once I understand the problem and written into the scope.

### Can I hire you through Upwork?

Yes. Many clients hire me through Upwork, which handles contracts and payment.

## Working together

### What access do you need?

Usually Search Console, analytics, and read access to the CMS or repository. DNS and CDN access when the work involves them. I document every account I use.

### Which platforms do you work on?

WordPress, Umbraco, Wix, Squarespace, Shopify, Magento, Netlify, GitHub Pages, static sites, and JavaScript frameworks such as Next.js, React, Vue, and Alpine.js, with Cloudflare in front of many of them.

### Do you recommend Cloudflare?

For nearly every site, yes: DNS and caching through Cloudflare, configured so search engines and AI crawlers get in. The free plan does a lot, and when a site runs through Cloudflare and benefits from the paid features, I suggest budgeting about $50 a month. Hosted builders such as Shopify, Squarespace, and Wix are the exception. Details are in [my Cloudflare guide](https://gerriscorp.com/guides/cloudflare-seo/).

### How do you communicate during a project?

In writing, in Basecamp or by email, so every decision and status update is on the record. Calls are scheduled when they're useful.

### Do you work with in-house developers?

Yes, and it's one of the things I do best. I write precise tickets with acceptance criteria and check the result once it ships.

### Is the work confidential?

Yes. I name clients only with their permission, and I'm happy to sign a nondisclosure agreement.

## AI search

### Can a page rank in Google and still never appear in AI Overviews?

Yes. Ranking and appearing inside an AI answer are separate events. Google builds the answer from ranked results first, then runs related searches of its own, then grounds the answer against web results, data feeds, and the Knowledge Graph. A page can support that process and still never be shown as a link. The Presscart citation benchmark of November 2026, covering 136 public websites, found that the median site was cited in AI Overviews for only 9.5% to 12.8% of the keywords it already ranked for. Ranking is the entry ticket. It is not the citation.

### What are the three Google AI controls, and which one actually governs AI Overviews?

Google documents three controls in its page on controlling how content is used for generative AI. The Search Console setting for Search generative AI features, set to Include or Exclude, governs grounding and display in Search's own AI features, AI Overviews included; it is not a ranking signal, and changes apply within a few days. Google-Extended is a robots.txt token with no crawler of its own: it limits training and grounding in Gemini Apps and Vertex AI, and it has no effect on Search in either direction. Snippet controls, the robots meta tag, data-nosnippet, and max-snippet, govern what may be quoted, and a stray nosnippet can quietly disqualify a page from AI Overviews and AI Mode. The Search Console setting is the one that governs AI Overviews. My [AI visibility audit](https://gerriscorp.com/services/ai-visibility/) reads all three before it reads anything else, and the [glossary](https://gerriscorp.com/guides/glossary/#google-extended) defines each term.

### Does an llms.txt file help a site in Google's AI answers?

No. Google's own documentation says Google Search does not use llms.txt files. I publish one on this site because other agents and readers use it, and it costs nothing. Anyone selling an llms.txt file as a Google citation asset is selling something Google has already answered in writing. My [llms.txt guide](https://gerriscorp.com/guides/llms-txt/) covers what the file is actually for.

### How do you measure AI visibility without a single-prompt dashboard?

I use a fixed panel: the same set of real buyer questions, run the same way, repeated over weeks, with every citation recorded. The Presscart benchmark found that repeated panels of AI assistants, run on the same day, disagreed with themselves on 19% to 30% of brand mentions, so one prompt run once is noise dressed as a metric. A fixed panel over weeks separates a trend from that noise. My [guide to measuring AI search](https://gerriscorp.com/guides/measure-ai-search/) sets out the method in full.

### Do AI crawlers read JavaScript-rendered content?

Most do not. The fetchers sent by OpenAI, Anthropic, Meta, ByteDance, and Perplexity read the HTML as the server sends it and do not run JavaScript, according to a December 2024 study by Vercel and MERJ. Content that appears only after scripts run is invisible to them even when Google renders the same page without trouble. My [JavaScript SEO guide](https://gerriscorp.com/guides/javascript-seo/) shows the tests I run to find out what a fetcher actually received.

Something else? [Ask me directly](https://gerriscorp.com/contact/).

## Suggested next

Where to go from here: [Services](https://gerriscorp.com/services/) covers the neighboring ground.

Updated December 8, 2026
