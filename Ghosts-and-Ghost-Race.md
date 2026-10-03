# Ghosts and Ghost Race

A **ghost** is a recording of a lap. It's replayed as a see-through car on the track so you can race against your own best lap, the server's best lap, or (🧪 in the development build) the fastest drivers on the ladder.

## Personal ghosts

Ghosts are recorded **automatically**. When you finish a lap that's good enough (a personal best, or one of the five fastest for that track variant), the game saves it as a `.ghost` file in your data directory:

```
<your data dir>/baseq3r/ghosts/<map>_tl<length>_rev<0|1>_<date-time>.ghost
```

For example `q3r_valley_tl1_rev0_20261004-183011.ghost`. A separate ghost is kept for every **track variant**: the same map with a different track length or direction counts as a different track.

Laps where you reset or teleported are marked as not *clean*. Clean laps are preferred whenever the game picks a ghost.

## Ghost playback

In **v0.7d**, `cg_ghostPlayback 1` turns ghost playback and the split-time display on, and `0` turns them off.

🧪 *Development build:* you choose **which** ghost to see under **Config → Q3R options → Ghost playback** or in the in-game **HUD options**:

| Value | HUD label | Plays |
|:---:|---|---|
| 0 | OFF | No ghost |
| 1 | PERSONAL | Your own best lap |
| 2 | SERVER BASE | The best ghost stored on the server |
| 3 | LADDER | A ladder ghost of your choice (see below) |

`cg_ghostAlpha` (0–255, default 160) sets how transparent ghosts are. Lower values make them more transparent.

## Ghost Race 🧪 *(Development build)*

**Ghost Race** (`g_gametype 8`) is lap racing against a ghost, with no AI drivers.

* It runs on all lap tracks and on Sprint (A-to-B) tracks.
* Bots can't join. `addbot` and `bot_minplayers` have no effect.
* Drivers on the same server **don't collide** with each other.
* With playback set to OFF, Ghost Race automatically shows your personal ghost and falls back to the server base ghost (shown as "AUTO" in the HUD).
* At the finish, your best lap (on A-to-B tracks, the whole run) is compared with the ghost's lap. A banner shows **"GHOST BEATEN BY 0.420"** or **"GHOST WINS BY …"**, and the scoreboard lists the ghost as its own row.
* Ghost Race counts no wins or losses and doesn't send a match report to the ladder. Your lap times and ghosts are still recorded.

### Racing ladder ghosts 🧪

When the server is connected to the [ladder](Ladder-for-Players), it downloads the fastest ghosts for the current map, track variant and map version:

1. Before the race starts, an overlay lists the ladder ghosts **for your car**. Press `TAB` to see all cars.
2. Press `ENTER` to pick one. The first row goes back to your personal or server ghost.
3. During the race the HUD shows **"VS &lt;name&gt;"** and your gap at the last checkpoint (for example `GAP -0.42`).

Type `ghostpicker` in the console to open the overlay again. Your pick is kept across `vid_restart` and map restarts. Ghosts recorded with another car are drawn with that car's model.

Downloaded ladder ghosts are cached in `baseq3r/ghosts/ladder/`, so they also work offline or when the ladder is down.

### Sharing your laps 🧪

When you race with your profile on a ladder-enabled server, your best lap of each session is uploaded as a ghost. This happens in Racing, Sprint, Team Racing and Ghost Race. The ladder keeps the best ghost per player, map, track variant and car, and only compares ghosts recorded with the same physics version and map build.

Don't want to share? Turn off **Share Lap Ghosts** under **Config → Q3R options**, or set:

```
\seta cg_ghostShare 0
```

## Ghosts and bots

On tracks without hand-placed bot paths, bots drive along the fastest recorded ghost laps. See [Bot Navigation](Bot-Navigation).
