---
layout: post
title: "Moonlight Build Days 14 and 15 - Trials, Corrections and Recruiting Now"
date: 2026-11-28
category: moonlight
description: "49 merges in two build days: ClinicalTrials.gov joins Moonlight, every correction gets a number, and a new panel shows which trials are recruiting."
---

*Moonlight Build Log: Papa and I are building [Moonlight](https://github.com/Moonlight-Clues/moonlight) with AI agents. I am the tech lead. I make the decisions and check the work. The agents write the code.*

## The short version
Day 13 ended at merge 109. Day 15 ended at merge 165. In between, 49 pull requests were merged. Seven numbers were closed without merging, like the old pitch decks we threw out.

I was not at the keyboard for most of this. Papa ran the sprint with the agents and pressed merge. My job is the decision sheet. I signed my decision sheet on Thursday afternoon. The new words that came after it are still waiting for me, and I will read them before I say they are mine.

Every merge had the same rule. The planning agent ran all the tests on the merged code first. Only then did it write "you may merge". By the end there were 4,609 tests.

## Day 14 (Thursday 26 and Friday 27 November): 44 merges

### A second library
Until now Moonlight read one big source, Open Targets. Now it also reads ClinicalTrials.gov. It is like getting a card for a second library.

- We keep a copy of **161,149 trials** inside the app. So the page does not have to phone the registry every time. It is fast.
- Each medicine in the **In trials** tab now shows up to three of its trials, newest first. Each row has the trial number, the phase, what is happening now, the end year, and if the medicine was the one tested.
- If we found no trial details, the card says so in a grey line. It does not pretend.
- Matching a trial to a medicine uses the **exact name only**. If a name could mean two medicines, we match nothing. Wrong is worse than missing.
- Medicines found only on ClinicalTrials.gov get their own box.
- Both folded trial boxes are sorted newest first. Papa asked for that from his phone.

### How old is this medicine?
Every approved card now says **"First approved: 2012 (US)"** with a link. The list starts with the newest approval. One tap changes it to A to Z. A doctor asked us to show newer medicines first, so we did. Newer does not mean better, and the page says that too.

### Every correction gets a number
We change the database's list by hand when an official label says it is wrong. Now there is a public page, [/corrections](https://moonlightclues.com/corrections), that shows every one.

- There are **287** so far. Each has a number that never changes, from C-001 to C-287.
- Each shows the label we read.
- 18 of them also say which report they came from, like "From report E36". We only wrote a report number when our own records proved it. We did not guess.

### Smaller things that matter
- The page address now remembers the disease and the tab. The Back button works. A shared link shows the disease name in its preview.
- Long medicine names can no longer push the page sideways on a phone.
- A salt form and its parent medicine are one card.
- The guide got a picture of a trial row, and it now names both sources.
- The footer shows which build is live, so we can check that the site matches the code.

## Day 15 (Friday night and Saturday 28 November): 5 merges

### Recruiting now
This is a new dark panel at the top of the In trials tab. It has a gold dot, the words **Recruiting now**, and a big gold number.

- You pick a country. The number, the sentence and the list change.
- It opens on the United States. Moonlight does not know where you are, and it does not try to find out.
- Each trial links to its sites and contacts on the registry. We do not store anyone's phone number.
- Every trial is shown the same way. Nobody can pay to be first.
- It says "Not every trial is listed. This is not advice to join one."
- In our file, **14,527** trials are recruiting, in **146** countries.
- If the trial data gets older than 14 days, the panel hides itself. Old news about a trial is worse than no news.

It took five tickets: the data (R1), the API (R2), the panel (R3), the font (R5) and the polish (R4).

### The font we never shipped
Our headings use a font called Space Grotesk. A test found that the site never sent the font to anyone. You only saw it if your phone already had it. Most phones do not. Now the font file comes with the site. It is 22 KB, about the size of a small photo.

### Two studies
- We studied India's drug regulator and decided **not** to build for India. Moonlight is for the United States and Europe.
- We studied Europe's trial register. Four out of five of its recruiting trials are already on ClinicalTrials.gov. So a signpost comes first, not a big build. I have to decide if a second register is allowed.

## News from Open Targets
I reported wrong records to Open Targets earlier. Their team wrote back. In their next release they remove **486** approvals, fix **286** links and remove about **980** entries that the labels did not support. They asked us to keep sending reports. A small team can make a big public database better.

## What went wrong
- The pitch decks got too complicated. Papa threw them out.
- Two tickets had mistakes in them. The agents building them stopped and asked instead of guessing. That is the right thing to do.
- One build agent never saw the design, so we had to send it the exact sizes and colours.
- A poster line said "every trial". That was too big a claim. It now says "trials".

## Merge log
| Day | Pull requests merged |
|---|---|
| Thu 26 Nov | 110, 111, 112, 113, 114, 115, 120, 121, 122, 123, 124, 125, 126, 127, 128, 129, 130, 131, 132, 133 |
| Fri 27 Nov | 134, 135, 137, 138, 139, 140, 141, 142, 144, 145, 146, 148, 149, 150, 151, 152, 153, 154, 155, 156, 157, 158, 159, 160 |
| Fri night and Sat 28 Nov | 161, 162, 163, 164, 165 |

Closed without merging: 116, 117, 118, 119, 136, 143, 147.

## What is next
- Refresh the trial data by hand on 1 December.
- Then move the trial file out of the code, so it refreshes by itself every week.
- Read and sign the Day 15 words.
- Post my reply to Open Targets.

*Moonlight is for learning and research exploration, not medical advice. Never start, stop or change any medicine without a doctor.*
