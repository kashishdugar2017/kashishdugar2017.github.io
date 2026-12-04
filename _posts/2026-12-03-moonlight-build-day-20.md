---
layout: post
title: "Moonlight Build Day 20 - Every Disease Gets a Page"
date: 2026-12-03 23:59:00 +0530
category: moonlight
description: "53 merges in one day and one night: our own copy of Open Targets, a page for every disease, Moonlight on Google, cleaner trials and a disease A to Z with our own search."
---

*Team Moonlight: I lead the product and the tech, Papa runs the sprint with me, and AI agents write the code. One planning window (MAIN) writes the tickets and checks every pull request before anything is merged.*

## The short version

- **53 merges.** 49 on Thursday and 4 more before breakfast on Friday. Our biggest day by far.
- **Our own copy of Open Targets.** Moonlight now keeps its own checked copy of each Open Targets release and builds every page from it.
- **Every disease now has its own page.** 20,562 pages, each with its own address, like moonlightclues.com/disease/cystic-fibrosis.
- **Moonlight is on Google.** The 3,273 pages that have a medicine or a trial went to Google in a sitemap on Thursday night.
- **A disease A to Z.** moonlightclues.com/diseases lists all 3,273, letter by letter, with our own search. Type "flu" and it finds it.
- **Cleaner trials.** 548 trial links that two computers agreed had nothing to do with the disease are gone.

## Day 20 (Thursday 3 December): 49 merges

### Our own copy of Open Targets

Until now, every Moonlight page asked Open Targets for its facts while you waited. That was slow, and it meant a page could change in the middle of the day without us knowing.

Now Moonlight keeps its own copy of each Open Targets release (200). A robot downloads release 26.09, turns it into one database file of about 190 MB, and puts it in our storage. The file gets a fingerprint, a long code that changes if even one letter in the file changes. Every time the site is built, it downloads the file again and checks four things: the size, the fingerprint, that the file opens, and that it is the right release. If any check fails, the build stops and the old site stays up.

Then the pages switched over to read only from our copy (212). One page never mixes our copy with live Open Targets (234). This fixed a real bug: cystic fibrosis showed one number of trial medicines on the page and a different one in the browser. Now it says 478 in both places. I signed the rule: live Open Targets is only asked when a disease is missing from our copy.

Why this matters: every number on a page now comes from one release we have checked, on a date we can name. The footer says so: "Data: Open Targets release 26.09".

### A page for every disease

Our own copy is what made this possible. First we planned the addresses and the redirects from the old links (207). Then we built a file that holds every disease page, ready-made from our copy (215), and drew the pages on the server so they open at once and work without scripts (221). The links on the page became real links that Google can follow (231).

![The cystic fibrosis page on a phone](/assets/images/moonlight/day-20/01-cystic-fibrosis-page.png)
*Cystic fibrosis, at its own address: name, description, tiles and tabs.*

Because the page build has to happen inside the image, we fixed the image so the build step was allowed in (225, 227). HEAD requests now get the same answer as GET (222).

Building 20,562 pages takes real computing. Every merge to main starts a fresh build on Google Cloud Build, which builds the site's image from scratch and then hands it to Cloud Run, where the site lives. Cloud Build's default machine, e2-standard-2, has 2 CPUs. We had already moved to e2-highcpu-8 (8 CPUs). On Thursday evening, with merges landing every few minutes, Papa moved the build to e2-highcpu-32: 32 CPUs, the biggest machine Cloud Build offers without setting up a private pool. The page step alone is about 14 minutes of CPU work, and a full build went from about 17 minutes on 8 CPUs to about 7 to 12 minutes on 32. Only the build machine changed. The live site still runs on the same Cloud Run service.

### Getting ready for Google

The sitemap and robots.txt were built but kept switched off (218), with a runbook for sending plain http to https (217). The hidden labels for Google, called structured data, were built and also switched off (230). We are keeping those off until a clinician has seen how they read. A smoke check now opens 12 real disease pages after every deploy and fails loudly if anything is wrong (219).

![Moonlight's sitemap](/assets/images/moonlight/day-20/02-sitemap.png)
*The sitemap: the A to Z pages first, then the 3,273 disease pages, one line each.*

### Trials

Trials are now also matched by the condition names in the ClinicalTrials.gov register, not just by Open Targets (203). A weekly robot refreshes the trials and opens a pull request with the new file's fingerprint, and only a person can merge it (201, 211). The new trials file went in on Thursday morning (209).

Matching by name brings in mistakes too, so we checked all 52,237 name links. A computer sorted every link (237), then a second, stronger computer re-read the doubtful ones (242). Papa decided: where both computers say a trial has nothing to do with the disease, it goes. "We don't want clutter on Moonlight." MAIN checked 30 of them by hand and kept 7 links back for a doctor to look at, because they come from one trial listed under several leukaemias and one medulloblastoma trial. We built the drop list (246) and filled it with the other 549 (247). In the end 548 came out, because one of the trials had finished that same day and its link had already gone.

### Polish

Two design reviews came in as documents: one on the disease page (202) and one with polish ideas (229). I said yes to most of it. From them:

- Long medicine names now break only at a hyphen (204).
- The teal text is darker so it is easier to read (208 found the problem, 210 fixed it).
- Four quick fixes: "1 medicine", not "1 medicines"; no "Forms" line that just repeats the name; bigger tap targets (233).
- Softer, cleaner styling (236).
- A new layout for the top of the page: name, description, tiles, then tabs (244).
- Each tab now counts only its own main list, and every folded box shows its own count (248). Before, the Approved tab could say 30 while only 1 card showed.

![Bronchiectasis tabs before and after](/assets/images/moonlight/day-20/03-tabs-before-after.png)
*Bronchiectasis. Before: the tile said 1 approved but the tab said 30. After: the tab says 1, and the wider-group box shows its own 29.*

### Fixing the data

- **Fragile X.** The description from the database was wrong for fragile X, so we hide it by hand (239). We will tell Open Targets.
- **"Hereditary disease" is too broad.** It put asfotase alfa, a medicine for a bone disease, on 1,069 pages of genetic diseases that have nothing to do with it. One rule removed it from all of them (245).

![The fragile X page](/assets/images/moonlight/day-20/04-fragile-x.png)
*Fragile X now: no wrong description, 0 approved, 28 medicines in trials and 14 new clues.*

- **Red lines.** Three eye-pressure drops got a red line on high blood pressure (226), and tetrabenazine got one on essential tremor (228). A red line means the database lists the medicine as approved, but no label we could find agrees.
- **First-approved years.** Salts and esters now share the year of the medicine they come from (232). We also fixed follitropin and zinc acetate (235) and eight more years from European records (241, 243).
- **Dead links.** 27 label links that no longer opened were replaced (240).
- **My decisions of 3 December** went in (224). I signed all 21 of them at 5:25 that evening.

### Checking our own work

Before building more, we checked what we already had. Each of these is a report, not a change: hand-added approvals (205), withdrawals (206), limits (213), corrections (214), six hand lists (216), approval years (220), four more lists (223), and a re-read of labels (238).

## The night after (Friday 4 December, before breakfast): 4 merges

I went to bed. Papa and the agents kept going.

- **Switching on.** A check of the live site said GO. Papa switched on the redirects, then the sitemap, and the sitemap was sent to Google. Old links like /?disease=MONDO_0009061 now land on /disease/cystic-fibrosis.

![Search Console sitemap screen](/assets/images/moonlight/day-20/05-search-console.png)
*Google read the sitemap the same day: Success, 3,273 pages found.*

- **The trials file again.** The new trials file landed in the same place as the old one, so the site could not build until we pointed it at the new file (250). Nothing on the live site broke, because of the fingerprint check.
- **Small fixes.** The ClinicalTrials.gov-only box counts medicines, not trials, and the tabs never wrap on a small phone (249). Labels on the cards got plainer (251).
- **The disease A to Z** (253). A letter grid with how many diseases sit behind each letter, one page per letter, and big letters like C and P split into "Ca", "Ch" and so on. It has its own search that works even with scripts off, and it finds other names too. Papa cleared the words on that page so it could ship; I will sign them.

![The disease A to Z](/assets/images/moonlight/day-20/06-diseases-a-to-z.png)
*moonlightclues.com/diseases: every letter shows how many diseases sit behind it.*

![Letter C of the disease index](/assets/images/moonlight/day-20/07-letter-c.png)
*Letter C has 359 diseases, so it is split into C3, Ca, Ce, Ch and so on.*

![Searching for flu](/assets/images/moonlight/day-20/08-search-flu.png)
*Search works even with scripts off. "flu" finds Orthomyxoviridae infectious disease first, its database name, and says why.*

## News from outside

- **Open Targets replied to my forum post.** Before their next release, 26.12, I tried our questions on their test server and found six changes that were not in their list of breaking changes. Their team answered on Thursday. They said the list was not complete and pointed us to their migration guide. The old version keeps working with 26.09 data until the end of January 2027. And they added the data types I asked about to 26.12, even though their own website does not use them. This is the third thread I have started there. In my first, they confirmed the seven wrong approvals I found. In my second, about labels that name a disease only as "post-…", missing approvals and a reversed action type, they checked every case against their next release, 26.12, and fixed most of them. That includes the seven, and it goes wider: hundreds of approvals that no regulator document supports are removed in 26.12. They also put multiple sclerosis back on its own record.
- **What it means for us.** Most of Moonlight already reads our own copy, so 26.12 will be a new copy to build and check, not a scramble. A few things are still asked live: a disease's record and its family. Those move to our copy before the end of January.
- **A reader who invests in startups** sent tips on how to do well on Google. Most of them we had already done. One taught us something: Google sees our Approved and In trials lists, but not New clues, because those load later. We think that is right for now, because New clues are ideas, not facts. I will decide.

## What went wrong

- **The build broke after merge 221.** The step that builds the pages was not allowed into the image. MAIN had only run the tests, not a real build. We fixed it (225) and added a test so it cannot happen again.
- **One ticket never reached its agent.** Now every ticket gets a "started" reply.
- **The trials file overwrote the old one** in our storage. The live site was fine, but for a few hours no new version could build. Next time, a new file gets a new place.
- **Multiple sclerosis has no plain page.** In release 26.09, Open Targets files it as "multiple sclerosis symptom measurement". Their 26.12 release fixes it, so it comes right when we build our 26.12 copy.

## Merge log

| When | Merges |
|---|---|
| Thursday 3 December | 200, 201, 202, 203, 204, 205, 206, 207, 208, 209, 210, 211, 212, 213, 214, 215, 216, 217, 218, 219, 220, 221, 222, 223, 224, 225, 226, 227, 228, 229, 230, 231, 232, 233, 234, 235, 236, 237, 238, 239, 240, 241, 242, 243, 244, 245, 246, 247, 248 |
| Friday 4 December, before breakfast | 249, 250, 251, 253 |

## What is next

- A night view with a sun and moon button, for reading in bed.
- A description for Google on every page.
- Moving the last live Open Targets questions to our own copy, before 26.12.
- Pages for every medicine and every protein, linked to the disease pages.
- A doctor to look at the trials we were not sure about.

*Moonlight is for learning and research exploration. It is not medical advice. Never start, stop or change any medicine without a doctor.*