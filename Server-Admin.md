# Q3Rally Server Admin

Server Admin runs on your game host and opens in a browser through your SSH login. It shows live server status, connected players, systemd logs and Ladder uploads. Maintenance for supported v0.9 servers adds map rotation editing, scheduled restarts, player and bot kicks, and bot selection.

## Requirements

- A Linux host with systemd, journald and Python 3.9 or later. Each game instance must answer its regular UDP status queries on IPv4 loopback.
- OpenSSH with local Unix socket forwarding enabled. A user with sudo installs the dashboard. The installer assigns its private socket to the SSH account you name. That account can use every enabled action.
- For maintenance, run each Q3Rally v0.9 game as a systemd unit named `q3rally-<name>.service`. Keep its game state in the matching `/var/lib/q3rally-<name>` directory and its release in a directory under `/opt` such as `/opt/q3rally-v0.9`. Start the binary with the corresponding `fs_basepath` and `fs_homepath` and load `+exec rollout.cfg`.
- The maintenance rotation must be a root-owned regular file at `/var/lib/q3rally-<name>/baseq3r/rollout.cfg`. Give the game account read access through its group, for example with mode `0640`. Racing (0), Deathmatch (6), Drag Race (9) and Autoball (23) are supported in the editor.

## Install

1. Copy the [serveradmin directory](https://github.com/P3rlE/q3rally_website/tree/main/serveradmin) to your host. Work from that directory.
2. Copy `instances.example.json` to `instances.json`. Give each server a display name and its actual local UDP port. Set `unit` for journald logs, systemd status and Ladder reporting events. You can omit it for UDP monitoring.
3. For maintenance, copy `managed.example.json` to `managed.json`. Replace the sample entries with your game units, ports, state directory names, release directories and allowed modes. The `unit` and `port` values must match the instance in `instances.json`.

A minimal monitoring configuration lists one instance.

```json
[
  { "name": "My Q3Rally Server", "port": 27960, "unit": "q3rally-racing.service" }
]
```

Use the same unit and port in the maintenance configuration.

```json
[
  {
    "unit": "q3rally-racing.service",
    "port": 27960,
    "state": "q3rally-racing",
    "base": "/opt/q3rally-v0.9",
    "modes": [0]
  }
]
```

Run the installer as an administrator. Replace `operator` with the SSH account that should open the dashboard.

```bash
sudo bash install.sh operator instances.json managed.json
```

For a first installation with monitoring only, use `sudo bash install.sh operator instances.json`. Updating the dashboard keeps existing game processes running. Each game's player and bot controls become available after its next restart.

## Setup assistant and maintenance updates

Use the [Server Admin maintenance update](https://github.com/P3rlE/q3rally_website/tree/2bfc9099c2c47ba3f10a193a16c6a01c4ce76b83/serveradmin) for the setup assistant, rotation history, weekly scheduling and Ladder warnings below. Copy the full directory to the Linux host and use that copy for setup and installation.

### Discover running game servers

Run the assistant as root so it can match loopback UDP listeners to their systemd units. The host needs `ss` from iproute2.

```bash
sudo python3 setup.py --operator operator
```

The preflight prints the instances it found and why an instance may only qualify for monitoring. To generate a configuration, supply a new directory. Opt in to maintenance with each eligible game port you want to manage.

```bash
sudo python3 setup.py --operator operator --manage 27960 --output ./generated
sudo bash install.sh operator generated/instances.json generated/managed.json
```

Use your own SSH login and port. Review the generated files before running the installer. Repeat `--manage PORT` for additional eligible games. Discovered instances without that option are monitored. The assistant generates only `instances.json` if you leave out all `--manage` options.

### Rotation history, restarts and Ladder

- Open **History** in the rotation editor to compare recent backups with the current saved rotation. Restoring keeps the rest of the server config and backs up the replaced rotation. The restored rotation loads on the next restart.
- For a weekly restart, set the first date and time and select **Weekly**. The host keeps that local time in the selected time zone and checks that no human players are connected before restarting. The game attempts to warn connected players within five minutes of the scheduled time and again when maintenance is due. It needs the local console attached for these notices. A successful restart schedules the next occurrence. A failed restart pauses the plan.
- The Ladder panel displays a warning after two consecutive failed attempts or a dropped upload. It shows the latest recorded reason and HTTP code when available. A successful upload clears the warning.

## Example editable rotation

Keep the existing hostname, limits that apply server-wide and Ladder configuration above the rotation. Put a consecutive `d1`, `d2`, … loop at the end of `rollout.cfg`, followed by `vstr d1`. Use installed maps that support the selected mode.

```cfg
set d1 "set g_gametype 0; set timelimit 10; set laplimit 3; set fraglimit 0; set capturelimit 0; set bot_minplayers 4; map q3r_country01; set nextmap vstr d2"
set d2 "set g_gametype 0; set timelimit 10; set laplimit 3; set fraglimit 0; set capturelimit 0; set bot_minplayers 4; map q3r_downtown; set nextmap vstr d1"

vstr d1
```

Saved changes load when the game restarts. Drag Race entries saved by the editor clear bots and use a minimum player count of zero. You can schedule one restart per server. The host waits until the game answers and no human players are connected. If occupancy cannot be verified, the restart stays pending.

## Connect from your computer

Replace `operator@your-server` with your SSH login and hostname. Leave the session running while you use the dashboard.

```sh
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:8787:/run/q3rally-serveradmin/admin.sock operator@your-server
```

Open [http://127.0.0.1:8787/serveradmin/](http://127.0.0.1:8787/serveradmin/). Use another local port in both places if 8787 is already in use. The private dashboard uses your own SSH login, and the game can keep its existing RCON and Ladder configuration.

[Public Server Admin page](https://www.q3rally.com/serveradmin/) · [Dedicated Server](Dedicated-Server) · [Server Configuration](Server-Configuration)
