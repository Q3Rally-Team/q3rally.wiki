# Game Mode Entities

Entities for the team and objective modes. Weapons, items and normal spawn points work exactly as in Quake III.

## Spawn points

| Entity | Used in |
|---|---|
| `info_player_deathmatch` | All non-team modes, and as a fallback |
| `info_player_start` | Single player start |
| `info_player_intermission` | Camera position for the end-of-match scoreboard |

## Capture the Flag (CTF)

| Entity | Description |
|---|---|
| `team_CTF_redflag` / `team_CTF_blueflag` | The team flags |
| `team_CTF_redplayer` / `team_CTF_blueplayer` | Where the team spawns **at the start** of the match |
| `team_CTF_redspawn` / `team_CTF_bluespawn` | **Respawn** points for the team during the match |

The game prints a warning in the console if a flag is missing.

## Four-team CTF (CTF4)

Same as CTF, plus two more teams:

| Entity | Description |
|---|---|
| `team_CTF_greenflag` / `team_CTF_yellowflag` | Flags of the green and yellow teams |
| `team_CTF_greenplayer` / `team_CTF_yellowplayer` | Initial spawns |
| `team_CTF_greenspawn` / `team_CTF_yellowspawn` | Respawn points |

Place all **four** flags and spawn sets. In the `.arena` file use `q3r_ctf4` and set `teams "4"`.

## Domination

| Entity | Description |
|---|---|
| `team_DOMINATION_sigil` | A neutral control point. Teams capture it by driving through it. |

* Place **at least three** sigils. If a map has only two, the game turns a nearby item roughly between them into a third control point. That works, but you lose control over where it ends up.
* Capture time and scoring interval are server settings (`g_dominationCaptureDelay`, `g_dominationScoreInterval`), see [Server Configuration](Server-Configuration#domination).
* `.arena` keyword: `q3r_dom`

## King of the Hill (KOTH)

| Entity | Description |
|---|---|
| `trigger_koth_hill` | **Brush entity** covering the hill zone. A team holds the hill while its cars are inside the brush. |
| `team_KOTH_redplayer` / `team_KOTH_blueplayer` | Initial spawns for red and blue |
| `team_KOTH_redspawn` / `team_KOTH_bluespawn` | Respawn points. Place several around the map. |

| Key on `trigger_koth_hill` | Default | Description |
|---|:---:|---|
| `indicatorHeight` | 24 | Height of the HUD/world indicator above the top of the hill |

> ⚠️ A KOTH map needs **exactly one** `trigger_koth_hill` with a real (non-zero) volume. Otherwise the match doesn't start and the console shows `KOTH ERROR: map … needs exactly one non-degenerate trigger_koth_hill`. Only add `q3r_koth` to the `.arena` file once the hill is in place.

## Demolition Derby and Last Car Standing

No special entities are needed. Use an enclosed arena with enough spawn points, and list `q3r_derby` and/or `q3r_lcs` in the `.arena` file. Weapons placed in the map are removed automatically in Derby.

## Restricting entities to modes

Any entity can be limited to certain modes with the `gametype`, `notteam`, `notfree` and `notsingle` keys. See [Race Track Entities → Per-entity filter keys](Race-Track-Entities#per-entity-filter-keys). That way one map can serve DM, Team DM and Domination with different item layouts.
