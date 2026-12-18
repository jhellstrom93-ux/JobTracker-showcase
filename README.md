# Job Tracker

**A local app for tracking job applications, with an AI matcher that ranks job ads against your CV.**

🔒 **Source code:** kept in a [private repository](https://github.com/jhellstrom93-ux/JobTracker). Access is
available on request; contact me through my GitHub profile.

![The board view: applications as cards in Wishlist, Applied, Interviewing, Offer and Closed columns, with status
counts and a "Needs your attention" panel above](screenshots/board.png)

*All screenshots use made-up demo data.*

## What it does

Job Tracker keeps a job search in one place. It runs on your own computer: a small Java server serves a browser
UI on `localhost`, and every change is saved straight to a CSV file.

1. **Track every application** from wishlist to offer: company, role, location, dates, contact, link and notes.
2. **See what needs doing.** Follow-ups that are due and applications that have gone quiet for two weeks show up
   at the top, each with one-click actions (*Done*, *+1 week*, *No response*).
3. **Find the next job to apply for.** The AI matcher fetches ads from Arbetsförmedlingen (the Swedish Public
   Employment Service), ranks them by how well they fit your CV, explains each match, and adds the good ones to
   your wishlist.

![The company view in dark mode: every role at the same company grouped into one card with a status
summary](screenshots/companies.png)

## Highlights

- **Three views of the same data.** A drag-and-drop **board** by status, a **by company** view that groups every
  role at one employer, and a flat **list**.
- **Filters that combine.** Filter by status, by the month you applied (for example *only December*) and by free
  text search, all at once. The counts at the top follow the filter.
- **Local AI, no cloud.** Ranking and explanations run on local models through [Ollama](https://ollama.com), so
  the CV never leaves the machine and there are no API costs. It runs on a 6 GB graphics card.
- **Measured, not guessed.** A built-in evaluation compares the AI ranking with a keyword baseline and a random
  order on hand-labelled ads (results below).
- **Zero dependencies.** Plain Java 17+ and vanilla HTML, CSS and JavaScript: no frameworks, no build tool, no
  libraries. JSON is parsed with a small hand-written reader and HTTP uses the JDK's built-in client and server.
- **Keyboard-friendly.** `N` adds an application, `/` searches, `1`–`4` switch views, `Ctrl+Enter` saves.
- **Light and dark themes** that follow the system or can be set by hand.
- **Your data stays private.** The data folder (applications, CV, ads, labels) is git-ignored by design.

![The list view filtered to applications sent in December 2026](screenshots/month.png)

## AI job matcher

Finding the right ads among hundreds is the slow part of a job search. The matcher does it in four steps:

1. **Fetch** ads from Arbetsförmedlingen's open [JobSearch API](https://jobsearch.api.jobtechdev.se) (free, no API
   key). Ads are stored by id, so the same ad is never stored twice.
2. **Rank.** An embedding model (EmbeddingGemma) turns the CV and each ad into vectors. The score is the cosine
   similarity between them. Vectors are cached with a hash of their source text, so only new or changed ads are
   embedded again: the first run took 9.5 s for 20 ads, a cached ranking about 20 ms.
3. **Explain.** *Why?* asks a local chat model for a verdict in a fixed JSON schema (fit, summary, what matches,
   what's missing), using only facts from the CV and the ad.
4. **Measure.** You label ads blind (scores hidden, order shuffled), and the app scores three rankings of the same
   ads against your answers.

### Results

200 ads fetched for the search "utvecklare" (developer); **116 labelled by hand, 41 of which fit.**

| Ranking | Precision@10 | Recall@10 | MRR |
|---|---|---|---|
| **AI (embeddings)** | **100%** | **24%** | **1.00** |
| Keywords | 50% | 12% | 1.00 |
| Random (expected) | 35% | 9% | 0.57 |

- **Every ad in the AI's top 10 fits.** Keyword matching gets 5 of 10 and a random order about 3.5.
- **24% recall@10 is the ceiling here:** 41 ads fit, but the top 10 only has 10 places.
- **It holds further down:** 16 of the AI's top 20 fit (80%).

**What it gets wrong:** it sometimes mixes up Java and .NET backend roles, and it can't see preferences that
aren't written in the CV (an early-career test role that did fit was ranked 110th of 116). This is one person,
one CV and one batch of ads, so it shows the approach works for this search rather than in general.

## How it works

```
Browser UI (index.html, app.css, app.js)
   │  JSON over HTTP, localhost only
   ▼
WebApp.java ── local web server and REST API
   ├── CsvStore ────────► data/applications.csv
   ├── JobTechClient ───► Arbetsförmedlingen JobSearch API      job ads
   ├── Matcher ─────────► Ollama: embeddinggemma                CV + ads → vectors → cosine similarity
   │      └── VectorStore (cache)
   ├── Explainer ───────► Ollama: gemma4:e2b                    "Why?" as structured JSON
   └── Evaluator                                                precision@10, recall@10, MRR vs baselines
```

The REST API is small: `GET/POST /api/applications` and `PUT/DELETE /api/applications/{id}` for the tracker, plus
endpoints to fetch ads, rank them, explain a match, save labels and run the evaluation.

## Tech stack

| Area | Tools |
|---|---|
| Back end | Java 17+, JDK `HttpServer` and `HttpClient`, no third-party libraries |
| Front end | HTML, CSS (custom properties for theming), vanilla JavaScript |
| Storage | CSV for applications and labels, JSON for ads and the vector cache |
| AI | Ollama running EmbeddingGemma (embeddings) and Gemma (explanations), fully local |
| Data source | Arbetsförmedlingen / JobTech JobSearch API (open data) |

About 2,600 lines of Java and 1,900 lines of HTML, CSS and JavaScript. A classic Swing desktop window is still
included as an alternative to the browser UI.

---

*This repository is a public showcase. The application code itself is private.*
