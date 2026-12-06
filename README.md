# Claude Workout Journal Skill

A Claude skill that turns Claude into an honest running and cycling coach, and keeps a workout journal you own: a Markdown repo that publishes itself as a website.

Strava and training apps are encouraging. This skill tells you what went wrong and what to fix next.

**Live example:** [my own journal](https://workout.larjun.me/) ([repo](https://github.com/Larjun/Workout-Journal)), kept with this skill.

## What it does

- **Analyses each run or ride.** Pacing, heart-rate drift, time in zones, cadence and climbs, compared with your previous similar session.
- **Gives a blunt critique.** A verdict, the one main fix (with the number that proves it), and one instruction for next time. You choose how blunt.
- **Keeps the journal.** A short entry per session, living "focus" notes per sport (goals, recurring mistakes, what's improving), and optional weekly reviews that adjust your goals to your recent form.
- **Tracks your gear (optional).** A gear page for your shoes and bikes: mileage from Strava refreshed after every activity, per-item totals from your journal, shoe replacement limits, and bike fit and maintenance notes.
- **Reads the context.** Checks terrain and traffic before calling a heart-rate spike a mistake, works out your own splits when the watch's laps don't match, logs fuel and fluids on long rides, and gives calorie estimates as honest ranges.
- **Saves it.** Commits to your GitHub repo, which builds a searchable [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) site with light and dark modes in your own colour. No repo? You get Markdown to paste wherever you like.

It handles common data quirks: cadence reported per leg or per minute, GPS pace glitches, watches left running, duplicate workouts, and calorie estimates that apps get wrong (estimated power on rough roads, heart-rate-based numbers in heat).

## What you need

| | Required? | Why |
|---|---|---|
| Claude with custom skills | Yes | To install the skill |
| Strava connector in Claude | Recommended | Pulls your activities automatically (needs a Strava subscription). Without it, upload screenshots or type your numbers |
| GitHub connected to Claude + an empty repo | Recommended | Lets Claude commit entries and publish your journal site. Install Claude's GitHub app on the repo so it can push |

Strava's API policy doesn't allow its developer API data to be used in AI applications. This skill uses the official Strava connector, which Strava allows for subscribers analysing their own data for personal use.

## Install

1. Download [`workout-journal.zip`](workout-journal.zip).
2. Add it to Claude as a custom skill (where skills are managed in your Claude settings).

The zip contains `workout-journal/SKILL.md`, the same file that's in this repo. If you installed an earlier version, replace it with the new zip.

## First run

Say **"Set up my workout journal."** Claude will:

1. **Check connections.** If Strava is connected, it pulls your profile and heart-rate zones so it doesn't have to ask.
2. **Ask a short questionnaire** (one or two rounds):
   - Sports to track, heart-rate zones or max HR, weight (optional, only for calories), experience, injuries to watch
   - Current plan and week, goals in your own words, a typical week, equipment, conditions (heat, traffic, terrain)
   - How blunt the feedback should be, anything not to comment on, where to save, how private it should be (see Privacy below), a site colour, and whether to backfill past sessions
   - Whether to track gear, and whether you want weekly reviews on a set day (e.g. every Monday), only when you ask, or not at all
3. **Confirm, then build.** After you approve the summary, it creates the journal, seeds your goals (provisional until the first weekly review), pushes it, and backfills recent sessions if you asked.
4. **Hosting:** for a public site, enable GitHub Pages (Settings → Pages → Deploy from a branch → `gh-pages` / root). For a private site, Claude walks you through Cloudflare Pages and Cloudflare Access. A private repo with no site needs nothing extra.

## Day to day

- After a workout: **"Analyse my latest run"** or **"Check today's ride."**
- Weekly reviews, if you want them: either automatically on the day you chose (e.g. with your first message each Monday) or when you say **"Review my week."** Goals get checked and adjusted (at most 3 per sport).
- Gear: mileage updates itself with each entry. Tell Claude about new shoes, a new bike, a bike fit or soreness after a ride, and it goes on the gear page.

## Journal structure it creates

```
README.md
mkdocs.yml                     site config, navigation, tags, light/dark palette
docs/index.md                  current focus + session index
docs/focus/running.md          goals, rules, recurring mistakes, what's improving
docs/focus/cycling.md          same for cycling, plus bike notes
docs/sessions/YYYY/            one short entry per session
docs/weekly/                   weekly reviews
docs/gear/index.md             shoes and bikes, mileage, fit and maintenance notes (optional)
hooks/gear.py                  totals distance per shoe and bike at build time (optional)
docs/stylesheets/extra.css     your colours
.github/workflows/deploy.yml   builds and deploys to GitHub Pages on every push
```

## Privacy

The journal holds your workout numbers, heart-rate zones, plan, goals, notes on fuel and soreness, and gear if you track it. It never stores GPS tracks, maps, start times or your Strava account details. Claude asks before adding body-composition or health details to a public journal.

At setup you choose how private it is:

| Option | Cost | Who can see it | How you read it |
|---|---|---|---|
| **Public site** (GitHub Pages) | Free | Anyone with the link | Your own website |
| **Private repo, no site** | Free | Only you | On github.com or the GitHub app; or run `mkdocs serve` for the full site on your computer |
| **Private site** (Cloudflare Pages + Cloudflare Access) | Free for personal use | Only you, after an email login | Your own website, from anywhere |
| **Markdown only** (no GitHub) | Free | Only you | Entries pasted from chat into wherever you keep notes |

Watch out: GitHub Pro can publish Pages from a private repo, but the site itself is still public. Truly private GitHub Pages sites need an organisation on GitHub Enterprise Cloud.

## Limits

- It doesn't create training plans. Keep using Runna, Garmin Coach or similar.
- It can only analyse data it can see: the Strava connector, your screenshots, or numbers you give it.
- **Not medical advice.** Stop and get checked for sharp pain, chest symptoms or dizziness.

## Contributing

Personal project, shared as is. Fork it and make it yours.

## License

[MIT](LICENSE)
