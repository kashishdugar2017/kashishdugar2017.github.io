---
category: moonlight
date: 2026-12-17
title: "Moonlight 2.0: The last build post"
---

*Moonlight 2.0 is built, and the build is frozen. This post covers every change since the last one, which ended at pull request 504 on Monday. It is also the last post in this series, and I will explain why near the end.*

As always: Moonlight is for learning and research exploration, not medical advice. Never start, stop or change any medicine without a doctor.

![The Moonlight home page at night](/assets/images/moonlight-2-0-home-night.png)

## What Moonlight 2.0 is

Moonlight went live on 15 November. Thirty-two days later, this is what it holds.

**A page for every listed disease, medicine and protein.** There are 3,114 disease pages, 2,820 medicine pages and 998 protein pages. Each card names its source.

**Disease pages** show three things, kept apart on purpose:

- medicines approved for that exact disease, with medicines approved for a wider group in their own box;
- medicines in trials, and the trials recruiting now, by country;
- new clues: approved medicines that act on a protein linked to the disease. These are research leads to read about. They are never treatments.

**Medicine pages** show what a medicine is approved for, what it is being tried for, the proteins it acts on, a drawing of the molecule, and the boxed warning when the US label carries one.

**Protein pages** show what the protein does, the diseases and medicines linked to it, and its predicted shape, which you can turn in 3D.

**For scientists.** This is the new part in 2.0. A protein page now has a box with the protein's ids and size, structures measured in a lab, and its binding sites. Tap a binding site and the 3D view moves to it and shows it in gold.

![ERBB2 with a binding site shown in gold](/assets/images/moonlight-2-0-erbb2-gold.png)

**Trials recruiting now.** One page lists recruiting trials by disease and country. There were 27,136 recruiting trials in the file this week. The file now refreshes itself every week.

**Expanded access.** Some companies let a person use a medicine outside a trial. Moonlight lists 161 of these records. Each one was read by hand, and the page says plainly what a record does not mean.

**Departments.** Disease pages are grouped into 16 hospital departments, for doctors who think by specialty.

**Corrections.** Every change we make by hand is on a public Corrections page, with its reason.

**Moonlight in an AI chat.** An AI assistant can read the same pages through Moonlight's MCP server, cite the same sources, and check one claim against a page before it says it. Answers can show as small cards in the chat.

**The data, to keep.** All of it is published as a dataset with a DOI. Version 2 goes out with this release.

Moonlight reads from eight sources: Open Targets, ChEMBL, ClinicalTrials.gov, UniProt, the Protein Data Bank, AlphaFold DB, HGNC, and regulators' labels read by hand. The Guide page lists them with their licences.

![The For scientists box on a protein page](/assets/images/moonlight-2-0-for-scientists.png)

## The film: For scientists

This short film shows the scientist view on the ERBB2 page: one amino acid, number 845, shown in gold on the protein's shape.

<video controls preload="metadata" width="100%" src="/assets/images/moonlight-2-0-for-scientists-film.mp4"></video>

## Since the last post: 66 changes in four days

### Moonlight inside your chat

- #507 A shared frame for cards
- #509 Disease card in chat
- #510 Medicine card in chat
- #511 Trials card in chat
- #512 Claim check card in chat
- #513 Tagged addresses answer too
- #516 Signed words, polished cards
- #519 Cards render in ChatGPT
- #524 Release files for cards
- #526 All five cards rebuilt
- #528 Taller 3D view, check line
- #529 Directory images now served
- #547 Old card addresses still work
- #554 Science card in chat

### Expanded access

- #530 Expanded access list page
- #531 Boxes on disease, medicine pages
- #532 Expanded access in chat answers
- #533 Home page card, short addresses
- #537 List open to search engines
- #539 Easier to get around
- #544 "Not given in the record"
- #551 List folded and tidied
- #555 Every record read a second time

![The expanded access list](/assets/images/moonlight-2-0-expanded-access.png)

### For scientists

- #522 TP53's shape pinned
- #540 What the data holds
- #542 UniProt's facts, pinned file
- #545 Protein facts in the repo
- #548 Protein facts in chat
- #549 The "For scientists" box
- #550 Two new sources listed
- #556 Binding sites shown on the shape
- #559 The switch recorded as on

### Disease, medicine and protein pages

- #508 Hand notes stay on cards
- #527 Proteins that work together
- #536 New Diseases, Medicines, Proteins indexes
- #541 Medicine and protein page fixes
- #543 Departments join the indexes
- #546 One shared style everywhere
- #552 Medicine page, new look
- #553 Protein page, new look
- #558 Symptom terms out of lists
- #560 Audit fixes: medicine and other pages
- #561 Audit fixes: protein page, gold view
- #563 Print and tap-area fixes
- #568 Approved tile counts every row

### The home page

- #566 The home page for 2.0

### Search

- #518 Disease names in lower case
- #520 Proteins by full name, aliases
- #523 Protein other names added
- #525 Family lists stay exact
- #557 Near-miss addresses find their page
- #562 Recruiting trials in search titles

### Data and the dataset

- #534 Weekly trials refresh
- #564 Dataset version 2, the script
- #565 The trials file refreshes itself
- #567 Dataset opens with the site's line
- #571 The dataset's README counts its own numbers

### Behind the scenes

- #505 Search engine guard on proofs
- #506 Corrections table words wrap
- #514 Weekly alerts job note
- #515 Old pin tests retired
- #517 Last old pins retired
- #535 One crawler blocked, limits ready
- #538 New words wait for sign-off
- #569 Every word signed, and the build frozen
- #570 The visitor limit and memory settings written down

## What went wrong

A build post should say this part too.

- **Symptoms were listed as diseases.** Protein and medicine pages listed terms like "Confusion" as if they were diseases. We took 55,080 such rows out of those lists and kept 34 terms by hand.
- **The gold was too small to see.** The first version of "Show on the shape" drew the binding site as a speck. An audit caught it. Now the view moves in and the site fills about a third of the box.
- **A tile said "0 Approved" above two rows.** The number and the list under it disagreed. Now the tile counts every row in its tab.
- **The trials refresher had been failing quietly.** Four weekly runs in a row built the new file and then could not hand it over, because of one setting. A person had been finishing the job by hand. It runs by itself now.
- **A printed page left rows out.** The printed protein page showed a heading with nothing under it. It prints the rows now.

Two audits of the whole site found 30 faults before 2.0. Every one was fixed or ruled on, and a last check passed all eight of its items.

## Why this is the last post

Moonlight is becoming a company. From here, new building happens inside it, so there will be no more build posts.

What is already open stays open. The code up to 2.0 is public under the MIT licence, and the dataset is public under CC BY-SA. The public site keeps running on the public code. It gets corrections every month, new Open Targets data every quarter, the trials refresh every week, and a safety fix whenever one is needed.

## The end of a build

Moonlight is the first big project of my life.

It started as a question: if a medicine is already approved for one disease, what else might be worth reading about? In thirty-two days it became a page for thousands of diseases, medicines and proteins, checked against the labels regulators publish, with every hand change listed in the open. Along the way I reported records to Open Targets that looked wrong, and several were corrected in their 26.12 release.

Thank you to Sidha, who designed every page, and to Shreshth, who ran every sprint. Thank you to the doctors who read pages and told us what was wrong, and to everyone at Open Targets, ChEMBL, UniProt, the Protein Data Bank, AlphaFold, HGNC and ClinicalTrials.gov, whose open data this is built on. We borrowed their light.

This week Moonlight's dataset was listed in the Dataset Catalog of the US National Library of Medicine. I did not know, when I started, that this was a place something of mine could be. It is an incredible feeling to end the build there.

![Moonlight's dataset in the NLM Dataset Catalog](/assets/images/moonlight-2-0-nlm-catalog.png)

Moonlight 2.0 is at moonlightclues.com.
