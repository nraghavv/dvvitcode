# dvvit

**Don't claim it. Prove it.**

dvvit is a proof-of-work network for student builders. Startups post real problems as *dares*, builders ship solutions, and the engineer named on each dare scores and signs the build. Every signed build gets a numbered proof that anyone can check on the verify page.

## What's in this repo

This is the clickable prototype: one self-contained `index.html` (no build step).

- **Homepage** – hero with a live proof that signs itself, how it works, features, verify, comparison, roadmap, FAQ
- **Feed** – ship logs, Respect, Ask how, and a "why you're seeing this" line on every post
- **Drops** – weekly dares with a countdown, plus always-open dares
- **Profile** – proof-of-work profile with a year-long shipping grid and proven vs self-reported skills
- **Verify** – look up any serial and see who signed it, when, and how it scored
- **Console** – super admin, admin and reviewer views, including drawing a signature to verify a build

All startups, people, serials and links are sample data. State is kept in the browser's localStorage.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy

Static site. On Vercel, import this repo with the framework preset set to **Other**; no build command is needed.
