---
category: moonlight
date: 2026-12-08
title: "Moonlight Build Days 23-25 - AI Assistants Can Now Read Moonlight"
---

[Moonlight](https://moonlightclues.com) is an open-source explorer of diseases, medicines and proteins, built from public research data. I lead the product and the tech. Papa runs the sprint. MAIN is the planning window that writes the tickets and checks every pull request before it merges.

## The short version

Three days, 54 merges, and four things I am proud of:

1. **AI assistants can now read Moonlight.** Our MCP server is live at `mcp.moonlightclues.com/mcp` and listed in the MCP registry.
2. **Moonlight's pages are now a dataset on Zenodo**, with its own DOI: [10.5281/zenodo.24960362](https://doi.org/10.5281/zenodo.24960362).
3. **Protein pages have a 3D view** you can turn with your finger.
4. **Moonlight moved to Open Targets 26.12.**

## A new rule for this blog

Until now I signed a decision sheet every other day. That was a lot of paper for a small team. From this post on, the sheets are retired. This blog is the record. Papa and I read each post aloud. It lists every merge and every new sentence that went on the site. Publishing it here, on my own page, is how I sign off on all of it.

## Day 23 (Sunday 6 December): 14 merges

- **Printing.** Every kind of page now prints cleanly, with the Moonlight name at the top and the safety line in black (313, 316, 318, 320, 326, 334).
- **Plain medicine names.** "Tacrolimus Anhydrous" is now just "Tacrolimus" (317).
- **Honest about odd targets.** When a medicine acts on a protein that is not human, the page says whose protein it is (323).
- **Nothing you type leaves Moonlight** through the old search path (322).
- **First steps for AI assistants.** A plain `llms.txt` file (314), a data address for each page (315), and a counter for assistant calls that never keeps the words asked (325).
- **Faster checks.** Our tests now run in four parts at once (319).
- Protein page buttons match the medicine page on phones (321).

## Day 24 (Monday 7 December): 28 merges

### Open Targets 26.12

Moonlight now reads Open Targets release 26.12 (324, 346). Open Targets retired many disease ids in this release, so 8,878 old ids now lead to their new page instead of a dead end (351). Thank you to everyone at Open Targets for a huge release. Moonlight is an independent project. It is not affiliated with or endorsed by the sources it uses.

### The protein in 3D

This was the most satisfying thing we built all week. On a protein page you tap **View in 3D** and the protein's predicted shape appears. You can drag to turn it and pinch to zoom (340, 347). The colours show how sure AlphaFold is about each part.

Two rules we kept:

- The page loads nothing from outside until you tap. The shape then comes from AlphaFold DB (EMBL-EBI), and the line under the button says so. This changes my 15 November rule that the page loads nothing from outside, and I accept that change.
- The button first said "See the shape in 3D". Papa said it felt like a science fair. It now says "View in 3D".

![A protein's predicted shape in 3D on a Moonlight protein page]({{ '/assets/images/build-23-25/protein-3d.png' | relative_url }})

*The APP protein in 3D. The colours show how sure AlphaFold is about each part.*

<video controls playsinline width="100%" src="{{ '/assets/video/moonlight-protein-3d.mp4' | relative_url }}"></video>

*Our short film about the 3D view: what a protein is, and how to turn one with your finger.*

### Search

- One search box, and it never lands on an empty page (343).
- Medicines are found by the names people use, such as brand names (339). Short words must start a word, so "MS" no longer matches the end of another word (357).
- Five more everyday words open the right page: sugar, cholesterol, blood pressure, BP and insulin (358).
- Processes, traits and broad labels such as "Memory" keep their page but are no longer listed as diseases. In search they carry a small tag: Process, Trait or Label (344, 350, 355). A page that has approved medicines, such as menopause, stays listed.

![Searching for "sugar" puts Diabetes mellitus first]({{ '/assets/images/build-23-25/search-sugar.png' | relative_url }})

*Type "sugar" and Diabetes mellitus comes first.*

### Small things

- The chemical codes (SMILES and InChIKey) sit under each molecule drawing (328).
- "Hereditary ATTR amyloidosis" shows under that name everywhere (348, 349).
- Footer links sit in one tidy group (352).
- Pages as full data for assistants (335), search as data (330, 359), the Add page and the Privacy page (327, 342), the MCP's own service, its uptime check and its weekly counts (329, 337, 341). All switched off until the server was ready.
- Papa and I published a study of 19 coding models on two real Moonlight jobs (353, 354, 356). It is in the `research` folder of the repository.

## Day 25 (Tuesday 8 December): 12 merges

### The dataset on Zenodo

Every disease, medicine and protein page is now in one archive of 13 files: **Moonlight pages as data, built on Open Targets 26.12**, DOI [10.5281/zenodo.24960362](https://doi.org/10.5281/zenodo.24960362), under CC BY-SA 3.0 (360, 362).

What I liked most: a second set of agents rebuilt the whole archive from the same commit without looking at the first build, and every file matched exactly. Where a source's terms do not let us pass its links on, we kept the row and removed the link, and the file says so. Label text is not in the archive.

![The Moonlight dataset's page on Zenodo]({{ '/assets/images/build-23-25/zenodo-record.png' | relative_url }})

*The dataset's page on Zenodo.*

### The MCP server

MCP is a way for an AI assistant to use a tool. Ours gives an assistant five tools: search, one disease page, one medicine page, one protein page, and the list of corrections we made by hand (338, 361). Every answer carries the safety line and its sources.

Building it was an extraordinary experience. We typed more commands into Git Bash and the cloud console in one day than in the whole project before. Mama typed each command in Cloud Shell, one at a time, and sent a photo. Moonlight Product, our job-runner bot, checked each photo before the next command. In order:

1. Give the server its own name, `mcp.moonlightclues.com`, with its own certificate, without touching the main site's certificate.
2. Tell the server how many front doors sit in front of it, so it can tell callers apart.
3. Close the server's raw Google address, so everyone comes through our name.
4. Test the rate limit with 200 quick calls. Each caller gets 60 calls a minute. A fake address in the header does not get round it.
5. Open it to the public.
6. From the laptop, in Git Bash, sign in to the MCP registry with our key and publish.

Before strangers used it, an assistant answered 30 test questions through the server and Papa read the answers. In two of them the assistant said it had read a whole list when it had read the first part. So now every list says "shown 200 of 263" and tells the assistant to read on before it gives a total (367).

To add Moonlight to your assistant, go to [moonlightclues.com/add](https://moonlightclues.com/add).

![The Add page, with the MCP address and the steps for each assistant]({{ '/assets/images/build-23-25/add-page.png' | relative_url }})

*The Add page: copy the address, pick your assistant, follow the steps.*

![The card we share: Ask your AI assistant to read Moonlight]({{ '/assets/images/moonlight-mcp-card.jpg' | relative_url }})

*Connections worth reading about, never treatments.*

### The footer

The footer on every page now ends "Paper & Dataset", and a new line says "For AI Assistants: MCP Server." (366, 368).

![The new footer on a phone]({{ '/assets/images/build-23-25/footer.png' | relative_url }})

On phones the email now sits close under "Contact". The links on the Add page were tidied the same way, and its counting sentence now uses the Privacy page's own words (369).

## What went wrong

- **The server went live 73 minutes late.** Moonlight Product went quiet for two hours in the morning. Then the rate-limit test was pointed at a page that is never rate-limited, so it could not fail or pass. Then the fixed test opened a stream and hung. Third time it worked.
- **A documents-only merge broke a test.** Our checks skip the full test run for documents, and one test was reading that document (363, fixed by 365).
- **Two links took all morning.** MAIN approved screenshots of an old home page that is switched off, so the new links would not have shown on the real one. Papa was not happy, and he was right. The home page was left alone and the links went in the footer.
- **The footer took three rounds of checks.** About 46 test files each check the footer in their own way. A ticket is now running so that a footer change touches one place.

## What I am signing off on

New words that went live in these three days:

- The chemical codes block under the molecule drawing.
- The display name "Hereditary ATTR amyloidosis".
- The line on pages that are not diseases, and the tags Process, Trait and Label.
- Brand names and class words that find a medicine; the everyday words sugar, cholesterol, blood pressure, BP (opens Hypertensive disorder) and insulin (opens Insulin Human).
- "View in 3D", the line under it, and the words of the 3D view.
- Every word the MCP server says: its instructions, the five tool descriptions, the six example prompts, its page, and the "shown N of TOTAL" and "cut short" lines.
- The registry listing: Moonlight, version 1.0.0, "Look up a disease, medicine or protein on Moonlight: what's approved, in trials, and new clues." I approved this on 8 December.
- The Add page, with my two edits, and the Privacy page's sentence: "Each call an assistant makes through the MCP address is counted with one line: which tool was used, a two-letter country code, whether it worked, how long it took, and the day. We never record the words asked, your address or any account."
- The footer words "Paper & Dataset" and "For AI Assistants: MCP Server."
- The Zenodo archive's README, and my name as first author.

Decisions made in these three days:

- Open the MCP server to the public before the agent review finished (Papa).
- Publish the Zenodo archive with every row kept and some source links removed (Papa).
- Leave the home page as it is; new links go in the footer (Papa).
- A 3D view may load a protein's shape from AlphaFold DB, and only after a tap (me).
- Pages that are not diseases stay at their address but are unlisted (Papa).

Left open on purpose: the saved label texts and the batch outputs that sit in the repository. Papa will decide later.

## Merge log

54 merges, numbers 313 to 369. Not merged: 332, 333 (a draft, still open), 336 (folded into 331).

### Sunday 6 December

| No. | What it did |
| --- | --- |
| 315 | Data address for each page |
| 313 | Wordmark on disease printouts |
| 314 | Plain llms.txt for assistants |
| 316 | Print header in black |
| 318 | White header band in print |
| 319 | Tests run in four parts |
| 317 | Medicine names without water-form words |
| 321 | Protein buttons match on phones |
| 323 | Names non-human targets plainly |
| 320 | Clean printing on every page |
| 322 | Old search path keeps typing private |
| 326 | Print leftovers tidied |
| 325 | Counts assistant calls, no words |
| 334 | More print leftovers fixed |

### Monday 7 December

| No. | What it did |
| --- | --- |
| 327 | Agents page and registry file |
| 337 | Uptime check for the MCP |
| 342 | Add page and Privacy page |
| 346 | Path prepared for 26.12 |
| 341 | Weekly counts of MCP use |
| 329 | The MCP's own service |
| 345 | Honest partial lists in print |
| 340 | 3D protein shape on tap |
| 330 | Search results as data |
| 347 | Button says "View in 3D" |
| 324 | Move to Open Targets 26.12 |
| 328 | Chemical codes under molecule drawings |
| 348 | Display name for ATTR amyloidosis |
| 344 | Unlist processes, traits and labels |
| 349 | Display names on every page |
| 343 | One search, no empty page |
| 350 | Diseases come first in search |
| 351 | Old disease ids redirect |
| 353 | Coding-model study published |
| 354 | Study fixes after review |
| 355 | Every GO id is a process |
| 339 | Medicines found by everyday names |
| 356 | Study gains a value table |
| 352 | Footer links in one group |
| 335 | Pages as full data |
| 357 | Short words must start words |
| 358 | Five more everyday words |
| 359 | Search data follows search page |

### Tuesday 8 December

| No. | What it did |
| --- | --- |
| 338 | The MCP server, five tools |
| 361 | MCP made fit for service |
| 360 | Zenodo export script and scan |
| 362 | Zenodo archive, final variant |
| 363 | Setup notes match what ran |
| 364 | Rate-limit tests, two front doors |
| 365 | Setup-notes test repaired |
| 331 | Agent review harness |
| 366 | Registry text, version 1.0.0, privacy sentence |
| 368 | Footer: Paper & Dataset, MCP Server |
| 367 | Lists say how much shown |
| 369 | Add page links tidied |

## What is next

- Smaller first answers from the MCP server, so an assistant can ask for a short summary. A fellow builder suggested this. Thank you.
- One shared footer check, so a footer change takes one round.
- A clean-up of the repository.

*Moonlight is for learning and research exploration. It is not medical advice. Never start, stop or change any medicine without a doctor.*
