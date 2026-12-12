> How gerriscorp.com is made: the water strider logo by Oliver Uberti, a Plone inspired design, a Python generator, GitHub Pages, and checks every page passes.
>
> Source: https://gerriscorp.com/colophon/ · Updated 2026-12-07 · By Chris Abraham, Gerris Corp

# Colophon

A colophon is the note at the back of a well-made book about how it was made. This is that note for gerriscorp.com.

## The name and the logo

I row, and on good mornings I scull on the Potomac. The still water along the banks holds pond skaters, *Gerris lacustris*, the common water strider, standing on the surface film and crossing it without ever breaking through. A carbon fiber racing shell rides the same way, especially a double: long, light, balanced on top of the water instead of in it. The shells have always looked like striders to me. What the striders are doing out there is mostly hunting, courting, and mating, a whole life conducted on surface tension, and the lightness of being in it is what stayed with me.

The insect earns the admiration. Its front legs end in claws and read the ripples that struggling prey makes in the surface film, so it hunts by vibration, and piercing mouthparts finish the work; mosquito larvae are high on the menu. Wikipedia reports all of this in the driest language available. My complete review of the species: TOTAL BADASS. It also walks on water. (Do I have a Jesus complex?)

The rest of the field notes, gathered from a shell over the years: the legs carry thousands of microscopic hairs scored with tiny grooves that trap air, and they hold up fifteen times the insect's weight without sinking. A strider stays afloat through a rainstorm. It can move at a hundred body lengths a second. When its water dries up, it grows wings and flies off to scout for more, and a few of its cousins live on the open ocean, far out to sea, with no shore in any direction.

So the name went on in order. First it went on my Hudson Boat Works rowing shell. Then it went on my Honda XR650L. Then it went on the digital firm Dan Krueger and I run, and that is where it stayed.

The naming system follows the biology. A genus is capitalized and the species under it is lowercase, so the parent company is Gerris corp and the practices sit under it like species: Gerris digital, Gerris search, Gerris outreach, Gerris engagement, Gerris social. One taxonomic worry, for the record: I may have the wrong species, but I have the right genus. *Gerris remigis* has been reclassified as *Aquarius remigis*, and I am quadruple Pisces, so Aquarius corp was never going to happen.

After the firm was incorporated, I asked my buddy [Oliver Uberti](https://www.oliveruberti.com/) to design the logo. Oliver is a dear friend and a remarkable artist. He was a senior design editor at National Geographic and is the co-author and designer of [Atlas of the Invisible](https://www.amazon.com/dp/0393651517?tag=gerris-20), [London: The Information Capital](https://www.amazon.com/dp/1846148472?tag=gerris-20), [Where the Animals Go](https://www.amazon.com/dp/0393634027?tag=gerris-20), and [Notes from a Public Typewriter](https://www.amazon.com/dp/1538729113?tag=gerris-20). What he drew in 2012 gave the company its emblem and settled the name for good: any thought of renaming the agency ended the day I saw it. The Gerris logo, drawn by [Oliver Uberti](https://www.oliveruberti.com/) in 2012.

Oliver's second round of sketches, dated October 25, 2012, set four ideas over the words "Gerris Web Strategies": contact points drawn as ripples, contact points drawn as dots, a single point of contact with a ripple and a smile, and the strider itself, which he called Strider/Connector. The strider is the one that became the logo. [Oliver Uberti](https://www.oliveruberti.com/)'s Phase II revisions, October 25, 2012. Concept 1, Strider/Connector, became the Gerris logo.

## Design

The look borrows from the classic Plone theme I've used for my own sites for two decades: tabbed navigation, slate blue links, and nothing between the reader and the words. Body text is black Verdana at 18 pixels for legibility. The accent colors, a burnt orange for the name, a blue for page titles, and a teal for section heads, were each darkened until they pass the WCAG contrast standard against white.

## How it's built

OpenAI Codex and Claude Code now share the work of maintaining and improving this site under my direction. I also use GitHub Copilot, Gemini, Grok, and sometimes Perplexity. The original terminal build described below was done with Claude Code.

Every page starts as a plain HTML file. A small Python program reads them, wraps each in the shared header and footer, and writes the finished site: pages, a Markdown copy of each page for AI tools, XML and HTML sitemaps, an Atom feed, llms.txt, and redirect pages for more than 400 addresses from the old gerriscorp.com. Before anything is published, the same program checks every page: title and description lengths, one heading per page, minimum word counts, first person singular, no copied phrasing between pages, and no broken internal links. If a page fails, nothing ships.

The site was written and built in a terminal, over SSH from a ThinkPad X220 to a Linux server at DigitalOcean, working alongside Claude Code, Anthropic's AI coding assistant. I set the requirements, made the editorial calls, and checked every fact; the assistant wrote code and drafts to my direction. [The editorial standards](https://gerriscorp.com/standards/) describe how that division of labor works.

## Hosting and delivery

The finished files are served by GitHub Pages over HTTPS, with DNS at Cloudflare. There's no database, no content management system, and no server code to patch. The only script is Google Analytics, set up with consent mode, as described on the [privacy page](https://gerriscorp.com/privacy/).

## Tested with
- Lynx, the text browser, to see each page the way screen readers and crawlers receive it. My notes on that are in [Lynx for website QA](https://gerriscorp.com/guides/lynx-qa/).
- Google PageSpeed Insights and Lighthouse, for performance, accessibility, best practices, and SEO.
- Google Search Console and Bing Webmaster Tools, with IndexNow announcing every change to Bing.

## Source

The code and content live in a public repository: [github.com/chrisabraham/gerriscorp](https://github.com/chrisabraham/gerriscorp). The site went live on October 5, 2026.

Links to books and gear on Amazon carry my Amazon Associates tag. As an Amazon Associate I earn from qualifying purchases.

## Suggested next

Where to go from here: [Services](https://gerriscorp.com/services/) covers the neighboring ground.

Updated December 7, 2026
