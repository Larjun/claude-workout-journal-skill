# How it works

[← Back to README](../README.md)

## The analysis

- **Runs:** splits the session into warm-up, reps, walk breaks and cool-down; compares your first and last rep; checks heart-rate drift, time in zones, cadence and your easy-run cap.
- **Rides:** judges effort rather than speed (routes and traffic distort speed), time in your target zone, heart-rate spikes on climbs, and whether you faded in the second half.
- **Context first:** checks terrain and traffic before calling a heart-rate spike a mistake (a flyover climb isn't a sprint), and asks what's coming up before judging a session's timing. Tell it the context and it updates the entry.
- **Your own splits:** when the watch's laps don't match how you describe the ride ("first 10 km to the meeting point, last stretch home"), it works out the legs from the data.
- **Fuel and fluids:** on rides over about 90 minutes, it compares what you ate and drank with roughly 30–60 g of carbs and 700 ml of fluid an hour.
- **Calories as ranges:** app numbers are often off (estimated power on rough roads, heart-rate-based figures in heat), so you get an honest range, and never a nudge to eat it all back.
- **Data quirks:** cadence reported per leg or per minute, GPS pace glitches, watches left running, and duplicate workouts.

## The critique

Every session gets the same short structure, at the bluntness you chose:

1. **Verdict:** goal hit or missed, in a line or two.
2. **Main fix,** with the number that proves it.
3. Up to two secondary notes.
4. **One instruction for next time.**

## Day to day

- After a workout: **"Analyse my latest run"** or **"Check today's ride."** Add anything the data can't show: how it felt, what you ate, traffic, soreness.
- **Weekly reviews**, if you want them: automatically on the day you chose (e.g. with your first message each Monday, catching up any missed weeks), or when you say **"Review my week."** Goals are checked and adjusted, at most 3 per sport, relative to your recent form.
- **Gear**, if you track it: mileage updates with each entry. Tell Claude about new shoes, a new bike, a bike fit or soreness after a ride, and it goes on the gear page.

## Gear tracking (optional)

- One page for your shoes and bikes, each with a short ID that session entries point to.
- **Strava mileage** for every item, refreshed after each activity.
- **Journal totals**, added up automatically from your entries every time the site builds.
- Shoe replacement limits (e.g. 600–800 km), and bike fit and maintenance notes you can hand to a bike fitter.

## Files it creates

```
README.md
mkdocs.yml                     site config, navigation, tags, light/dark palette
docs/index.md                  current focus + session index
docs/focus/running.md          goals, rules, recurring mistakes, what's improving
docs/focus/cycling.md          same for cycling, plus bike notes
docs/sessions/YYYY/            one short entry per session
docs/weekly/                   weekly reviews (optional)
docs/gear/index.md             shoes and bikes, mileage, fit and maintenance notes (optional)
hooks/gear.py                  totals distance per shoe and bike at build time (optional)
docs/stylesheets/extra.css     your colours
.github/workflows/deploy.yml   builds and deploys to GitHub Pages on every push (public site only)
```

The site is built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/): searchable, tagged, with light and dark modes in your own colour. The footer links back to this skill's repo.
