> llms.txt is a plain text file that states what a business is for the machines that read it. What it does, what Google says it does not do, and who reads it.
>
> Source: https://gerriscorp.com/guides/llms-txt/ · Updated 2026-11-29 · By Chris Abraham, Gerris Corp

# What is llms.txt, and does Google use it?

By [Chris Abraham](https://gerriscorp.com/about/) · Published November 29, 2026

llms.txt is a plain text file at the root of a website that states, in full sentences, what the business is and where its most useful pages live. It was proposed in 2024 and spread fast, because it is cheap to make and easy to explain. In November 2026, Google stated in writing that Google Search does not use it. Both halves of that sentence matter. The file has real readers, and the largest search engine is not one of them, and an honest account of the file has to hold both.

## What goes in the file

The proposal defines a simple structure. An H1 with the name of the business, the only required element. A short summary in a blockquote. Optional paragraphs with the key details: who the business serves, where, and how to reach it. Then sections of links, each with a short description, pointing at the pages that matter. A companion file, llms-full.txt, carries the full text of those pages in the same plain form. The whole thing is Markdown, readable by a person and trivially readable by a machine, which is the point: no navigation, no scripts, no styling between the reader and the record.

## Who actually reads it

Server logs settle this part. [AI crawlers](https://gerris.ai/guides/which-ai-crawlers-should-you-allow/) and agents fetch llms.txt, on my sites and on client sites, and they fetch it early in a visit, before the deep pages. Coding assistants and research tools look for it by name. The summary of your business gets written whether you take part or not, assembled from whatever the engines find: your pages, your listings, your reviews, your competitors' comparisons. llms.txt is the one place where that summary is stated by you, in your own words, in a form built for the reader who will repeat it. A business that declines to state its own record is leaving the stating to everyone else.

## What Google says, in writing

Google's documentation, updated November 24, 2026, is direct: "You don't need to create new machine readable files, AI text files, markup, or Markdown to appear in Google Search (including its generative AI capabilities), as Google Search itself doesn't use them." Read that at full strength. An llms.txt file earns nothing in Google [AI Overviews](https://christopherabraham.com/guides/missing-from-ai-overviews/) and nothing in AI Mode. It is not read for rankings, not read for citations, not read at all by the system most vendors imply when they sell it. Any proposal that prices llms.txt as a Google citation asset is selling folklore, and since November 2026 the folklore has a dated refutation in the engine's own documentation. I keep the file on every site I run, and I no longer let a client believe it does work it does not do. Both of those are the same policy: state the record plainly, and say plainly what each part of it earns.

## What it is worth doing anyway

Three things, all modest and all real. It states your facts once, in one place, in sentences, which makes it the cheapest consistency check a business owns: if the file disagrees with the website, one of them is wrong, and finding that out is worth the afternoon the file takes. It serves the assistants and agents that do read it, a set that grows every quarter and includes the tools your own customers are starting to send to your site in their place. And it disciplines the rest of the record. Writing the summary forces the questions the AI answers will ask anyway: what is this business, whom does it serve, where, at what prices, proven by what. A business that cannot write those sentences has a problem no file can fix, and the file is how it finds out.

## The mistakes I see

Stale facts lead the list: a file written once, at launch, still stating last year's prices and a retired service line, now being read early in every agent visit precisely because the format invites early reading. Marketing claims in place of facts come next: adjectives where the reader needed the service area and the phone number. Third, the file treated as a substitute for pages. The answers are built from your pages, your profile, and your listings; a summary that points at thin pages summarizes thinness. Fourth, the file bought as a standalone deliverable with a citation promise attached. It is one element of a claim layer, alongside the entity schema, the canonical page that states what the business is, and the FAQ content, and in my [AI visibility work](https://gerriscorp.com/services/ai-visibility/) it is priced as part of that layer, never as a product by itself.

## Questions I get asked about llms.txt

### Does llms.txt improve my Google rankings?

No. Google states that Google Search does not use the file, and no major search engine has promised a ranking effect for it. Its readers are AI crawlers, assistants, and agents. Expect from it exactly what those readers can give: an accurate summary of your business, stated by you, available early in their visits.

### I already have one. Should I remove it?

No. Keep it, and keep it accurate. When a price, a service, or an address changes, the file changes in the same pass as the website and the listings. A current llms.txt costs almost nothing to maintain. A stale one is a wrong statement of record being handed to the readers most likely to repeat it.

### Does llms.txt replace schema markup?

No. They do different jobs. Schema states your facts as labeled data on the pages themselves, keeps the entity record consistent, and earns rich result eligibility in ordinary Search. llms.txt states the same record as prose in one file, for the readers that look for it. A complete claim layer carries both, each described as what it is.

### What should an llms.txt file cost?

On its own, very little: it is a short file, written once and maintained in minutes. If a proposal prices it as a major deliverable, or attaches a citation or ranking promise to it, the proposal is the problem. In my practice it ships inside the Claim Sprint as one element of the claim layer, and its job is described to the client in the same plain terms as this guide.

## Want me to handle this for you?

This guide shows you how to do it yourself. If you'd rather hand it to someone who does this work for clients, I'm glad to help: tell me what's happening and I'll tell you where I'd start.

[Book a 30 minute call](https://calendly.com/chrisabraham/30) [Call +1 202-352-5051](tel:+12023525051) [Email chris@gerriscorp.com](mailto:chris@gerriscorp.com)

If your company hires through Upwork, you'll find me [there as well](https://www.upwork.com/freelancers/chrisjabraham).

## Suggested next

Where to go from here: [ADA website compliance for businesses: lower risk, better SEO](https://gerriscorp.com/guides/ada-website-compliance/) covers the neighboring ground.

## References
- [The llms.txt proposal](https://llmstxt.org/)
- [Google Search Central: Control how your content is used for generative AI at Google](https://developers.google.com/search/docs/fundamentals/gen-ai-controls)
- [Google Search Central: AI features and your website](https://developers.google.com/search/docs/appearance/ai-features)

Written by [Chris Abraham](https://gerriscorp.com/about/), founder of Gerris Corp in Arlington, Virginia, from his own client engagements, with every technical claim checked against the documentation listed. Websites since 1994, digital marketing since 2002. [Editorial standards](https://gerriscorp.com/standards/) · [Upwork profile](https://www.upwork.com/freelancers/chrisjabraham)
