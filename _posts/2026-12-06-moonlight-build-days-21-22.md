---
layout: post
title: "Moonlight Build Days 21-22 - Moonlight 1.5 Is Live"
date: 2026-12-06 23:59:00 +0530
category: moonlight
description: "58 merges in three days: a page for every medicine and every protein, one search for all three, a new home page with tonight's real moon, and a release we can name: Moonlight 1.5."
---

*Team Moonlight: I lead the product and the tech, Papa runs the sprint with me, and AI agents write the code. One planning window (MAIN) writes the tickets and checks every pull request before anything is merged.*

## Moonlight 1.5 is live

- **Three ends.** See the links between diseases, medicines and proteins: the same facts from three ends.
- **A page behind each.** 3,273 diseases, 3,388 medicines and 1,025 proteins, from data on 20,562 diseases and 13,267 proteins.
- **Seven public sources.** Open Targets, ClinicalTrials.gov, ChEMBL, UniProt, HGNC, the AlphaFold database, and the regulators FDA, EMA and PMDA.
- **Drawings.** Molecules drawn stroke by stroke by Moonlight's own code. 984 predicted protein shapes to turn with a finger, 11 MB in all.
- **One search box for all three.** 4,749 everyday words open the right page, no medical name needed.
- **Trials and warnings.** Recruiting trials filtered by country. Boxed warnings from the regulators' own labels. Every change made by hand listed in public.
- **Tonight's real moon** on the home page, computed by an astronomical formula and checked against US Naval Observatory values.
- **Built for a phone.** Tested down to the narrowest screens, day and night, and every page prints cleanly for a doctor.
- **The code.** About 134,000 lines, three-quarters of the Python being tests. 4,460 automated tests before any change goes live. 1,000 commits, 297 merged pull requests, 58 in the last three days.
- **One small server.** One processor, 2 GB of memory.
- **Checked before release.** All 7,766 sitemap addresses opened and checked. The sitemaps are with Google, and indexing has begun.
- **Open code, citable release.**

Check Moonlight 1.5 at [www.moonlightclues.com](https://www.moonlightclues.com).

![The Moonlight home page at night, with the moon](/assets/images/v15-01-home.png)
*The new home page at night. The moon is tonight's moon.*

## Day 21 (Friday 4 December): 19 merges

Friday was for the floor under the house.

- **Night view.** A sun and moon button, for reading in bed (256).
- **An audit of our own code.** One agent read the whole codebase and the build, and wrote down what it did not trust (259). Six clean-up tickets followed (260, 261, 264, 265, 266, 267, 268). Published data files are now written once and never replaced. There is a written way to roll back. The tests reset themselves between files. A deploy now says truthfully what is live.
- **Medicine data.** Every medicine's facts are built from the disease pages, so the two can never disagree (262, 269, 272).
- **Medicine pages, switched off.** The pages were built and shipped behind a switch, so we could look before anyone else did (271). The molecule drawings came the same night (270).
- **Open Targets 26.12.** A report set their next release beside the one we use (263).

## Day 22 (Saturday 5 December): 36 merges

Papa called it the sprint of a lifetime. It ran from before sunrise to two in the morning.

### Medicine pages

A medicine page is a disease page turned around. The same three tabs list diseases where a disease page lists medicines.

The molecule is on the page (273). Open it large and it draws itself, stroke by stroke (283). Tap an atom and it tells you what element it is (286). Salt forms fold into their medicine (276).

I asked for "Print this page" and "New search" at the top, because I send printed pages to my grandparents. They are there now (301).

Papa asked why cilnidipine was missing from the list. The database calls it approved but gives no regulator record. We chose to list such medicines, in their own box that never opens by itself (284, 291).

![A medicine page on a phone](/assets/images/v15-02-medicine.png)
*A medicine page: the name, the numbers, the molecule and the three tabs.*

![The molecule in the large view](/assets/images/v15-03-molecule.png)
*The large view. Each corner is a carbon atom.*

### Protein pages

Every protein that an approved medicine acts on has a page: 1,025 of them, with an A to Z (290, 296, 305, 308).

The page shows the medicines that act on the protein, the diseases linked to it, and its predicted shape (292). The shape comes from the AlphaFold database. It is a computer prediction and was not measured in a lab, and the page says so. You can turn it with a finger.

![The CFTR protein page with its predicted shape](/assets/images/v15-04-protein.png)
*CFTR, the protein behind cystic fibrosis, with its predicted shape.*

![Proteins, A to Z](/assets/images/v15-05-proteins-a-to-z.png)
*Proteins, A to Z.*

### One search

There is one search box now, for diseases, medicines and proteins (288). It follows seven rules. The one I care about most: Moonlight never picks between two meanings for you. It shows both.

Then the everyday words (306). Type "heart attack" or "high blood pressure" and the right page comes first. If nothing matches, the page says so plainly: Moonlight looks up names. It does not answer questions.

![Search results in three groups](/assets/images/v15-06-search.png)
*One search, three groups.*

### The home page and the guide

The home page is new (300). At night it shows the sky, and the moon is the real one for tonight (307). Every page now has the same header and footer (298).

The guide has its own address, moonlightclues.com/guide (299). It explains the three kinds of page, why a name may be missing, and where every fact comes from.

![The guide on a phone](/assets/images/v15-07-guide.png)
*The guide.*

### Trials

101 trial links that had nothing to do with their disease were dropped (285). 635 more are hidden from "Recruiting now" (302). The trial's phase now sits on its own line (310, 311).

![Recruiting now, filtered by country](/assets/images/v15-08-recruiting-now.png)
*Recruiting now for cystic fibrosis, by country.*

### Checking our own work

We made a private copy of the site with every switch on (293, 303), and the agents audited it before anyone else saw it. One opened every one of the 7,766 addresses in the sitemap. Another loaded pages on a phone-sized screen, day and night, and looked for anything broken. Their findings became three fix tickets (297, 310, 311).

The last switches went on at six minutes past eleven on Saturday night.

## The night after (Sunday 6 December, after midnight): 3 merges

- **The guide, read properly.** A few of the guide's new sentences were not quite true. Papa said we should audit the whole guide once, not fix it bit by bit. MAIN read every line against the data and found nine things. One ticket fixed all nine (312).
- **The release.** Moonlight got its first version with a name: 1.5. The release notes and the citation file were merged (309), and the tag v1.5.0 was made at ten to two in the morning.

## News from outside

- **A fourth thread with Open Targets.** On Saturday I posted about trials for glioma that the data links to paraganglioma, a different disease. It is in their current release and their next one.
- **A reader wrote in.** Someone who used the site sent us feedback, and we wrote back.
- **Google.** The sitemap now has 7,766 addresses. We sent the sitemaps to Google again on Saturday night.

## What went wrong

- **A build failed in the night.** We pinned every Python package to the last good build (275, 277).
- **A fix broke something else.** After one audit fix, the trial's phase wrapped badly on the disease page. An agent caught it, and the next ticket put it on its own line (311).
- **MAIN's own check was wrong.** It expected "metformin" to jump straight to its page, against our own rule. The switch went off for a few minutes and came back on with the right check.
- **Tickets got lost again.** Tickets written inside a reply to Papa never reached the agents. Now every ticket is repeated in a message addressed to them.
- **The guide.** MAIN checked the code but did not read the new sentences against the data the first time. That is the audit above.
- **We were late.** We said eleven at night. It was ten to two.
- **Disease pages print without the Moonlight name on top.** Medicine and protein pages have it. Papa spotted it on Sunday morning, and the fix is being built.

## Merge log

| When | Merges |
|---|---|
| Friday 4 December | 254, 255, 256, 258, 257, 259, 260, 261, 263, 262, 264, 265, 266, 267, 268, 269, 271, 270, 272 |
| Saturday 5 December | 275, 277, 273, 274, 276, 278, 279, 280, 281, 282, 283, 284, 285, 286, 287, 289, 288, 293, 291, 292, 294, 295, 290, 301, 302, 300, 303, 296, 299, 305, 306, 308, 307, 298, 297, 310 |
| Sunday 6 December, after midnight | 311, 312, 309 |

304 was closed without merging.

## What is next

- The older search path still sends what you type to Gemini and Open Targets. The guide says so. Fixing it is the next ticket.
- The Moonlight name on printed disease pages.
- I have 299 new sentences to read and sign.
- Moving to Open Targets 26.12 before the end of January.
- A doctor to look at the trials we were not sure about.

*Moonlight is for learning and research exploration. It is not medical advice. Never start, stop or change any medicine without a doctor.*
