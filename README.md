# Overload

A bodybuilding app for coaches, their clients, and people training on their own.

## What's here

- `mockup/index.html`: clickable HTML mockup of the app (v10). Open it in a browser. It's a single file with no build step.

The mockup covers all three user types:

- **Coach:** manages clients, check-ins, messaging and call scheduling, with optional AI suggestions.
- **Client:** has a coach and follows the coach's program and nutrition.
- **User:** trains alone, either with the paid AI coach ($9.99/month) or by building a program for free.

Training follows the coaching playbook: 4–10 reps at RIR 0–1, weak points trained first with extra sets, +10% load after 10 reps on the first working set, and no deloads.

All people and numbers in the mockup are made-up sample data.

## Hosting

- **GitHub Pages:** https://liamcraiglifts.github.io/Bodybuilding-App/
- **Render:** `render.yaml` sets this repo up as a Render static site. In Render, choose **New → Blueprint**, pick this repo, and click **Apply**. Every push to `main` redeploys.
