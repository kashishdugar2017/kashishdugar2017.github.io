---
category: moonlight
date: 2026-12-14
title: "Moonlight Build Days 27-31 - Doctor View, Weekly Alerts and a New Home Page"
---

*I'm Kashish. I lead product and tech on Moonlight. Papa runs the sprint, and AI agents write the code.*

## The short version

1. **Doctor View is live.** Moonlight now has 16 department pages, such as [/cardiology](https://moonlightclues.com/cardiology) and [/nephrology-urology](https://moonlightclues.com/nephrology-urology). Each lists that department's diseases with their approved medicines and trials.
2. **Weekly alerts.** A doctor can leave an email address on a department page and get one email a week with what is new in that department. The first one goes out on Monday 21 December.
3. **A new home page.** It opens with a real example, breast cancer, and a protein you can turn in 3D.
4. **A big clean-up of the Approved lists.** A second read of the medicine labels led to 147 new rows on the corrections page, and we cut nine wrong steps out of the disease tree.
5. **Ten tools for AI assistants.** Moonlight's MCP server grew from a few tools to ten, and it now deploys with every merge.

This post covers Thursday evening, 10 December, to Monday afternoon, 14 December: 86 merges.

![The new Moonlight home page](/assets/images/moonlight-2026-12-14-home-desktop.png)

*The new home page, with breast cancer as the example.*

## Day 27, the evening (Thursday 10 December): 8 merges

The trials page from the morning got its first repairs. When a correction removes a wrong approval, the real trials for that medicine now stay on the page. Before, they disappeared with it.

Protein pages now show each protein's UniProt id. The MCP server got a status tool, so an assistant can ask which copy of the data it is reading.

## Day 28 (Friday 11 December): 28 merges

### More trials for rare diseases

Rare diseases often go by several names, and trials use any of them. Moonlight now links a trial to a rare disease through its exact other names. Later in the week, 107 more trial cards were checked by hand and put back on their pages.

### The narrower box

Some labels approve a medicine for one form of a disease, not the whole disease. Those cards now sit in their own box, "Approved for a narrower disease", and each card names the narrower form from its label.

![The narrower box on the myocarditis page](/assets/images/moonlight-2026-12-14-narrower-box.png)

*The narrower box on the myocarditis page. Each card names the form its label is for.*

### Who wrote the description

Each disease description now says where it came from. The Guide's Sources list gained Orphanet and the NCI Thesaurus, and the list is the same everywhere it appears.

### Check one claim

A new tool, check claim, takes one medicine and one disease and says what Moonlight's pages show for that pair: approved, in trials, a new clue, or nothing. It is meant for assistants that want to check a sentence before they say it.

![The ten tools on the Add page](/assets/images/moonlight-2026-12-14-add-tools.png)

*The ten tools, as listed on the Add page.*

### The protein shape, inside the chat

The protein shape can now open inside an AI chat and be turned there. Assistants that cannot show it get a still picture.

## Day 29 (Saturday 12 December): 13 merges

### Reading labels by hand

Two batches of hand corrections went in. Together they moved 38 wrong approvals to the corrections page and 66 cards to the narrower box, each with its label linked.

### One page for privacy and terms

Privacy and terms are now one page, with a line saying how long things are kept. The registry listing for the MCP server moved to version 1.1.0.

### The start of Doctor View

The department data went in first, with no pages: which disease belongs to which department. Papa and I checked the hand list cell by cell before he signed it.

## Day 30 (Sunday 13 December): 26 merges

### Doctor View

The department pages went live in the evening. There is an index at [/departments](https://moonlightclues.com/departments), a Departments row on the home page, and a line on the diseases page. A disease can sit in more than one department. The pages are in beta, and the lists are subject to review and change.

![The Departments page](/assets/images/moonlight-2026-12-14-departments-index.png)

*The Departments page.*

![The Cardiology page on a phone](/assets/images/moonlight-2026-12-14-cardiology-phone.png)

*Cardiology on a phone. Each column in the strip is one disease.*

A design audit the same night found a large blank gap on phones and a sideways scroll bar. Both were fixed before bedtime.

### Alerts

The sign-up form sits on each department page. You type an email address, pick departments, and confirm from your inbox. Moonlight keeps the address and the departments you chose, and nothing else. Sign-ups that are never confirmed are deleted by a daily clean-up.

![The weekly alert sign-up form](/assets/images/moonlight-2026-12-14-alerts-form.png)

*The sign-up form at the foot of the Cardiology page.*

### Deuterated medicines

A deuterated medicine is a known medicine with some hydrogen atoms swapped for a heavier kind. The database folded these into their parent medicine. The four approved ones now have their own pages.

### A second read of every Approved card

We asked an AI model to read more than 13,000 Approved cards against their official labels and flag the ones that did not match. It decides nothing. Its strongest flags were then read by hand, label by label, and those became the next day's corrections.

### Descriptions for search engines

Disease pages got plain, action-first descriptions for search results, in place of counts and source names.

## Day 31 (Monday 14 December): 11 merges so far

### The new home page

The home page now shows a worked example before it asks you to search: breast cancer, with 45 approved medicines, 672 in trials and 27 new clues. A "View in 3D" button loads a protein you can turn. The 3D part loads when you tap, so the page stays light.

![The protein opened in 3D on the home page](/assets/images/moonlight-2026-12-14-home-3d.png)

*After tapping "View in 3D". The colours show how sure AlphaFold is about each part.*

### 147 corrections, then nine cuts

The hand-read flags became 147 rows on the [corrections page](https://moonlightclues.com/corrections), C-434 to C-580. Most are approvals for a combination or kit that the database had pinned on one ingredient for the wrong disease.

The bigger find was in the disease tree. The database files some diseases under a parent they do not belong to, and medicines flowed along those steps. We cut nine of them. Psoriasis is not a kind of dermatitis. Acne is not a kind of dermatitis. Breast cancer is not grouped with thoracic cancers such as lung cancer. The cuts moved 311 cards out of a box they should not have been in. Each cut has its own row on the corrections page, under "Disease link removed".

![Rows on the corrections page](/assets/images/moonlight-2026-12-14-corrections-cut.png)

*The corrections page: the cuts, and the two notes on the asthma page.*

### Three guards

Three checks now run on every change:

- the home page files cannot change without Papa's exact words;
- every kind of page and every MCP tool is opened once with the live settings;
- every public word on the site, 1,123 of them, is on one list, and a new word fails the build until Papa signs it.

## What went wrong

- **A night with no merges.** On Sunday night the changes queued up behind each other. Several of them edit the same few files, and a test meant to protect those files blocked every later change. It took until Monday morning to clear.
- **Held work.** One builder kept finishing work and then waiting on a slow local test run before sending it. It now sends first and lets the shared tests run.
- **The privacy page showed the contact address three times.** Fixing it took three tries, because the first two broke the home page in tests. Neither reached the live site.
- **The weekly alert job failed its first run.** It was copied from the daily job, which did not need the Doctor View setting. One setting fixed it.
- **A speed-up for our tests did not work.** After three failed tries we parked it.
- **Two emails from Google** about pages it would not index. One kind is on purpose. We are checking the other.

## What got signed

Papa now signs every new public word.

**New wording**
- The Doctor View words and the 16 department names.
- The Alerts lines on the department pages, the emails and the privacy page.
- The new home page.
- "Disease link removed" and the nine lines that explain the cuts.
- Two notes on the asthma page, for medicines approved as a diagnostic test and not as a treatment.

**Decisions**
- Doctor View launches indexable, linked from the home page.
- Male-only diseases come off Obs and gynae.
- Words live before 14 December are the baseline. New ones need a signature.

**Still open**
- The lower-ranked flags from the second read.
- One more doubtful step in the disease tree.
- An update to the Zenodo dataset.

## Merge log

### Thursday 10 December, evening

| # | What it did |
|---|---|
| 417 | Build step order fixed for the What changed page |
| 418 | Example prompts on the Add page |
| 419 | Five more combination notes on cards |
| 423 | Four Source links swapped to the single medicine's label |
| 424 | Trials keep sponsor, conditions, ages and sex |
| 428 | Real trials stay when a wrong approval is removed |
| 425 | UniProt id on protein pages |
| 420 | Status tool for assistants |

### Friday 11 December

| # | What it did |
|---|---|
| 430 | Two missing UniProt ids restored |
| 421 | Shorter tool descriptions |
| 426 | Two trial gaps closed, behind a switch |
| 422 | Tool for one trial |
| 427 | Rare-disease trials linked by exact other names |
| 429 | Flaky browser tests steadied |
| 432 | Trials tool description tidied |
| 434 | Print-picture tests steadied |
| 433 | Ten correction candidates reviewed and left as they are |
| 435 | Search titles for 30 more disease pages |
| 431 | Longer first sentence on protein pages |
| 436 | Layout faults from the first design audit |
| 437 | Deploy files match the live settings |
| 438 | Two settings built into the pages |
| 440 | Three cards point to their own medicine's label |
| 441 | Rescued trial cards shown from a checked list |
| 442 | The narrower box |
| 439 | Credit for each disease description |
| 444 | Settings for the three changes above |
| 443 | Protein shape inside the AI chat |
| 446 | Counting which assistants connect |
| 445 | Add page lists every tool |
| 448 | Orphanet and the NCI Thesaurus in Sources |
| 450 | Sources list tidied everywhere |
| 449 | Check claim tool |
| 447 | Still protein picture for assistants without panels |
| 451 | Protein shape as its own tool |
| 452 | Every merge deploys the MCP server too |

### Saturday 12 December

| # | What it did |
|---|---|
| 453 | Department data for Doctor View |
| 455 | Privacy lines signed, retention line added |
| 454 | Hand corrections: 13 narrower, 7 links, 6 trials |
| 456 | Hand corrections: 38 wrong approvals, 53 narrower |
| 457 | Three MCP settings recorded |
| 459 | Registry listing, version 1.1.0 |
| 458 | Kit wording, and the batch's box words signed |
| 462 | Set-up step for a ChatGPT listing |
| 461 | One page for privacy and terms |
| 460 | Doctor View page builder |
| 463 | Read date on hand checks in check claim |
| 465 | Plain titles on every tool |
| 466 | Small tooling fix |

### Sunday 13 December

| # | What it did |
|---|---|
| 464 | Doctor View department and index pages |
| 467 | Counts and Approved list in the disease tool |
| 468 | Deploy step fix |
| 469 | Deuterated forms as their own medicines |
| 474 | First ways in to Doctor View |
| 471 | MCP server setting matched to live |
| 470 | Two trials moved to the right medicine |
| 473 | Sources in llms.txt from the Guide |
| 472 | README brought up to date |
| 477 | llms.txt gives the release and the paper's DOI |
| 475 | 107 rescued trial cards |
| 476 | Doctor View words signed |
| 478 | Four approved deuterated medicines |
| 480 | Search report |
| 481 | Department hand list signed |
| 479 | Alerts sign-up and privacy section |
| 482 | Weekly department alerts |
| 483 | Second-read tooling |
| 486 | Alerts: confirm limit, daily clean-up |
| 485 | Male-only diseases off Obs and gynae |
| 488 | Second-read pilot fixes |
| 484 | Doctor View on the home page, clean addresses, sitemap |
| 490 | Second-read ranking |
| 487 | Search descriptions for disease pages |
| 492 | Doctor View fixes for phones |
| 489 | 34 Obs and gynae rows reviewed |

### Monday 14 December

| # | What it did |
|---|---|
| 491 | Privacy contact shown once; footer link to the Add page |
| 494 | 147 wrong-approval rows |
| 497 | Blocking tests replaced |
| 495 | New home page |
| 493 | Seven card moves and notes |
| 498 | Alert jobs follow each build |
| 499 | Home page files pinned |
| 502 | Every page opened with the live settings |
| 496 | Nine cuts in the disease tree |
| 503 | Three fixes the live-settings check found |
| 504 | One list of site words |

## What is next

- **The Moonlight app inside AI assistants.** Today an assistant gets Moonlight's answers as text. Next it will show Moonlight's own panels inside the chat: a protein you can turn, a trials list you can filter, a disease page and a medicine page. The protein panel comes first.
- **A search check on every change**, so no page in the sitemap is ever missing or hidden.
- **The first weekly alert**, on Monday 21 December.

*Moonlight is for learning and research exploration, not medical advice. Never start, stop or change any medicine without a doctor.*
