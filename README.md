# RunDate

**Matches unlock three hours after you log a run.**

RunDate is a dating app for runners in Brickell, Miami. Dating apps reward being on your phone; training apps reward being outside. RunDate puts swipe mechanics on top of a real activity log, with a lock that makes the run the price of admission.

**[Open the live app](https://www.wendelfreitas.com/rundate/app/)** · **[Read the case study](https://www.wendelfreitas.com/cases/rundate-miami)**

![RunDate screens](docs/cover.jpg)

## My role

I'm an e-commerce and growth marketer, not a developer. I own the idea, the flows and the look, and I direct Claude to write the code. That gets a concept from a brief to something people can tap on while it is still cheap to change.

| | |
|---|---|
| **My role** | Product concept, UX flows, art direction and copy |
| **How it was built** | I briefed, reviewed and directed. Claude wrote the code |
| **Languages** | English, Spanish and Portuguese |
| **Status** | Interactive iOS-style prototype with sample data |

**What this project shows:** The product idea is a single rule. Every screen repeats it, so the positioning and the feature are the same thing.

## Screens

| Discover | Locked | Profile | Stats | Feed |
|---|---|---|---|---|
| ![](docs/thumbs/01-discover.jpg) | ![](docs/thumbs/02-locked.jpg) | ![](docs/thumbs/03-profile.jpg) | ![](docs/thumbs/04-stats.jpg) | ![](docs/thumbs/05-feed.jpg) |
| **Matches** | **Chat** | **Log a run** | **It's a match** | |
| ![](docs/thumbs/06-matches.jpg) | ![](docs/thumbs/07-chat.jpg) | ![](docs/thumbs/08-log.jpg) | ![](docs/thumbs/09-match.jpg) | |

## The mechanic: a three-hour match lock
- The like button shows a padlock and stays disabled until three hours after your last logged run.
- Swiping right before unlock raises a warning banner instead of producing a match.
- The Matches tab dims every contact and shows a live countdown.
- A profile's CTA reads "Unlock in Xh Xm" instead of Like.
- Log Activity states the rule before you save, and the confirmation repeats it.

## What works in the prototype
- **Discover:** a swipe deck with real drag physics, rotation, PACE and PASS stamps, tap zones to cycle photos, and verified and online badges. Pace, weekly miles and PRs sit on the photo.
- **Feed:** a Stories row with an auto-advancing viewer. Run, Story and Milestone posts carry a distance, pace, time and elevation bar. You can like (or double-tap) and comment.
- **Matches:** new-match bubbles, message threads and a live lock card. Chat has quick replies and contextual auto-replies.
- **Profile:**
  - a hero photo carousel
  - About: bio, fun fact, Looking For and a quick-info grid
  - Stats: 5K, half and full PRs, physical stats and an 8-week load chart
  - Runs
  - Gallery: a masonry grid with a lightbox and thumbnail strip
  - Settings: geofence radius slider, privacy toggles and language
- **Log Activity:** type, distance, time with live pace, route, photo and caption. Saving restarts the clock and posts to the feed.
- **It's a match:** shown when the other runner already liked you.
- A "skip 3 hours" control lets you test the lock without waiting.

On a phone the app runs full screen. On desktop it sits in a phone frame.

## Credits

Photos come from [Unsplash](https://unsplash.com). Everything is sample data.

## For developers

File map, URL options, build steps and deploy notes are in [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md).

---

**Wendel de Freitas** · E-commerce Director and growth marketer in Miami. 10+ years scaling DTC brands across the US, Europe, the Middle East and LATAM. I design and direct products like this one and build them with Claude.

[Portfolio](https://www.wendelfreitas.com) · [All case studies](https://www.wendelfreitas.com/cases) · [LinkedIn](https://www.linkedin.com/in/wendel-de-freitas/)
