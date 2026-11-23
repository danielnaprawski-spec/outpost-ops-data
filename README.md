# Outpost Ops game data

Weekly game-data updates for **Outpost Ops**, a fan-made companion app for GODDESS OF VICTORY: NIKKE. The file holds public game information only: new Nikkes, corrections, pick-up banners, events and news. It never holds anything about a player's account or roster.

Not affiliated with SHIFT UP or Level Infinite.

## How it's used

- Every Thursday evening (Sydney time), a scheduled Claude task reads patch notes, official announcements and community sources. It then rewrites `gamedata.json`.
- The Android app and the offline version of Outpost Ops download this file when they open. Anything new appears on the Home screen to review, and nothing changes until the player applies it.
- The Claude version of the app gets the same update through its own storage.

## gamedata.json

| Field | Meaning |
|---|---|
| `version` | Goes up by one with each check. The app remembers which version you've already handled. |
| `checked` | When the check ran (UTC). |
| `summary` | One sentence about what changed. |
| `units` | New Nikkes: `name`, `rarity`, `burst` (1–3), `cd` (seconds or null), `el` (F Fire, W Water, A Wind, E Electric, I Iron), `wp`, `cls` (A, S or D), `mf` (Ely, Mis, Tet, Pil, Abn or ?), `squad`, `tier`, `tags` (limited, collab, overspec), `source`, `note`. |
| `fixes` | Corrections to existing Nikkes: `name`, `field` (burst, cd, el, wp, cls, mf, tier, rarity, squad, tag, untag), `to`, `source`, `note`. |
| `banners` | Pick-ups: `name`, `unit`, `start`, `ends` (ISO with offset), `source`. |
| `events` | In-game events: `name`, `kind`, `start`, `end` (ISO with offset), `source`. |
| `news` | Headlines: `title`, `date`, `source`. |

Every item links to the source it came from. A `?` or `null` means the source didn't say.

## roster.enc.json

The owner's own NIKKE roster, for syncing to their Android copy of Outpost Ops. It is encrypted with AES-256-GCM and can only be opened with the sync key held in the owner's apps. It contains no readable data.
