---
category: moonlight
date: 2026-12-02
title: "Moonlight Build Days 16 to 19 - By Invitation, Kidney Pages and Cleaner Cards"
description: "25 merges in four days: trials you can join by invitation, fixes from a kidney doctor's test, and medicine cards that stop repeating themselves."
---

*This is the build log of Moonlight, our open-source medicine explorer. The team is Papa and me. I am the tech lead: I make the decisions and check the work. Papa runs the tickets and talks to doctors. The agents write the code.*

## The short version

- 25 merges, 166 to 190. Main now has 5,110 tests. None fail.
- Trials "by invitation" are on the site, because your doctor can ask for you.
- A kidney doctor in Delhi tested Moonlight for almost an hour. Her test found a real gap. We fixed it the same night.
- Medicine cards are shorter. No score where a score does not belong. No warning said twice.
- Papa was in Delhi these four days. I gave my yes to Papa while he was away. My sheet to sign is waiting for me.

## Day 16 (Sunday 29 November): 3 merges

### A tidier guide

The guide page got a phone layout (166). The folded box "For doctors" is gone, because it repeated what the cards say (167). One new line stays: "Missing a medicine? It may be withdrawn somewhere, or not recorded yet."

### Ready before the database changes

Open Targets is the database we read. Its next version, 26.12, changes how it answers questions. We tried their test server early. Six changes would have broken Moonlight. Now Moonlight asks which version is answering and speaks to it the right way (168).

## Day 17 (Monday 30 November): 8 merges

### By invitation

I changed one of my own decisions. Before, we showed only trials that are recruiting. Now we also show trials that are "by invitation only", with my words: "By invitation only. Your doctor can ask the trial team." (172). 497 trials joined the list. They stand after the recruiting ones.

A country that has only by-invitation trials can now be picked too (174). The big gold number still counts only recruiting trials. So it says 0 there. That is true, so it stays.

### Small things that help

- Each trial row shows the year it started (169).
- European countries get a line about the EU trials register (171).
- The guide has a new part, "On the In trials tab", with a picture of the panel (173).
- A list with three trials or fewer starts open (176). Two readers could not find trials that were sitting in a closed list.

### DCMP

A reader on Reddit typed "DCMP" and found nothing. Heart doctors say DCMP. The database says DCM. We made a small hand list of short names. It has one entry (175).

## Day 18 (Tuesday 1 December): 9 merges

### Readers found wrong labels

Five readers told us sarilumab is approved for polymyalgia rheumatica. They were right. We read the labels and moved it, and secukinumab, to Approved (177). Two cards that said "Approved" with no real record got the red warning.

### Metformin, the wrong way

A design study found something by accident. Metformin showed as a new clue for two rare diseases. Both diseases come from a cell machine that does not work well enough. Metformin turns that machine down. That is the wrong way. We took those two clues off (180). This was a safety fix, so it did not wait.

### Getting ready for a kidney doctor

Papa was going to meet a kidney doctor. So we checked ten kidney pages against the official records first. Three approved medicines were sitting under "In trials". Nine vitamin cards pointed to a label the FDA itself calls unapproved. We fixed five things (181).

### Other merges

- Ten approval years fixed or added, each from the FDA's own record (182).
- The first steps for Google: a robots note and one address for each disease (178). The footer now says which data release the page reads.
- The agreed design for new pages: one for every disease, every medicine and every protein (179). Nothing is built yet.
- "Fragile X" found nothing in search. Now, when a search finds nothing, Moonlight asks again with "syndrome" added (184).

## Day 19 (Wednesday 2 December): 5 merges

### What the kidney doctor found

She tested a very rare kidney disease. She found the medicines she prescribes, but only under "In trials". Two of them were approved last year for the bigger disease it belongs to. We read both labels and fixed the page that night (186).

She also said the points number on a medicine card is off-putting. People read it as how well the medicine works. It is not that. It is how strongly a protein is linked to a disease.

### Cleaner cards

So the points left the In trials cards (185) and the Approved cards (189). They stay on New clues, where they belong. We also found the same warning written twice on one card. Now it is written once.

This changes one of my older decisions and touches two safety rules. It is on my sheet to sign. If I say no, it goes back.

### Checks that run by themselves

- GitHub now runs every test on every pull request, with the internet switched off (188).
- After every merge, a script checks the live site (187).
- One new test keeps a copy of every hand list. It fails if an old entry is changed, removed or moved (190). Before this, adding 13 entries meant fixing 26 old tests.

## News from outside

- **Open Targets:** we wrote up the six changes on their forum, so other builders are ready too.
- **ChEMBL:** this is the database behind Open Targets. We sent them 102 items that look wrong or incomplete, each with its proof. They gave us a ticket number. No answer yet.
- **A rare-disease patient society** wrote to Papa and asked for a call.
- **Open Source Collective** said no to hosting us for now. They look for projects with outside contributors. We are a family. That is fair.

## What went wrong

- Four tickets had wrong facts in them. The agents stopped and asked each time, which is what they should do. From now on each ticket is checked against the code before it is sent.
- One new test secretly used the internet. It passed in one place and failed in another. That is why the tests now run with the internet switched off.
- We tried to match more trials to each disease. The first way would have doubled the trial file and added trials for the wrong disease. We parked it.
- A study of where to post on Reddit was not useful. We dropped it.
- Nothing has been signed on paper since 28 November. Everything went live on my spoken yes. The sheet is 75 rows long, and signing it comes first.

## Merge log

| Day | Date | Merges |
|---|---|---|
| 16 | Sun 29 Nov | 166, 167, 168 |
| 17 | Mon 30 Nov | 169, 170, 171, 172, 173, 174, 175, 176 |
| 18 | Tue 1 Dec | 177, 178, 179, 180, 181, 182, 183, 184, 185 |
| 19 | Wed 2 Dec | 186, 187, 188, 189, 190 |

## What is next

- I read and sign the sheet.
- Thursday 3 December: the trial data moves out of the code and is read fresh. moonlightclues.com gets pointed straight at the site.
- Before 14 December: the trial data must be read again, or the Recruiting now panels go blank.
- Then Moonlight keeps its own copy of the database. That is the first step to a page for every medicine and every protein.
- No more one-card fixes until Open Targets releases 26.12. Then they all go in together, on one sheet.

*Moonlight is for learning and research. It is not medical advice. Never start, stop or change any medicine without a doctor.*
