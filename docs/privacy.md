# Privacy

[← Back to README](../README.md)

## What's stored

The journal holds your workout numbers, heart-rate zones, plan, goals, notes on fuel and soreness, and gear if you track it.

It never stores GPS tracks, maps, start times, your Strava account details or raw data streams. Those stay in Strava; only the conclusions are written down.

Claude asks before adding body-composition or health details to a public journal.

## Public or private

At setup you choose how private it is:

| Option | Cost | Who can see it | How you read it |
|---|---|---|---|
| **Public site** (GitHub Pages) | Free | Anyone with the link | Your own website |
| **Private repo, no site** | Free | Only you | On github.com or the GitHub app; or run `mkdocs serve` for the full site on your computer |
| **Private site** (Cloudflare Pages + Cloudflare Access) | Free for personal use | Only you, after an email login | Your own website, from anywhere |
| **Markdown only** (no GitHub) | Free | Only you | Entries pasted from chat into wherever you keep notes |

**Watch out:** GitHub Pro can publish Pages from a private repo, but the site itself is still public. Truly private GitHub Pages sites need an organisation on GitHub Enterprise Cloud.

## Switching later

You can change your mind at any time. Ask Claude to make the repo private and switch hosting, or to remove specific details (soreness notes, personal history) from existing entries.
