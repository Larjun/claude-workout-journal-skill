# Claude Workout Journal Skill

A Claude skill that turns Claude into an honest running and cycling coach, and keeps a workout journal you own: a Markdown repo that can publish itself as a website.

Strava and training apps are encouraging. This skill tells you what went wrong and what to fix next.

**Live example:** [my own journal](https://workout.larjun.me/) ([repo](https://github.com/Larjun/Workout-Journal)), kept with this skill.

## What it does

- **Analyses each run or ride** against your previous similar session: pacing, heart-rate drift, zones, cadence, climbs.
- **Gives a blunt critique:** a verdict, the one main fix with the number that proves it, and one instruction for next time.
- **Keeps the journal:** a short entry per session, living goals per sport, optional weekly reviews, and optional gear tracking for shoes and bikes.
- **Saves it** to your GitHub repo as a searchable website, or as Markdown you keep wherever you like.

More detail in [How it works](docs/how-it-works.md).

## Quick start

1. Download [`workout-journal.zip`](workout-journal.zip) and add it to Claude as a custom skill.
2. Connect Strava (recommended) and GitHub (recommended) in Claude.
3. Say **"Set up my workout journal."**

Full steps in [Setup](docs/setup.md).

## Docs

| Page | What's in it |
|---|---|
| [Setup](docs/setup.md) | What you need, installing, the first-run questions, hosting |
| [How it works](docs/how-it-works.md) | The analysis, day-to-day use, weekly reviews, gear tracking, the files it creates |
| [Privacy](docs/privacy.md) | What's stored, and how to keep your journal public or private |
| [FAQ](docs/faq.md) | Garmin, Nike Run Club and other apps, costs, limits |

## Contributing

Personal project, shared as is. Fork it and make it yours.

## License

[MIT](LICENSE)
