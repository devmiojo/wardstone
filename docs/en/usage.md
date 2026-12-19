# Using Wardstone

English · [Português (Brasil)](../pt-BR/guia-de-uso.md) · [Español](../es/guia-de-uso.md)

Choose the panel language under **Language**: English, Português (Brasil), Español, Deutsch, Nederlands, Français, Italiano, Magyar, Polski, ไทย, Türkçe, Norsk. See [setup](setup.md) for the first login and [how it works](how-it-works.md) for control modes and security.

## Grades and permissions

`permissions` in `data/miojo-wardstone/config.json` sets the minimum grade for each action. Everyone can open **Overview** and **My account**. Each grade includes the previous one.

| Grade | Default access |
|---|---|
| 1 | View players (with client-reported IDs) and their profiles, resources and resource performance, statistics (without player names), message one player |
| 2 | Warn and kick, announce, read logs, view the player history (and the player names in the statistics ranking), write notes, ban and unban, manage the whitelist and view inventories and Galleons |
| 3 | Use the console, control the server and resources, see IPs, give and remove items and Galleons, review audits, manage notifications and manage lower grades. **Warning:** `config.view`, `config.edit`, `resources.upload` and `panel.update` are grade 3 and, in practice, let the holder run code on the machine (see Configuration and Wardstone update) |

## Overview

Check the control mode and server state first. **Unresponsive** means the process is alive but the log, console output and bridge have all been silent for `server.unresponsiveSeconds` (90 seconds by default).

- Check online players, CPU as a percentage of one core, memory, script lag, running resources, errors and warnings since startup.
- Choose 6 hours, 24 hours or 7 days for player, memory, CPU and lag charts. **Show table** displays the samples. Defaults are one per minute and 14 days of history (`samples.intervalSeconds` and `samples.days`).
- Review the next restart, crash recovery and recent crashes. The bridge adds world time and weather. Recent error messages need `logs.view`. Grade 3 can inspect HTTPS status and warnings about elevated privileges.

Server controls require `server.control`. In Linux observation mode, **Take control** disconnects players and relaunches the game as Wardstone's child.

| Button | What it does |
|---|---|
| **Start** | Starts the server |
| **Restart now** | Sends `quit` and starts the server again. Players are disconnected without a warning |
| **Schedule restart** | Restarts in 1 to 1440 minutes. You can add a reason. Players get warnings before it (see below) |
| **Cancel scheduled restart** | Cancels the next occurrence. A daily schedule resumes the following time. |
| **Stop** | Sends `quit` and keeps the panel open. After `server.stopTimeoutSeconds` (default 30), Wardstone can terminate a stuck process. |
| **Cancel automatic restart** | Cancels a pending recovery after a crash. |
| **Force stop** | Ends the process immediately. Unsaved progress may be lost. |

### Scheduled restarts and warnings

1. For daily restarts, set `schedule.restartTimes` to times such as `["06:00", "18:00"]` in the panel machine's local time. Restart Wardstone to apply changes.
2. For a single restart, use **Schedule restart**. A new request replaces the previous one. Restarting the panel clears this request and restores the daily schedule.
3. The bridge sends warnings (an on-screen notification when the server runs `hmp-ui`, otherwise chat; see [On-screen notices](#players)) at `schedule.warnMinutes` (default 15, 5 and 1). `schedule.message` uses `{minutes}` for time remaining and adds the optional reason in parentheses. If several warnings are due, only one goes out.

A stopped server stays stopped. Scheduled restarts need control of the server. Without the bridge they still run but players get no warning. Check the audit and panel log for the outcome.

## Install ArcaneMP (install mode)

Shown only when the managed Wardstone started in an empty folder (see Setup, “Starting from an empty folder”). Seeing it needs `server.update`; installing needs grade 3 with `server.update` and `config.edit`. One install at a time; the page refuses when `ArcaneMPServer.exe` is already there (use Updates); a folder holding other files is refused with the name of the item found, and you pick another one in step 1.

- Wardstone downloads the latest ArcaneMP release straight from the official API (`api.mafiahub.dev`, stable channel) at install time. Wardstone does not host, bundle or redistribute ArcaneMP. The page shows the version found and the source address before you click **Install**; if a newer release comes out meanwhile, the install is refused and you check again.
- The settings are validated by Wardstone before anything is written: port 1–65535 as a number (not the panel's own ports), maximum players 1–128, password up to 64 ASCII characters without spaces at the ends, mods as numeric CurseForge project ids. The token is write-only: it never appears in the audit trail, the log or any answer of the API (only whether one is set).
- The audit trail records `install.check`, `install.install`, `install.download`, `install.copy`, `install.success` or `install.failed`, with the version, the port, the player limit, the number of mods and whether a password and a token were set.
- After the install, **Start server** leaves install mode. The command line has no `install` command: use the page.

## HMP Foundations + database

Listed while the server has no `hmp-*` resource, during the setup and until its one-time admin secret is saved (see Setup, “HMP Foundations and the database”); the Overview links to it and shows the managed database (running or stopped, version, port). Installing needs grade 3 with `server.update` and `config.edit`, the server stopped and a known ArcaneMP version (start the server once after a manual install). The page says where HMP Foundations (its GitHub releases) and MariaDB (the MariaDB Foundation) come from, shows the steps while it runs, and at the end the admin secret once (only to grade 3 with `config.edit`). On Linux it shows the commands to run and **Done, continue**. The audit trail records `foundations.foundations`, `foundations.mariadb`, `foundations.database`, `foundations.user`, `foundations.config`, `foundations.success` or `foundations.failed`, `foundations.dismiss`, never a password or the secret.

## Updates

Needs `server.update` (grade 3). Works only when Wardstone controls the game as a child (standard `ArcaneMPServer` executable); in attached or observation mode it refuses.

- Wardstone checks for a new ArcaneMP release every `updates.checkHours` hours (default 6, 0 turns it off). **Check now** checks at once. A banner shows when a new version exists.
- **Update** downloads only the server files of your platform, stops the server cleanly, saves the current runtime, `server.json` and `data/` to `data/miojo-wardstone/versions/<version>-<time>/`, copies the new files and starts the server. If it does not report a successful start in time, or the copy fails, the saved version is restored and started again. Wardstone, `resources/` and `data/miojo-wardstone` are never touched.
- `updates.mode`: `manual`, `next-restart` (at the next scheduled restart) or `when-empty` (when no player is online in two readings one minute apart; a stopped server updates at once; after `schedule.waitEmptyMaxHours` it applies anyway). A failed automatic update is not tried again for the same version.
- **Switch to** a saved version (the version being replaced is saved too). `server.json` and `data/` return only if you tick the option. `updates.keepVersions` (2-10, default 5) saved versions are kept.
- Only HTTPS is used for the release API (`updates.apiBase`); the signed download address is never logged.

## Restart settings

Needs `server.control`. **Restarts** edits `schedule.restartTimes` (optionally with weekdays), the warnings, **Skip if started within** hours, **Wait for empty server** with its limit (1-12 hours, default 2) and the crash-loop limit (`server.crashLoop`: 5 crashes in 15 minutes stop the automatic restart; the reason appears in Overview and **Start** clears it). Changes apply at once and are saved to `config.json` and the audit. While waiting for an empty server, Overview offers **Apply now** and **Stop waiting**. A restart is skipped if the server started within the configured hours.

## Diagnostics

Needs `diagnostics.view` (grade 3). Shows the Wardstone version, system, uptime, free disk, the state of background tasks, game and panel ports (free while the server is stopped, answering while it runs), whether `server-token` is filled in (never its value), the bridge connection, port conflicts and firewall commands for Windows, `ufw` and `firewalld`. **Copy for support** contains no paths, users, IPs, tokens or secrets.

## Notifications

Needs `notifications.manage` (grade 3). Everything is kept in `data/miojo-wardstone/notifications.json`; changes are audited (never with a webhook address). Nothing is sent until you add a webhook.

**Staff webhooks.** Paste a Discord webhook address (`https://discord.com/api/webhooks/<id>/<token>`, also the `ptb.`, `canary.` and `discordapp.com` forms; any other address is refused), choose a name, the language of the messages (the same 12 languages as the panel) and the events: server crash, crash loop, restart (with the reason: daily schedule, one-off, server emptied, wait deadline or manual), server stopped, server online, ArcaneMP update available, applied, failed or rolled back, player record (at most one message per 30 minutes), alert triggered, alert back to normal, and sign-in locked after failures. **Test** sends a sample message. Up to 10 webhooks. The address is saved encrypted (AES-256-GCM with `master.key`) and shown afterwards only masked (host and last 4 characters); leave the field empty when editing to keep it. A message holds the event, the server name (**Server name in messages**, empty = "ArcaneMP") and a few details. It never holds settings, keys, player IPs or console output. The **Open in panel** button appears only if `https.domain` or `https.publicIp` is set in `config.json`. Deliveries wait in a queue, respect Discord's rate limits (`retry_after`) and retry with growing delays; a webhook that fails never affects the game server or the panel, and the last result is shown next to it.

**Alert rules.** Each rule has an on/off switch, a limit, the minutes the condition must last, and the minimum minutes between two alerts of that rule (default 30). A rule fires once, and says "back to normal" after the condition has been gone for one minute. Rules use the samples Wardstone already collects (every `samples.intervalSeconds`) and their state is kept in memory only.

| Rule | Default | Notes |
|---|---|---|
| Server CPU above X % of one core | 90 % for 5 min | process of the game server |
| Server memory above X GB | 8 GB for 5 min | |
| Script time per tick above X ms | 30 ms for 3 min | needs [resource performance](#resource-performance); the message names the resource, and several resources over the limit go out in one message with the 3 worst |
| Machine memory in use above X % | 90 % for 5 min | Linux counts `MemAvailable` |
| Free disk space below X GB | 5 GB for 1 min | names only the drive (`C:` or `/`), never a folder |

**Public status message.** Choose a *different* webhook, the text on how to join (up to 300 characters), the address players use, up to 3 link buttons (`https://` only) and whether to show the player count. Wardstone posts one message and **edits** it when the server goes up or down or the number of players changes (at most once a minute, and at least every 5 minutes). It shows **Offline** when the panel is shut down normally; if the panel is killed the message keeps its last state. It shows only what you chose, never the panel address. **Post again at the bottom** deletes the message and posts a new one; **Remove status message** deletes it and forgets the webhook. If someone deletes the message in Discord, a new one is posted.

## Resource performance

Needs `performance.view` (grade 1). Shows how much script time each resource takes per game tick, with a table of the latest reading and charts of the heaviest resources (1 or 6 hours; the history is kept in memory for 6 hours).

The data comes from the server's own `resmon` console command, **if the server has one**. Wardstone does not assume it: once per server start it sends `help` silently and looks for `resmon` in the answer; only then does it send `resmon` about once a minute and read the table (a resource column and a ms-per-tick column are required; memory and slow ticks are used when present; other columns are ignored). The answers are kept out of the Console tab and of `server-console.log`; any other line the server printed in the meantime is given back. The function says **unavailable**, with the reason, when: the server was started outside Wardstone (attached or observation mode: the panel cannot read its console), the server has no `resmon` command, the answer to `help` or `resmon` is not recognised (3 failed tries stop it until the next server start) or the server is stopped. Typing in the Console tab briefly pauses a reading, and a reading waits while you type.

## Statistics

**Wardstone 0.5 and later only** (the 0.4 panel does not have this tab). Needs `stats.view` (grade 1); the time-played ranking, which shows player names, also needs `players.history` (grade 2). `stats.view` is not in the default `permissions`: add it only to change its grade, and remove it before going back to 0.4.x. Pick 7 days, 30 days, 90 days or 1 year. The page shows:

- **record online**: the highest player count ever sampled, with date and time;
- **unique players** today, in the last 7 days and in the last 30 days;
- **average session** (sessions that started in the period and have ended) and **retention D1/D7/D30**: of the players first seen on a day, how many played again 1, 7 and 30 days later (a cohort counts once that later day has ended);
- **this week × previous**: the last 7 days (today so far included) against the 7 days before: unique players, peak, time played, sessions and new players;
- **players by weekday and hour**: a heatmap of the average or the peak number of players, in the panel's local time;
- **new × returning players** per day, and charts of unique players, peak, time played and new players per day;
- **time-played ranking**: the 10 players with the most time in the period.

Where the numbers come from: the player counts come from the chart samples (`samples/`, one every `samples.intervalSeconds`), and sessions, unique players and retention come from the player history (`players.json`). Each day that ends is saved as one line in `data/miojo-wardstone/stats/daily.jsonl` with **totals only**: peak, average and maximum per hour, unique, new, sessions and minutes played. That file never holds a name, IP, account ID or other identifier, so the statistics outlive `samples.days` and `players.retentionDays` without keeping personal data. It keeps `stats.days` days (default 365, 1 to 3650; add `"stats": { "days": 365 }` to `config.json` to change it). On the first start of 0.5, the days that the samples and the history still hold are filled in at once. The last 32 days are recounted every hour; a recount never lowers a day that has already been saved. The ranking only uses players still inside `players.retentionDays`: a player erased by the retention, or kept only because of a ban or the whitelist, does not appear.

A day follows the panel's local time, including daylight saving time (a day can have 23 or 25 hours). A player who was erased by the retention and comes back counts as new again. For D30, keep `players.retentionDays` at 31 or more.

## Players

Needs the bridge. Shows each player with network ID, name, ping and time online, and the count "N online of M". Search by name, identifier or `#id`. Click a name to open the **player profile**.

| Action | Minimum grade (default) | Notes |
|---|---|---|
| Message | 1 (`players.message`) | Message to one player (up to 300 characters), on screen or in chat |
| Warn | 2 (`players.kick`) | Red notice with the reason (required), recorded in the profile, on screen or in chat. With a 0.2.0 bridge it is sent as a plain message |
| Kick | 2 (`players.kick`) | Disconnects the player. You can type the reason the player sees. The player can join again. Recorded in the profile |
| Announce | 2 | Message to everyone (up to 300 characters), on screen or in chat |
| IP | 3 (`players.ip`) | Other accounts see the IP neither in the list nor in the profile's past IPs |

**On-screen notices.** With the 0.4.0 bridge and the `hmp-ui` resource (HMP Foundations) running, the message to a player (title "Staff message"), the warning ("Warning"), the announcement ("Announcement") and the restart warnings, scheduled or manual ("Server restart"), show as an on-screen notification to each connected player. Without `hmp-ui`, or if it refuses the notification, the text goes to the chat as before. The `players.inGameNotices` key in `config.json` (read when the panel starts) picks the mode: `"auto"` (default: on screen when possible, otherwise chat), `"chat"` (chat only) or `"both"` (screen and chat). An invalid value falls back to `"auto"` with a log warning. The key is not in the generated file; add it under `players` to change it. A bridge older than 0.4.0 always uses the chat.

Only the ArcaneMP `accountId` is proven by the game. Steam, Discord, Epic and hardware IDs are **reported by the client** and do not prove identity; the profile labels them so.

### Player profile

Name, `accountId`, client-reported IDs, ping and IP (when online), active character (with Foundations), first and last seen, total time, sessions, past names and IPs, refused joins, punishments, bans and notes. History, punishments and notes need `players.history` and `players.notes` (grade 2).

**Discord.** With a Discord ID, the profile shows the profile link and the account creation date (worked out from the ID). To also see the name and avatar, store a Discord bot token under **Moderation → Discord lookup and limits** (grade 3, `config.edit`). The token is encrypted in `players.json`, never shown again and never written to the audit trail. Lookups are cached for 24 hours and sent at most once per second.

**Older bridge.** When the `miojo-wardstone` resource is older than 0.3.0, the list and the profile say **update the resource**. List, message and kick keep working; the history is then keyed by name. Wardstone installs the new bridge when it starts; it is used once the game server restarts (or after `ensure miojo-wardstone`).

### History and moderation

The **Moderation** page (grade 2, `players.history`) searches players by current or past name, `accountId`, Discord or Steam ID, offline ones included, and lists the bans and the whitelist.

The history comes from the bridge's journal (joins, leaves and refused joins) and from the player list read every 2 seconds. The bridge keeps up to 2000 events in memory: if the panel is down and the resource restarts meanwhile, the sessions of that period are lost.

**Notes** (grade 2, `players.notes`): up to 1000 characters, 100 per player, seen by staff only and recorded in the audit trail.

**Bans** (grade 2, `players.ban`):

- The reason is required (up to 300 characters). Pick a duration in hours (1 to 87600) or permanent. Unbanning also needs a reason.
- The panel sends the list to the bridge, which keeps a copy in `data/miojo-wardstone/bridge-moderation.json` and refuses the join in `playerConnecting`, **even while the panel is down**. A banned player who is online is disconnected at once. The page shows whether the bridge already holds the current list.
- Matching: the `accountId` always counts. Steam and Discord IDs count when `players.bans.matchReportedIds` is `true` (default); since the client reports them, set `false` to ban by `accountId` only. Hardware and Epic IDs count only on bans that have none of the others. The IP is never used.
- With a 0.2.0 bridge there is no list on the bridge: a ban only disconnects the player now, and they can come back until the bridge is updated.
- **Why not `hmp-admin`:** its ban API needs an in-game administrator as the author, and the panel is not a player. `hmp-admin` bans keep working on their own; Wardstone bans do not show in the in-game `/admin`, nor the other way round.

**Whitelist** (grade 2, `players.ban`): turn it on or off under **Moderation**. Add a player from the history, or an `accountId`, Steam or Discord ID. While it is on, anyone not listed is refused on join, and anyone online who is not listed is disconnected.

### Inventory and Galleons

| Action | Minimum grade (default) |
|---|---|
| View inventory, purse and bank | 2 (`players.inventory.view`) |
| Give and remove items | 3 (`players.inventory.edit`) |
| Give and remove Galleons (purse or bank) | 3 (`players.money`) |

The bridge detects what runs on the server:

| Mode | When | What you can do |
|---|---|---|
| Foundations | `hmp-core` and `hmp-inventory` running | Persistent `hmp-inventory` items per character, offline too (only the pack's own items: game items and purse Galleons need the character online). With `hmp-banking`: balance, statement, credit and debit on the character's personal account (created if missing) |
| Native | no `hmp-inventory` | ArcaneMP's own inventory, **online players only**. It belongs to the connection and is erased when the player leaves; the panel warns about it. Install HMP Foundations to keep items |
| Unavailable | `hmp-inventory` without `hmp-core` | Nothing: native mode never touches an inventory that `hmp-inventory` controls |

- The bridge checks the item name (the `hmp-inventory` or game catalogue); the field suggests items as you type.
- The reason is required. Per-operation limits are `players.limits.maxItemAmount` (default 1000) and `players.limits.maxMoney` (default 100000); above `players.limits.confirmAbove` (default 1000) the panel asks for confirmation.
- Each operation carries a unique reference `wardstone:<uuid>`. Sending the same operation again (for instance after a network failure) does not apply it twice.
- Everything goes to the audit trail. Under **Notifications**, the `ban`, `unban`, `money` and `item` events tell your staff on Discord the player name, who acted and the reason (never IPs or IDs).

### Limitations

- Steam, Discord, Epic and hardware IDs come from the client and can be faked.
- Without `hmp-ui` a warning is a chat message: ArcaneMP has no server-side on-screen notice.
- Offline inventory only in Foundations mode and only for `hmp-inventory` items.
- No teleport, heal or freeze from the panel.

### Retention (privacy)

`players.retentionDays` (default 90, 1 to 3650) sets how long the history is kept. Players not seen within it are erased unless they have an active ban or are on the whitelist; for the others, older sessions and IPs go. Bans that ended longer ago go too. Clean-up runs when the panel starts and continuously while it runs. Tell players in the server's privacy policy that the panel keeps names, IDs, IPs and join times, and for how long (LGPD in Brazil, GDPR in Europe). The statistics keep only daily totals in `stats/daily.jsonl` (no names, IPs or IDs) for `stats.days` days (default 365), so `retentionDays` does not apply to them.

## Resources

Search by name or select **With problems**. Each entry shows version, dependencies and dependents. The log since startup determines whether a resource is running, stopped, failed at startup, crashed or has not loaded. Open the details for related logs. The last error requires `logs.view`.

1. Use **Find new (refresh)** for new folders. Resource actions need `resources.control` and a running server under control.
2. Check which dependent resources will also restart. Use `ensure` after editing `package.json`. A regular `restart` skips rereading the manifest. You can also `stop` or `start` a resource.
3. Allow up to 25 seconds for confirmation. The audit records actions. Only accounts with `console` see command output.

## Resource management

Beyond `ensure`/`restart`/`stop`/`start`, grade 3 can **turn a resource off** and upload a new one.

- **Turn off** (`resources.control`) moves `resources/<name>` to `resources-disabled/<name>` beside `resources/`; **Turn on** moves it back. The panel warns about the resources that depend on it. `miojo-wardstone` (the bridge) cannot be turned off. When Wardstone controls the game and it is running, turning off sends `stop <name>` first, and turning on only moves the folder: use the **Load** button (`ensure`) when you are ready. Otherwise the change applies at the next restart. Turned-off resources are listed on the page.
- **Upload a zip** (`resources.upload`, at most 50 MB, 200 MB unpacked, 5000 files). The zip must hold one folder (or `package.json` at its root) whose `package.json` has a `name` of up to 64 characters `[a-z0-9_-]` equal to the folder. Absolute paths, `..`, backslashes, links, devices, stream names (`:`), Windows reserved names and duplicated names are refused, and the CRC and sizes are checked. Nothing is loaded by itself. Replacing an existing resource needs an explicit confirmation and saves the old folder in `data/miojo-wardstone/resource-backups/` (the last 5). `miojo-wardstone` cannot be replaced. Wardstone's request timeout is 60 seconds, so a 50 MB upload needs about 7 Mbit/s.

A resource is code that runs on your game server: grant `resources.upload` only to people you trust with the machine.

## Configuration

Needs `config.view` to see and `config.edit` to change (both grade 3). **Both can run code on this machine** (a resource, a data file or an environment variable can change what the game server executes): keep them at grade 3.

- **Server folder** (Wardstone started on its own, grade 3 with `server.update` and `config.edit`): where the ArcaneMP server lives. With the game server stopped, pick a server found next to Wardstone or type a full local path; an empty or new folder goes to the Install page. Wardstone restarts itself to use it ([setup guide](setup.md#changing-the-server-folder)).
- **server.json** is edited as JSON and validated before it is written: `port` must be a number from 1 to 65535 (a string is refused), `maxplayers` from 1 to 128, and a `password` over 64 ASCII characters gives a warning. `"server-token"` is **never** shown: the page only says whether it is set, and **Set token** / **Remove token** are separate write-only actions (a token typed inside the text is refused). The write is atomic and the last 5 versions are kept in `data/miojo-wardstone/config-backups/`. **Changes apply at the next server restart.**
- **data/*.json** at the server root: one folder level, names `[a-z0-9_.-]+.json`, at most 1 MB, no links. The panel's own `data/miojo-wardstone` and anything outside `data/` cannot be opened. Files with `mysql` in the name, and values under keys that match `password`, `secret`, `token` or `key`, are shown masked; saving with the mask unchanged keeps the original value.
- **Server variables**: name, value and an optional *secret* flag, passed to the game server the next time Wardstone starts it. Secret values are encrypted in the data folder and never shown again (only replaced or removed). Names must match `[A-Z_][A-Z0-9_]{0,63}`; `MIOJO_WARDSTONE_*`, `NODE_*`, `LD_*`, `DYLD_*`, `PATH`, `SYSTEMROOT` and similar are refused.

The audit records which file or variable changed, never their content.

## Wardstone update

Needs `panel.update` (grade 3). Wardstone checks a feed every `updates.checkHours` hours (0 = never; **Check now** always works) and shows a banner when a newer version exists. Without an update available, the feed unpublished or unreachable shows only "feed unavailable".

- `updates.panelFeed` (default `https://miojo.dev.br/wardstone/latest.json`; HTTPS only, plain HTTP on this machine for tests) answers `{"version","zip":{"win-x64","linux-x64"},"urgent","notes"}`. The feed is not trusted: only the zip is, because its `SHA256SUMS` carries an Ed25519 signature checked with the key embedded in Wardstone (the same check as `Wardstone.exe verify`) and its signed `VERSION` file must be the announced version and newer than the running one. Downgrades and the same version are refused.
- `updates.panelMode`: `off`, `notify` (default: tells you and waits for the button) or `auto` (applies by itself when the game server is stopped, or at the next scheduled restart).
- It is applied **only with the game server stopped, or at the scheduled restart** (`auto`). Steps: download, verify, write the new executable beside the current one, rename the current one to `Wardstone.old.exe` (`wardstone.old` on Linux), move the new one into place, start it detached with the same arguments and folder, stop the old process (the game server is stopped cleanly first). The new process waits for the old one to end and keeps a deliberately stopped game server stopped. It keeps `.old` for a rollback until its second successful start, or 7 days, then deletes it. Everyone is signed out. On Windows, a Wardstone started from a console window (double click) reopens in a new console window; started without one (service, scheduled task) it runs detached with no window: use `Wardstone.exe stop` to stop it.
- A failure before the swap changes nothing. To go back (the new Wardstone does not start, or you prefer the previous version), stop Wardstone, delete `Wardstone.exe`, rename `Wardstone.old.exe` back to `Wardstone.exe` and start it. 0.4.x and 0.5.x use the same data files (the one exception, `stats.view` in `permissions`, is described in the [setup guide](setup.md)).
- Only the official executable started by itself (not by the resource) can update itself. A build from source shows "update manually".
- CLI: `Wardstone.exe self-update --check` only looks; `Wardstone.exe self-update` swaps the files while Wardstone is stopped.

## Logs

Needs `logs.view` (grade 2). Shows the server log file (`server.logFile`). A very large log is read in parts of up to 4 MB every 500 ms, so resource states can take a few seconds to appear after you open the panel. Lines longer than 16 KB are cut.

- Filter by text, resource, category and level (trace, debug, info, warning, error, critical).
- **Live** follows new lines as they arrive. **Load older lines** goes back in the file.
- If the tab is empty, check that `server.logFile` points to the right file.

## Console

With `console` you can send game commands to a child process or the attached Windows window. In observation mode you can only read the output.

1. Type a command, for example `status`, `ensure my-resource` or `refresh`.
2. Press **Run**. The panel shows the server's answer after it goes quiet (up to about 2.5 seconds).

- The words `quit`, `exit`, `stop` and `shutdown` are refused. Use the buttons in Overview to stop or restart.
- Keep commands to 500 characters. Each account has 30 requests per minute shared across console commands, resource actions and server controls.
- Commands are audited under your account. Never paste secrets.

## Audit

Needs `audit.view` (grade 3). A table of events from `data/miojo-wardstone/audit.jsonl`, newest first, with time, account, action, target, detail and result. Filter by account, action or target.

Review setup, logins, lockouts, logouts, console commands, crashes, restarts, resource actions, player messages, kicks, announcements and account changes. CLI changes appear as `cli:<system user>`. The audit records command and message text.

## Accounts

Needs `accounts.manage` (grade 3). Lists accounts with grade, status, 2FA, whether the password is temporary, and last login.

| Action | Result |
|---|---|
| **New account** | Choose a username, display name and grade. Send the temporary password privately. It appears once, expires in 48 hours and must be changed on first login. |
| **Grade** | Changes the grade. The account's sessions end |
| **New password** | Generates a new temporary password (48 hours) and ends the account's sessions |
| **Reset 2FA** | Removes the 2FA of the account. The person can set it up again |
| **Disable / Enable** | A disabled account cannot log in and its sessions end |
| **Remove** | Deletes the account. The audit keeps its past actions |

Usernames are 3–32 characters. Start with a lowercase letter or digit and use `a-z`, `0-9`, `.`, `_` or `-`. You can create or promote up to your grade. You can only manage accounts **below** your grade. Once someone reaches your grade, use the local CLI for further changes. Use **My account** for yourself.

## My account

Every account has this page. It shows your grade, your permissions and the connection (HTTPS or not).

- **Change password.** Needs the current password. It ends your other sessions.
- **2FA.** See below.
- **Log out.**

## Two-step verification (2FA)

An authenticator app is required from `security.require2faMinGrade` (default 3), or for everyone with `security.require2fa` enabled.

1. Follow the prompt during sign-in or select **My account → Set up 2FA**.
2. Add the displayed key as a time-based account in your authenticator app. On a phone you can use the link to open the app.
3. Enter the six-digit code and select **Enable**. This ends your other sessions. If rejected, check the phone clock and try the next code.

When optional, **Turn off 2FA** requires your current password. If you lose the phone, a higher grade with account access can use **Accounts → Reset 2FA**. For grade 3 or if nobody can help, use `Wardstone.exe account 2fa-reset <user>` locally, then sign in and enroll again.

## Command line (CLI)

Open Command Prompt in the server folder, beside the executable. In PowerShell use `.\Wardstone.exe`. On Linux replace `Wardstone.exe` with `./wardstone`. Use the same system account and data folder as the panel. Account commands work while the panel runs. Replace angle brackets and their contents with your values. The name in brackets is optional.

| Command | Effect |
|---|---|
| `Wardstone.exe account create <user> <grade 1-3> [name]` | Creates an account and prints a temporary password valid for 48 hours |
| `Wardstone.exe account list` | Lists grades, status, 2FA and last login |
| `Wardstone.exe account password <user>` | Prints a new temporary password and ends sessions |
| `Wardstone.exe account 2fa-reset <user>` | Removes 2FA so the owner can enroll again |
| `Wardstone.exe account grade <user> <grade>` | Sets grade 1, 2 or 3 |
| `Wardstone.exe account disable <user>` | Blocks sign-in and ends sessions |
| `Wardstone.exe account enable <user>` | Restores access |
| `Wardstone.exe account remove <user>` | Deletes the account |
| `Wardstone.exe account help` | Shows help |
| `Wardstone.exe stop` | Stops this panel and its child. An externally started game stays running. |
| `Wardstone.exe verify <zip or folder>` | Checks the release signature and hashes. Use the ZIP or a clean extracted release folder. |
| `Wardstone.exe self-update [--check]` | Looks for a Wardstone update (`--check`) or applies it, with the panel stopped |
| `Wardstone.exe --version` | Shows the version |

For example, `Wardstone.exe account create maria 2 Maria Silva` creates a grade 2 account. On Linux, `./wardstone account list` shows the result.

## Troubleshooting

Panel files below are in `data/miojo-wardstone/`.

| Problem | What to check |
|---|---|
| Lost password or setup code | Use `Wardstone.exe account password <user>`. Before the first account exists, use the current `setup-code.txt` instead. |
| Login refused | Wait for `login.lockMinutes` (default 15). A known browser can still try during an account lockout. An IP lockout still applies. A password reset invalidates browser recognition. |
| Session ended | Check `session.idleMinutes` and `session.maxHours`. Background refresh does not count as activity. A panel restart ends all sessions. |
| `accounts_busy` | Another update holds the account file lock. Wait a few seconds and retry. |
| `cannot listen` or certificate warning | Check port `40130` for conflicts. For HTTPS check TCP 80, the address and the [setup guide](setup.md). |
| `Unknown host` or `Request origin not recognised` | Check `allowedHosts` and the original host, port and protocol passed by your proxy. |
| `cannot start: config` | Fix the field named in `panel.log`. Check JSON syntax, the IP in `bind`, paired TLS paths, `https`, `security` and integer grades 1–3 in `permissions`. Restart the panel after edits. |
| Data folder cannot be made private | Use a folder owned by the service account on NTFS or ext4. Check its permissions. |
| Game fails to start | Check the executable beside Wardstone, then `panel.log` and `server-console.log`. After `server.autoRestartMaxPerHour` attempts, use **Start**. |
| Players unavailable | Check that the game and `miojo-wardstone` are running. Check the game log and matching `bridge.port` (default 40131). Restart both after a port change. |
| Windows console frozen | Press Esc in the game window to exit text selection. |
| Empty charts or missing restart | Wait for the first samples. A panel restart clears one-time schedules. |
