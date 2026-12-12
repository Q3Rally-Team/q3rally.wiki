# Ladder for Players

The **Q3Rally Ladder** at [q3rally.com/ladder](https://www.q3rally.com/ladder) collects match results from servers and builds leaderboards per game mode and map.

## What gets recorded

At the end of every match on a ladder-enabled server, the results are uploaded automatically:

* Finishing position and score
* Best lap and total race time (race modes)
* Kills and deaths (combat and armed race modes)
* Flag captures and assists (CTF modes)
* Control-point and hill times (Domination / King of the Hill)
* 🧪 Goals, assists, saves, shots and demolitions (Autoball)
* The car you drove

Bots are included in the match data but marked as bots.

## On the ladder website

* Leaderboards per **mode** and **map**, filterable by **Online / Offline / All**
* A **player profile** with career stats and achievement tiers
* 🧪 *Development build:* a **Ghosts** tab with the fastest lap ghosts per map, track variant, car and map version. You can download them as `.ghost` files.

## Your profile

On first launch the **profile wizard** asks for a display name. Everything else (gender, birth date, avatar, country) is optional. The last step asks whether you want to join the ladder. You can skip it.

## Offline registration (single player)

You don't need a dedicated server to show up on the ladder. Races you drive **offline** can be uploaded too:

1. Open the Ladder registration step during profile setup or when the game offers it for your existing profile.
2. Check your player name, accept the Ladder terms and select **Register**. Player registration in v0.8.5 needs no email address.
3. After the game confirms activation, eligible offline results and ghosts can be submitted.

Dedicated server registration still goes through manual approval. See [Ladder Server Setup](Ladder-Server-Setup).

Your offline registration shows up on the ladder with the suffix `_OFFLINE`, so it can be told apart from dedicated servers.

> 🔒 The access key is stored in your `q3config.cfg` as a **protected** cvar. Mods and the console can't read or change it.

## Running a server?

See [Ladder Server Setup](Ladder-Server-Setup).
