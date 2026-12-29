> How I move a whole portfolio of company websites into Bing Webmaster Tools from Search Console, who should own the account, and how to keep it verified.
>
> Source: https://gerriscorp.com/guides/bing-webmaster-tools-portfolio/ · Updated 2026-12-29 · By Chris Abraham, Gerris Corp

# How to put every company website in Bing Webmaster Tools in one sitting

By [Chris Abraham](https://gerriscorp.com/about/) · Published December 29, 2026

Every company I work with has more websites than it remembers: the main domain, a product microsite, a campaign site from three years ago, a careers site, an events page on its own domain. Most of them are in Google Search Console. Almost none are in Bing Webmaster Tools. I fix that first, because Bing sits under answers that customers now read before they ever reach a search results page, and Bing will take the whole portfolio from Search Console in one sitting.

## Why Bing belongs on the list

Microsoft documents that Copilot and Copilot Chat fetch information from the Bing search service when web search is on. OpenAI says ChatGPT search partners with other search providers, and Microsoft announced Bing as the default search engine in ChatGPT back in 2023. DuckDuckGo says it sources its traditional links largely from Bing. A company site that Bing has never been told about is relying on Bing to find it unaided, and every one of those answers inherits that gap.

My position is simple: if a company has connected its sites to Google and skipped Bing, it has done half the job, and the missing half takes fifteen minutes.

## Decide who owns the account before anyone signs in

The account question causes more trouble later than any technical setting, so I settle it first. Bing Webmaster Tools accepts a Microsoft, Google, or Facebook sign-in. For a company, I want the owner to be an address the company controls for good, such as a shared marketing mailbox or the Google Workspace account that already owns Search Console, and never a freelancer's personal login.

Then I look for an existing setup. A former agency or a departed employee often verified the main domain years ago. If that account exists, I ask for it to be transferred or for the company account to be added as an owner. Two parallel owners who don't know about each other is how settings get changed with nobody accountable.

## Import the whole portfolio from Search Console

From the company account, add a site and choose the import from Google Search Console. Bing asks Google for read access and then shows every property that Google account can see, with the role on each and how many sitemaps it holds. Select them all, or every one the company still runs, and confirm.

What Bing's own announcement of the feature promises:
- The imported sites are verified on arrival, with nothing to upload and no DNS change.
- Their submitted sitemaps come with them.
- One pass takes up to 100 sites, and you can repeat it; an account holds up to 1,000.
- Reports can take up to 48 hours to fill in for a site that was just verified.

The import is also an inventory. The list Bing shows is every property the company ever verified with Google, and it usually includes a site or two that should have been retired. I note those for a separate decision rather than importing a domain nobody maintains.

## Audit what came across

I give each imported site the same five minute pass:
1. The address matches the canonical address on the live site, including https and the www choice.
2. Each sitemap shows a status and a URL count. A site whose sitemap was only declared in robots.txt arrives with an empty list, so I submit it.
3. No sitemap is listed twice.
4. URL Inspection on the homepage shows that Bing can fetch the live page. When the browser loads it and Bing cannot, the cause is almost always a firewall or bot protection rule.
5. Users and roles match the company's current staff and vendors.

## Back up verification on the sites that matter

Imported sites stay verified through their link to Search Console. Bing says it checks that link periodically, and if access to the Search Console account is revoked, the sites lose verification through it. In a company that happens for ordinary reasons: the person whose Google account authorized the import leaves, a security review removes old app permissions, or someone tidies up Search Console users. Every imported site can drop at once.

So on the main domain and any site that earns money, I add a manual verification too: the BingSiteAuth.xml file in the site root, the msvalidate.01 meta tag in the homepage head, or the CNAME record in DNS. Whichever method the company's developers can maintain without thinking about it is the right one. If the portfolio ever shows a wave of unverified sites, I rerun the import, and the manual methods hold the important ones in the meantime.

## Add IndexNow to every release process

Sitemaps describe what exists. IndexNow announces what changed, and the IndexNow FAQ lists Amazon, Bing, Naver, Seznam.cz, Yandex, and Yep as participating engines that share submissions with one another. For a portfolio, the useful rule is that every site's publishing process sends its changed URLs on release, whatever platform the site runs on. My [IndexNow publishing workflow guide](https://gerriscorp.com/guides/indexnow-ai-search/) covers the release checkpoints; the short version is a key file at each site root and a notification on every publish, checked on the IndexNow page in Bing Webmaster Tools.

## Give Bing a place in the monthly report

Once the portfolio is in, Bing Webmaster Tools reports things Search Console does not, including its AI Performance report on citations in Copilot and Bing's AI summaries. I put one Bing line per site into the monthly report: indexed pages, crawl errors, and citations. A site that falls out of Bing should be noticed the same month, the same way a Search Console coverage drop would be.

## Questions about Bing Webmaster Tools for many sites

### How many websites can one Bing Webmaster Tools account hold?

Up to 1,000. The import from Search Console takes up to 100 sites at a time and can be repeated until the account reaches that limit.

### Does the import bring over the sitemaps?

Yes, the sitemaps submitted in Search Console come across with each site. A sitemap that was never submitted to Google has to be added in Bing by hand.

### Why did every imported site become unverified at once?

Imported verification depends on access to the Search Console account that authorized the import. When that access is revoked, Bing stops verifying the sites through it. Rerun the import and add a manual method to the sites that matter.

### Should the agency own the company's Bing account?

No. The company should own it with an address it controls, and add the agency as a user. That keeps access and history in place when vendors change.

## Want me to handle this for you?

This guide shows you how to do it yourself. If you'd rather hand it to someone who does this work for clients, I'm glad to help: tell me what's happening and I'll tell you where I'd start.

[Book a 30 minute call](https://calendly.com/chrisabraham/30) [Call +1 202-352-5051](tel:+12023525051) [Email chris@gerriscorp.com](mailto:chris@gerriscorp.com)

If your company hires through Upwork, you'll find me [there as well](https://www.upwork.com/freelancers/chrisjabraham).

## Suggested next

Where to go from here: [Website restore drills](https://gerriscorp.com/guides/restore-drills/) covers the neighboring ground.

## References
- [Bing Webmaster Blog: Import sites from Search Console to Bing Webmaster Tools (2019)](https://blogs.bing.com/webmaster/september-2019/Import-sites-from-Search-Console-to-Bing-Webmaster-Tools)
- [Bing Webmaster Blog: Introducing Social Login for Bing Webmaster Tools (2018)](https://blogs.bing.com/webmaster/january-2018/Introducing-Social-Login-for-Bing-Webmaster-Tools)
- [Microsoft Learn: Web search in Microsoft Copilot and Copilot Chat](https://learn.microsoft.com/en-us/microsoft-365/copilot/manage-public-web-access)
- [OpenAI Help Center: Searching the web with ChatGPT](https://help.openai.com/en/articles/9237897)
- [DuckDuckGo Help Pages: Where results come from](https://duckduckgo.com/duckduckgo-help-pages/results/sources)
- [IndexNow frequently asked questions](https://www.indexnow.org/faq)

Written by [Chris Abraham](https://gerriscorp.com/about/), founder of Gerris Corp in Arlington, Virginia, from his own client engagements, with every technical claim checked against the documentation listed. Websites since 1994, digital marketing since 2002. [Editorial standards](https://gerriscorp.com/standards/) · [Upwork profile](https://www.upwork.com/freelancers/chrisjabraham)
