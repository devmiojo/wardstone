# How Wardstone works

English · [Português (Brasil)](../pt-BR/como-funciona.md) · [Español](../es/como-funciona.md)

Wardstone runs on the same machine as your [ArcaneMP](https://docs.arcane.mp) game server. Staff use a browser over HTTPS, normally on port `40130`. Players need no panel account or extra download. See [installation](setup.md) and [daily use](usage.md).

## Who starts the game?

**Start Wardstone first** for full control. The standalone executable uses its own folder, the platform's ArcaneMP executable and automatic startup, overriding `server.path`, `server.executable` and `server.autoStart`. It still uses `server.args` and your restart settings. It checks the installed bridge files against the embedded copies before starting the game.

| Mode in Overview | How it works |
|---|---|
| Child | Wardstone starts ArcaneMP, reads its output and sends commands through standard input. Closing the panel with Ctrl+C or `Wardstone.exe stop` also stops this child. |
| Attached (Windows) | If you start ArcaneMP yourself, Wardstone types commands into the server window. Console follows the log. Restart opens a new window with the same executable, arguments and folder. Use **Stop** or type `quit`. Closing the window can count as a crash. |
| Observe (Linux) | When you start ArcaneMP yourself, players, messages, kicks, logs and charts work. Console commands, resource actions, stop and restarts need **Take control**. Wardstone tries to warn players, sends SIGTERM, then SIGKILL if the timeout expires, and starts the game as a child with the same arguments and folder. Players disconnect. |

Direct startup needs the installed `resources/miojo-wardstone/` bridge. It starts Wardstone in the background or reconnects to the running panel. Until setup, it repeats the first-access box every five minutes. Without an interactive terminal it shows the private file path and keeps the code out of the game log. Protect `panel-output.log`, which captures the detached panel's output.

Stopping Wardstone leaves an externally started game running. Stopping the game leaves Wardstone available. After a crash, `server.autoRestart` allows up to three attempts per hour by default with a five-second delay. On Linux, a recovery from observation mode starts a child.

## Where the information comes from

- **Resources and logs.** Wardstone reads `package.json` in each resource and follows `logs/hogwarts-mp.log` (`server.logFile`) for state changes and errors. It controls resources through the game console.
- **Resource performance.** Only if the server has a `resmon` command, read from its console (see [Using Wardstone](usage.md#resource-performance)).
- **Players and world.** The server-only bridge supplies players, chat, kicks, world time, weather and script lag. Since 0.3.0 it also keeps a journal of joins and leaves, enforces bans and the whitelist in `playerConnecting` and, when HMP Foundations runs, reads characters, inventories and bank accounts. Without it, these features and restart warnings are unavailable. The panel can still measure process memory and CPU.
- **Local connections.** The bridge listens on `127.0.0.1:40131` by default. A child receives the key through its environment. A server started directly uses `bridge.key` from the private folder. Requests are signed with HMAC-SHA256 and accepted only once within 30 seconds. Replies carry a signed proof. The shared key never travels over HTTP. The local panel control port uses the same checks.

## Private data

Each server needs its own ports and `data/miojo-wardstone/` folder (`MIOJO_WARDSTONE_DATA` can override it). At every start Wardstone enforces Linux mode `0700` or a Windows ACL restricted to the current user, Administrators and SYSTEM. If it cannot make the folder private, the panel refuses to start.

| File or folder | Purpose |
|---|---|
| `config.json` | Settings, read at startup |
| `setup-code.txt` | Single-use code for the first account, valid for 60 minutes |
| `accounts.json`, `master.key` | Account records and the key protecting 2FA secrets and HTTPS private keys |
| `bridge.key`, `panel.lock` | Shared signing key and running panel information |
| `https/` | ACME account, certificates and encrypted keys |
| `notifications.json` | Staff webhooks and the status webhook (addresses encrypted), alert rules, the status message id |
| `players.json` | Player history (names, IDs, IPs, sessions), notes, bans, whitelist and the Discord bot token (encrypted), erased per `players.retentionDays` |
| `bridge-moderation.json` | The copy of bans and whitelist the bridge uses even while the panel is down |
| `audit.jsonl`, `samples/` | Action history and chart samples |
| `stats/` | `daily.jsonl`: one line of totals per day for the Statistics page (no names, IPs or IDs), kept `stats.days` days |
| `environment.json`, `config-backups/`, `resource-backups/`, `versions/` | Server variables (secret values encrypted), the last copies of files edited under Configuration, replaced resources and the versions saved by ArcaneMP updates |
| `panel.log`, `server-console.log` | Panel diagnostics and recorded game console |

## Who can sign in?

- **Passwords.** Wardstone stores salted scrypt hashes. Use 12–128 characters, at least six distinct characters, and exclude the username even with different capitalization. Temporary passwords expire in 48 hours.
- **2FA.** An authenticator app is required from `security.require2faMinGrade` upward (default 3). Set it to `0` to disable the grade rule. `security.require2fa: true` requires 2FA for everyone. Wardstone encrypts the secrets with AES-256-GCM.
- **Failed attempts.** By default, five failures in 15 minutes trigger a 15-minute lockout. Counts are separate for each IP and username (`login.attempts`, `login.windowMinutes`, `login.lockMinutes`).
- **Known browser.** After a full sign-in, a signed cookie lets that browser try the same account during an account lockout. IP lockouts, passwords and 2FA still apply. A password reset invalidates the cookie.
- **Sessions.** Sessions end after 30 idle minutes or 12 hours by default. Live updates do not count as activity. Restarting Wardstone signs everyone out.
- **Access rules.** `security.allowedIps` accepts IPv4, IPv6 and CIDR ranges. An empty list allows everyone. `allowedHosts` restricts accepted host names. For changes, the browser origin must match the host. `permissions` sets the minimum grade per action. Only a higher grade with `accounts.manage` can manage an existing account. For equal grades use the [local CLI](usage.md).

## API tokens and automation

In **My account → API tokens**, choose a name, the minimum permissions and an optional expiration. Creation requires `tokens.manage` (grade 3 by default). Each account can have up to 20 tokens. Blank IPs allow only `127.0.0.1` and `::1`. For remote use, specify IPs or CIDR ranges and use HTTPS. The panel’s IP and Host rules still apply.

Copy the token once into a private file. With the `console` permission, run `Wardstone.exe console "ensure test-res" --token-file token.txt` on the panel machine, or set `MIOJO_WARDSTONE_TOKEN` and omit the file option. Never pass the secret as an argument. On Linux use `./wardstone`. Scripts can also send JSON to `POST /api/console` with `Authorization: Bearer <token>` and `{"command":"ensure test-res"}`.

A token works without a browser session or 2FA and is limited by its creator’s current permissions. Only a hash of the secret is stored in `tokens.json`. Revoke your tokens on the same page. Grade 3 can revoke anyone’s tokens.

## What leaves this machine

Wardstone makes only these outgoing connections, all over HTTPS and only when the feature is in use:

- **Discord webhooks** (`discord.com`, `ptb.`/`canary.` and `discordapp.com`), only after you add one under **Notifications**: the event messages for your staff and the public status message. They carry the event, the server name you chose, player counts and a few details such as the version, a resource name or a drive letter (`C:` or `/`). They never carry `config.json`, keys, session or webhook addresses, player IPs or identifiers, chat or console output. Moderation events carry the player name, who acted and the reason. Link buttons come only from what you typed. The webhook address itself is stored encrypted and is sent only to Discord.
- **Discord API** (`discord.com/api/v10/users/<id>` and `cdn.discordapp.com`), only if you store a bot token under **Moderation**: when a profile with a Discord ID is opened, to show the name and avatar. It carries only that ID and the token.
- **MafiaHub release API** and its download storage, for the ArcaneMP update check, updates and the first install from an empty folder (only the server files).
- **GitHub** (`api.github.com`, `github.com` and its download hosts `release-assets.githubusercontent.com` / `objects.githubusercontent.com`), only when you install HMP Foundations: the release list and the pack ZIP.
- **MariaDB Foundation** (`downloads.mariadb.org` and the https mirror it redirects the download to), only when you install HMP Foundations on Windows: the release list and the MariaDB ZIP, checked against the SHA-256 the API publishes.
- **Wardstone update feed** (`updates.panelFeed`, `miojo.dev.br` by default) and the download address it announces, to check for and fetch a new Wardstone. Turn it off with `updates.panelMode: "off"`.
- **Let's Encrypt**, for the certificate (`https.mode: "auto"`).

Reading resource performance sends the commands `help` and `resmon` to the game server's console (local pipe, nothing leaves the machine) and only when Wardstone started that server itself.

## Integrity and scope

**Unofficial / modified build** appears if the release signature built into the executable is missing or does not match the file. The signature covers the whole executable, including the web UI and the bridge, so a build you compile yourself has none. The console and audit also record the warning. This safety check never blocks use and provides no DRM. A modified verifier could hide the warning. Verify the ZIP with an independently trusted copy before entering credentials.

Wardstone manages one server. Apart from the first install of ArcaneMP, HMP Foundations and its database (and starting and stopping that database), it does not update mods, edit game files (apart from `server.json`, `data/*.json`, server variables and resource folders in the configuration pages), manage the database or ban players.

## License

© 2026 miojo.dev.br. All rights reserved. The [license](../../LICENSE) allows free use on your own servers, including commercial servers. Keep all copyright notices and **Wardstone by miojo.dev.br** visible and intact. Share only complete, unmodified official releases, free of charge, with a link to [miojo.dev.br](https://miojo.dev.br/). Modification, rebranding, resale and other redistribution are prohibited.

Wardstone is independent and has no affiliation with or endorsement from ArcaneMP, MafiaHub, Hogwarts Legacy or Warner Bros. (WB).
