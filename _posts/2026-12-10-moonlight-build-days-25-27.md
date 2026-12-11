---
layout: post
category: moonlight
title: "Moonlight Build Days 25-27 - Clinical Trials Get Their Own Page"
date: 2026-12-10
---

*I lead product and tech on Moonlight. Papa runs the sprint with me, and AI agents write the code. A planning window writes the tickets and checks every pull request before anything is merged.*

## The short version

1. **Clinical trials have their own page.** Go to moonlightclues.com/trials, type a disease and see the trials that are recruiting, and in which countries. One tap takes you to the trial's record on ClinicalTrials.gov.
2. **AI assistants can find trials too.** Moonlight's MCP server has a sixth tool, `moonlight_find_trials`.
3. **Every medicine page now starts with one plain line.** It says what the medicine is approved for and how many trials it is in.
4. **Pages tell you what changed.** When a list moves between Open Targets releases, or when we correct something by hand, a box on the page says so.

This post covers 46 merges, numbers 370 to 416. Number 374 was never merged.

## Day 25, the evening (Tuesday 8 December): 6 merges

After the last post went up, we kept going.

- **The crawlers.** Some AI companies' crawlers were taking most of our traffic to train their models. Papa's view: no free labour for anybody. Four training crawlers now get a 403 ("forbidden") and nothing else. Search engines and AI search assistants are still welcome.
- **Google.** The sitemaps now list only pages Google may show, and the A to Z letters link only to letters that exist.
- **The MCP server's lists** now stop at 25 unless you ask for more, and the tools give example calls.

## Day 26 (Wednesday 9 December): 19 merges

### Share
Every disease, medicine and protein page now has a Share button next to "Print this page". Protein pages got the same row of buttons at the bottom.

### Pages that open on trials
When no medicine is listed as approved for a disease, the page now opens on the In trials tab, with one line saying why.

### Correcting the sources
Some "Source record" links pointed to pages that no longer exist, so we swapped them for working ones: 31 rows, in five small batches. We also checked all 764 links to the European Medicines Agency, and none were dead.

### More crawlers
Three more heavy crawlers were blocked. On 9 December they made more than half of all requests to Moonlight. Since then the site has had no server errors at all.

### Gone means gone
760 old addresses that never had a page now answer 410 ("gone for good"), so search engines stop asking for them.

### Labels
We checked medicine notes against the official drug labels. The fluoxetine note now follows its label on every page where it appears.

## Day 27 (Thursday 10 December): 21 merges

### The trials page
This was Papa's own build. On the homepage there is a new card under Proteins: "Clinical trials · [count] recruiting · by disease and country". It leads to the trials page.

![The trials page on a phone](/assets/images/moonlight-2026-12-10-trials-landing-phone.png)
*The trials page on a phone.*

The page asks one question: "Which clinical trials are recruiting for your disease?" You search, see the trials and narrow them by country. Short addresses such as /clinicaltrials lead to the same page. The page has no sponsored listings, and it says so.

![The homepage card for clinical trials](/assets/images/moonlight-2026-12-10-home-trials-card.png)
*The new card on the homepage.*

### What changed
The box near the bottom of each page lists recent changes. Its "All changes" link opens a page with every change for that disease or medicine. Two lines come first, so nobody reads a change as news:

- "These are changes in Open Targets' lists and in Moonlight's own corrections, not news of new approvals."
- "A medicine no longer listed here has not necessarily lost an approval."

![The What changed box on the Alzheimer disease page](/assets/images/moonlight-2026-12-10-what-changed.png)
*The Alzheimer disease page. Four ADHD medicines were wrongly listed as approved for it. We marked them as likely mistakes in November, and the new Open Targets release removed them.*

### The first line on medicine pages
Every full medicine page now has one line under its name. Papa asked for short words without "according to Open Targets" in every line, because the sources are listed once at the bottom of the page. Some medicines are listed in the database as approved, but with no regulator record. For those, the line says "Not counted as approved here", so it matches the count box underneath.

![A medicine page's first line](/assets/images/moonlight-2026-12-10-medicine-first-line.png)
*The first line under a medicine's name.*

Very long chemical names used to run into the molecule drawing on wide screens. They now wrap.

### Hand corrections
Nine more rows were corrected by hand, and Papa read every one before it was merged. Combination medicines now carry a note on the right disease card instead of on every page: 10 cards this time, with 8 more to come.

### Titles for Google
Page titles over 60 characters now drop filler words, never the name. Google shows our pages for many rare-disease searches, but few people click. So 20 disease pages with the most views got new titles and descriptions, and we will watch whether more people click.

### The trials tool for AI assistants
`moonlight_find_trials` finds recruiting trials by disease and country, with the same links as the trials page. If you open the MCP address in a browser, it now takes you to the Add page.

### A new icon
If you add moonlightclues.com to an iPhone home screen, it now shows a glowing gold disk on navy.

![Moonlight's new icon](/assets/images/moonlight-2026-12-10-app-icon.png)
*The new icon.*

## What went wrong

- **A test that was not run.** The planning window skipped one test file, so a merge broke a test on main, and the next merge fixed it. The planning window now runs every test file near a change, not only the new ones.
- **Six tools, but only on one service.** The trials tool was switched on for the MCP server first. The Add page lives on the main site, so it still said five tools until the same switch went on there too.
- **The bots were slow** on Thursday, so Papa took over the medicine-page line himself and we finished by evening.
- **A crawl we could not identify.** One crawl of 3,112 page loads used a name that looked like ours. Our bots say it was not theirs. Now every check runs on a copy of the site on our own computer, not the live site.

## What I am signing off on

By reading this post aloud, I accept these words and decisions.

**New wording:**
- The trials page: its title "Clinical trials recruiting by disease and country", its heading and lines, the three steps, "See these on the trials page →", and the "sponsored listings" line.
- The homepage card: "Clinical trials · [count] recruiting · by disease and country" (Papa's exact words).
- The line on pages that open on In trials: "No medicine is listed as approved for this exact name in Open Targets. {t} medicines are in trials for it."
- The 410 page for addresses that are gone.
- The trials tool's words for AI assistants, including "enrolling by invitation".
- The two What changed sentences above, and "All changes".
- The medicine first lines:
  - "Listed as approved for {n} diseases, and in trials for {t} diseases."
  - "Not counted as approved here: the database lists it as approved for {n} diseases, but gives no regulator record. In trials for {t} diseases."
  - "Not listed as approved for one exact disease. In trials for {t} diseases."
  - "Not listed as approved for any disease. In trials for {t} diseases."
  - "Not listed as approved for any disease, and not in trials."
- Their search description: "{name}: not counted as approved on Moonlight; the database gives no regulator record. Source: Open Targets. Not medical advice."
- The new titles and descriptions for 20 disease pages.
- The corrections page headings.

**Decisions:**
- Papa and I keep the DIAGNOSTIC label. Imaging medicines stay in the lists, labelled.
- Papa: training crawlers stay blocked. Search engines and AI search assistants stay open.
- Papa: the plain /trials page appears in Google. Filtered lists do not.
- Papa: no revenue is switched on. We focus on getting things right and on telling people about Moonlight.
- Papa: the new icon is the glowing gold disk.

**Still open:**
- Showing a short definition on disease pages, if the data's licence allows it.
- 8 more combination-medicine notes.
- A trial link rule using a disease's other exact names.

## Merge log

### Tuesday 8 December (evening)

| No. | What it did |
|---|---|
| 370 | Tidied reports and tickets into folders |
| 371 | One place in the tests for the header and footer |
| 372 | MCP lists stop at 25 unless asked; example calls; named error codes |
| 373 | Four training crawlers get 403 |
| 375 | Search descriptions name the page; share-card tags |
| 377 | Sitemaps list only pages Google may show; letter links that exist |

### Wednesday 9 December

| No. | What it did |
|---|---|
| 376 | Share button beside Print this page |
| 378 | Long disease descriptions trimmed under 155 characters |
| 380 | MCP tests sorted so test runs stay balanced |
| 381 | MCP discovery files follow the specs |
| 382 | Fluoxetine note follows its label on every page |
| 383 | Test for the bipolar II page's two notes |
| 384 | Pages with no approved medicine open on In trials |
| 385 | Share lines up left; protein pages get the bottom button row |
| 386 | Report: trial links that other exact disease names would add |
| 387 | Report: full drug-label check |
| 388 | Three heavy crawlers blocked |
| 389 | MCP counts only real first calls |
| 390 | Source links swap, batch 1: tests |
| 391 | Source links swap, batch 2 (2 rows) |
| 392 | Source links swap, batch 3 (10 rows) |
| 393 | Source links swap, batch 4 (10 rows) |
| 394 | Source links swap, batch 5 (9 rows) |
| 395 | Report: recruiting trials by country |
| 396 | 760 retired addresses answer 410 |

### Thursday 10 December

| No. | What it did |
|---|---|
| 379 | What changed box on disease and medicine pages |
| 397 | Corrections page follows the new hand corrections |
| 398 | The trials page |
| 399 | Trials page fixes: chips, spacing |
| 400 | Short trials addresses lead to /trials |
| 401 | /trials appears in Google and the sitemap |
| 402 | Test fix for addresses that are gone |
| 403 | Nine hand corrections |
| 404 | Readable trial links in the MCP tool |
| 405 | MCP trials tool for AI assistants |
| 406 | Faster, cleaner tests |
| 407 | Combination notes on the right disease card (10) |
| 408 | Report: rows to review by type |
| 409 | Long page titles drop filler words |
| 410 | All changes opens a readable page |
| 411 | The MCP address in a browser goes to the Add page |
| 412 | Links inside the site use clean addresses |
| 413 | Medicine pages get a first line; long names wrap |
| 414 | New home-screen icon; Glama file in the repo |
| 415 | New titles for 20 disease pages |
| 416 | Glama ownership file on the site |

## What is next

- See whether the 20 new titles get more clicks.
- Check whether short definitions can go on disease pages.
- Tell more people about the trials page.

*Moonlight is for learning and research. It is not medical advice. Never start, stop or change any medicine without a doctor.*
