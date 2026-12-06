# Setup

[← Back to README](../README.md)

## What you need

| | Required? | Why |
|---|---|---|
| Claude with custom skills | Yes | To install the skill |
| Strava connector in Claude | Recommended | Pulls your activities automatically (needs a Strava subscription). Without it, upload screenshots or type your numbers |
| GitHub connected to Claude + an empty repo | Recommended | Lets Claude commit entries and publish your journal. Install Claude's GitHub app on the repo so it can push |

Strava's API policy doesn't allow its developer API data to be used in AI applications. This skill uses the official Strava connector, which Strava allows for subscribers analysing their own data for personal use.

Using Garmin, Nike Run Club or another app? See the [FAQ](faq.md#can-i-use-garmin).

## Install

1. Download [`workout-journal.zip`](../workout-journal.zip).
2. Add it to Claude as a custom skill (where skills are managed in your Claude settings).

The zip contains `workout-journal/SKILL.md`, the same file that's in this repo. If you installed an earlier version, replace it with the new zip.

## First run

Say **"Set up my workout journal."** Claude will:

1. **Check connections.** If Strava is connected, it pulls your profile and heart-rate zones so it doesn't have to ask.
2. **Ask a short questionnaire** (one or two rounds), skipping anything Strava already answered:
   - **About you:** sports to track, heart-rate zones or max HR, weight (optional, only for calories), experience, injuries to watch (optional)
   - **Training:** current plan and week, goals in your own words, a typical week, equipment, conditions (heat, traffic, terrain)
   - **Feedback:** how blunt it should be, and anything not to comment on
   - **The journal:** where to save it, how private it should be (see [Privacy](privacy.md)), a site colour, whether to backfill past sessions, whether to track gear, and whether you want weekly reviews on a set day (e.g. every Monday), only when you ask, or not at all
3. **Confirm, then build.** After you approve the summary, it creates the journal, seeds your goals (provisional until the first weekly review), pushes it, and backfills recent sessions if you asked.
4. **Set up hosting** for the privacy option you chose:
   - **Public site:** enable GitHub Pages (Settings → Pages → Deploy from a branch → `gh-pages` / root).
   - **Private site:** Claude walks you through Cloudflare Pages and Cloudflare Access.
   - **Private repo, no site,** or **Markdown only:** nothing extra.
