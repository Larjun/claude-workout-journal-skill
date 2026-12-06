# FAQ

[← Back to README](../README.md)

## Data sources

### Can I use Garmin?

Yes. The simplest way is to have Garmin Connect upload your activities to Strava automatically. The skill then reads them through the Strava connector like any other workout.

There's no official Garmin connector for Claude. Some unofficial ones exist:

- **Prefer connectors that sign in through Garmin's own login page** (official Garmin API, OAuth). You never share your password.
- **Avoid connectors that ask for your Garmin email and password** on a third-party site.
- The upside of going direct is Garmin-only data (sleep, HRV, recovery, training load) that Strava doesn't carry. The skill works fine without it.

### Can I use Nike Run Club?

Yes, through Strava. In the NRC app, go to your profile → Settings → Partners → Strava to upload your runs automatically. There's no Claude connector for NRC.

Heart rate and cadence only come through if you run with a watch or heart-rate strap paired to NRC. Phone-only runs carry just pace and distance.

### What about Runna, Apple Watch, Coros, Wahoo or Zwift?

Most training apps and devices can sync to Strava, which is the easiest route. Check the app's settings for a Strava connection.

### What if I don't use Strava at all?

Upload screenshots of your workout summary (laps, heart rate, cadence) or type the numbers. Claude reads them and says when a value was read off a chart rather than a printed figure.

### Why not use Strava's developer API?

Strava's API policy doesn't allow its developer API data to be used in AI applications. The official Strava connector in Claude is the route Strava allows for subscribers analysing their own data for personal use.

## Costs

### What does it cost?

The skill is free. The Strava connector needs a Strava subscription. GitHub, GitHub Pages and Cloudflare (for a private site) are free for personal use.

## Using it

### Which sports does it support?

Running and cycling. Other sports aren't supported yet.

### Does it make training plans?

No. Keep using Runna, Garmin Coach or similar. The skill analyses what you did and adjusts your goals; the plan stays with your app.

### Do I have to do weekly reviews?

No. At setup you choose a set day (e.g. every Monday), reviews only when you ask, or none.

### How do I update the skill?

Download the latest [`workout-journal.zip`](../workout-journal.zip) and replace the old skill in Claude. Your journal doesn't change.

### Is this medical advice?

No. Stop and get checked for sharp pain, chest symptoms or dizziness.
