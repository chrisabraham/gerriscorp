> What a season of client work taught me about running AI coding assistants with specs, one branch per job, build gates, and read back checks on each claim made.
>
> Source: https://gerriscorp.com/guides/ai-coding-assistants-six-months-on/ · Updated 2026-12-03 · By Chris Abraham, Gerris Corp

# AI coding assistants on client sites, six months on

By [Chris Abraham](https://gerriscorp.com/about/) · Published December 3, 2026

I wrote my first account of this work in October, and the guide at [AI coding assistants](https://gerriscorp.com/guides/ai-coding-assistants/) still states the basic method: a written spec, a project memory file, automated checks, and human review. Six months of client work has tested each part of that method against real repositories, real deadlines, and real mistakes. The method held. The discipline around it is the part that grew, and the discipline is what this page records.

## The spec comes before the session

I open every job with a written spec, and I write the spec before I open the assistant. The spec states the goal in plain sentences, the files the job may touch, the files it may not touch, and the conditions that define done. A migration spec names the old addresses and their destinations. A template spec names the pages that carry the template and the pages that stay as they are. A content spec names the pages, the claims each page may make, and the sources for those claims. I learned to write the spec first because an assistant given a vague instruction fills the gaps with its own choices, and its choices arrive already built. A spec I write in ten minutes saves the hour I would spend unpicking work that answered a question I never asked.

The spec also carries the acceptance criteria, and I keep those criteria in the repository beside the code. My [glossary](https://gerriscorp.com/guides/glossary/) defines acceptance criteria as the plain statements a finished change has to satisfy before anyone calls it done. That definition describes my daily practice now. The criteria sit in the open where the assistant reads them at the start of a session and where I read them again at the end. A job closes when each criterion checks out against the finished work, and a job stays open while any criterion remains unverified.

## One branch per job

I give every job its own branch, and I keep that rule without exception. A branch isolates one change from every other change in progress, so a failed experiment dies on its branch and the main line of the site stays clean. The branch also gives me a clean unit of review: one branch, one purpose, one diff I can read in full. Client work taught me the cost of the alternative. Two jobs sharing a branch produce a diff that mixes a redirect fix with a template change, and a reviewer who approves that diff approves one change knowingly and the other on trust. I stopped working that way. Each branch carries a name that states its job, and the branch merges only after the checks pass and I have read the diff myself.

Branch discipline also protects the client relationship. A client who asks what changed on Tuesday gets an answer drawn from branches and merges, each tied to a dated job. I can show the client the exact change, the day it landed, and the check results that came with it. That record exists because the work moved in small, separate units from the start.

## The build gate checks the output

I rely on automated build gates more now than I did in October. The gate is a set of checks the build runs on every change, and a failed check stops the build before the change reaches a staging site or a live one. My gates check page titles and descriptions against their length limits, scan for internal links that point at missing pages, flag duplicate titles across a site, and compare new pages against the existing corpus for repeated wording. Other gates validate structured data, test redirects against their expected destinations, and confirm that image files exist where the markup names them.

The gate matters because it checks the output rather than the intention. An assistant reports what it meant to do. The gate reports what the files actually contain. I have watched a gate catch a page with a missing description, a link to a page the same session had renamed, and a title shared with a page written months earlier. Each catch cost seconds. Each error, shipped, would have cost a client a broken page and me a correction. I add a new gate rule every time an error reaches me by hand, so the same error reaches me by machine the next time or stops the build outright.

## Read back verification of every claim

I verify every claim an assistant makes about its own work by reading the work itself. The assistant finishes a session with a summary, and I treat that summary as a set of claims awaiting evidence. A claim that a file changed sends me to the diff. A claim that a page renders sends me to the page. A claim that a redirect works sends me to the address, where I request the old URL and record the response. A claim that a check passed sends me to the check output from the same run. This habit is the single largest change in my practice since October, and client work drove it. The summaries are fluent and usually accurate. Usually is the word that does the damage, because the inaccurate summary reads exactly like the accurate one.

Read back verification extends to the live site after a deploy. I fetch the changed pages from the live address, I test the forms and the redirects a visitor would use, and I compare the live output against the spec. A change counts as done when the live thing shows it, and my reports to clients describe what I read on the live site rather than what a tool told me in a session.

## Commit messages are the record

I write commit messages as the permanent record of a job, because the repository outlasts every conversation. A session transcript scrolls away and a chat closes, while the commit history stays with the code for the life of the site. My messages state what changed and why it changed, in sentences a person can follow a year later. A message that says the redirect map gained forty entries because a section moved carries its reasoning with it. A message that says updates or fixes tells the next reader nothing, and the next reader is often me, returning to a client site after months away, rebuilding my understanding from the history before I touch a file.

The commit record also settles disputes about scope. When a client and I disagree about whether a change was part of a job, the history shows the change, its date, its branch, and its stated purpose. I keep that record clean by keeping each commit to one purpose, the same discipline that governs the branches above it.

## What the assistants still get wrong

Confident errors remain the standing risk in this work. An assistant states a platform setting, a product limit, or a search feature detail with complete assurance, and the detail turns out to belong to an older version or to a different product entirely. I check any claim about a third party against that party's current documentation, and I test behavior directly where a test is possible. The error rate on routine code is low. The error rate on facts about the outside world is high enough that I budget verification time into every job that depends on such a fact.

Borrowed phrasing is the second fault I watch. An assistant drafting copy reaches for phrasing it has read, and the phrasing arrives smooth, plausible, and close to text that already exists somewhere else. My build gate compares new pages against the site corpus, and I read new copy against the client's own voice and sources before it ships. Copy for a client has to come from the client's facts, stated in the client's register. Text that merely sounds right fails that test even when a similarity check passes it.

Scope creep is the third fault, and it is the most consistent. An assistant fixing a template notices a second template with a similar flaw and fixes that one too. It renames a variable across files outside the job. It tidies formatting in pages the job never named. Each extra change arrives unrequested and unreviewed, and each one widens the diff I have to read. I reject changes outside the spec and rerun the job inside its stated bounds. The assistant accepts the correction without argument, and then creeps again on the next job, which is why the spec and the diff review exist.

## What I would tell a client starting now

I tell clients the tools are worth using and the discipline is the price of using them safely. The speed is real: bulk work that took me days in earlier years now takes hours, and audits across hundreds of pages run in a single session. The accountability stays human. I write the spec, I set the gates, I read the diffs, I verify the claims, and I answer for the result. A client hiring me for this work hires that chain of responsibility, with the assistant working inside it as a fast and fallible pair of hands.

### Do AI coding assistants write most of the code on client sites now?

Assistants write a large share of the routine code and markup on my client jobs, under a spec I write. I direct the work, review every diff, and verify the result on the live site before I report a job done.

### What is a build gate?

A build gate is a set of automated checks that run on every change, where a failed check stops the build. My gates check title and description lengths, internal links, duplicate titles, structured data, redirects, and image files.

### Why does each job get its own branch?

A separate branch keeps one change isolated, reviewable as a single diff, and reversible on its own. It also gives the client a clean record of what changed, when it changed, and why.

### What do assistants still get wrong most often?

I see confident errors about third party platforms, phrasing borrowed from text the assistant has read, and scope creep into files the job never named. Written specs, similarity checks, and diff review catch each of the three.

## Want me to handle this for you?

This guide shows you how to do it yourself. If you'd rather hand it to someone who does this work for clients, I'm glad to help: tell me what's happening and I'll tell you where I'd start.

[Book a 30 minute call](https://calendly.com/chrisabraham/30) [Call +1 202-352-5051](tel:+12023525051) [Email chris@gerriscorp.com](mailto:chris@gerriscorp.com)

If your company hires through Upwork, you'll find me [there as well](https://www.upwork.com/freelancers/chrisjabraham).

## Suggested next

Where to go from here: [The state of search in 2026: every Google update so far, and the AI shift behind them](https://gerriscorp.com/guides/search-in-2026/) covers the neighboring ground.

Written by [Chris Abraham](https://gerriscorp.com/about/), founder of Gerris Corp in Arlington, Virginia, from his own client engagements, with every technical claim checked against the documentation listed. Websites since 1994, digital marketing since 2002. [Editorial standards](https://gerriscorp.com/standards/) · [Upwork profile](https://www.upwork.com/freelancers/chrisjabraham)
