# Installing Wardstone

English · [Português (Brasil)](../pt-BR/instalacao.md) · [Español](../es/instalacion.md)

Start with a working ArcaneMP server on Windows x64 or Linux x64. Wardstone is one native executable (about 9 MB on Windows, 7 MB on Linux) with the web interface and the bridge built in. Node.js is not needed since 0.5.0. On Linux it needs glibc 2.28 or newer. Run it under the same ordinary user account as the game.

## 1. Check the download

1. Download the official `miojo-wardstone-<version>-win-x64.zip` or `miojo-wardstone-<version>-linux-x64.zip` from <https://miojo.dev.br/wardstone/>.
2. From the folder of an **independently trusted copy** of Wardstone, run the command below for your OS. Replace `<zip>` with the full path to the download, in quotes if it contains spaces.

   | System | Command |
   |---|---|
   | Windows (Command Prompt) | `Wardstone.exe verify <zip>` |
   | Linux | `./wardstone verify <zip>` |

3. Look for `OK` and exit code 0. Wardstone checks the Ed25519 signature in `SHA256SUMS.sig` and the SHA-256 hashes in `SHA256SUMS`. The ZIP also contains the executable, README, these guides, `VERSION` and the license with third-party notices. Stop if the check fails. A verifier from the same untrusted ZIP cannot establish its own authenticity.

Windows SmartScreen may warn because the EXE has no Authenticode signature. Only after verifying the official download, choose **More info → Run anyway** if Windows offers it. Leave SmartScreen enabled.

**Antivirus.** Every release is scanned on VirusTotal (0.6.0: 0/68 for `Wardstone.exe`, 0/64 for the Linux binary, 0/66 and 0/67 for the ZIPs). The reports are linked on the download page. The 0.4 builds, which embedded Node.js, drew a false positive from Gridinsoft; the native 0.5.0 executable does not. A clean scan does not replace the `verify` check above.

## 2. Start the server

1. Stop ArcaneMP. Extract the verified executable into the folder containing `server.json`.
2. On Windows, put `Wardstone.exe` beside `ArcaneMPServer.exe` and double-click Wardstone. On Linux, put `wardstone` beside `ArcaneMPServer`, run `chmod +x wardstone` and then `./wardstone`.
3. Keep the Wardstone window open. It creates the private `data/miojo-wardstone/` folder, installs or repairs `resources/miojo-wardstone/` and starts ArcaneMP as its child. Ctrl+C stops the game before closing the panel.

If you double-click in a folder that is neither an ArcaneMP server nor empty, Wardstone does not touch it: the window shows the path and the first item that does not belong there, and the panel opens on the **Install** page at step 1, **Server folder**, to choose the right one (see below).

### Starting from an empty folder (no ArcaneMP yet)

Since 0.6.0 Wardstone can install ArcaneMP for you.

1. Put the verified `Wardstone.exe` (or `wardstone`) in an empty folder, for example `C:\ArcaneMP` or `/opt/arcanemp` owned by an ordinary user. The folder may also hold the rest of Wardstone's ZIP (`README.md`, `LICENSE`, `docs/`, `VERSION`, `SHA256SUMS*`) and an ArcaneMP layout you prepared (`server.json`, `resources/`, `data/`, `logs/`). Wardstone never fills a folder it does not recognise: with anything else there, it asks for the server folder in step 1.
2. Double-click it (Linux: `chmod +x wardstone` and `./wardstone`). The window says it is in **install mode** and where ArcaneMP will come from; the game is not started.
3. Create the grade 3 account with the setup code (section 3 below). The panel opens **Install ArcaneMP**, in three steps; each one appears once the previous one is done.
4. **Step 1, Server folder.** By default it is Wardstone's own folder. Wardstone also looks for `ArcaneMPServer.exe` (Linux `ArcaneMPServer`) in its folder and up to three levels of subfolders (for example the official ZIP extracted as `ArcaneMP-1.18.2/server/`) and lists what it finds, the first one pre-selected; you can also type another full path. A folder with an ArcaneMP server is adopted as it is (no install; the server starts as usual), an empty or new folder (created on the spot) gets the install, and a folder with anything else is refused with the name of the first item that does not belong. Only full local paths are accepted: no network shares (`\\server\share`), `\\?\` or device paths, URLs or links (symlinks, junctions). Choosing a folder saves it as `server.path` in `data/miojo-wardstone/config.json` and **Wardstone restarts itself** to use it: the page reloads when it is back, and you sign in again. Wardstone's own data (`data/miojo-wardstone/`) stays next to `Wardstone.exe`.
5. **Step 2, Server token (required).** Open <https://mafiahub.dev/dashboard/servers/new>, accept the mod's server hosting terms, fill in the server name, region, language, logo, links (Discord, website), public IP and port, then copy the key it generates, paste it and click **Save token**. Name, region, language, logo and Discord stay in MafiaHub's dashboard, not in `server.json`. The token goes into `server.json` (`server-token`; a minimal `server.json` is created if there is none yet) and is never shown again: the page only says it is set, with **Change token**. It lists the server in the public list and gives the resource packages a key of their own. The install is refused without it.
6. **Step 3, Install.** Check the **version found** and the **source**. Wardstone downloads the latest ArcaneMP release straight from the official API (`api.mafiahub.dev`, stable channel) at install time. Wardstone does not host, bundle or redistribute ArcaneMP. Only the three server files of your platform are downloaded; the game client is never downloaded or stored.
7. Fill in the basic settings. They go into `server.json` before the first start, with every key the game requires (`host`, `port`, `map`, `maxplayers`, `server-token`, `password`, `mod.curseforge.mods`): game port (default 27015, UDP and TCP), maximum players (1–128, the game's default is 32), password (optional, up to 64 ASCII characters), required CurseForge mods (project ids, optional).
8. Open the ports shown on the page (Wardstone never opens the firewall itself and must not run as administrator): UDP and TCP of the game port, TCP 27017 only if a resource serves the launcher API, TCP 40130 for the panel and TCP 80 for the certificate. The page gives `netsh advfirewall` commands tied to `ArcaneMPServer.exe` and `Wardstone.exe` (Windows) or `ufw` commands (Linux).
9. Click **Install**. Wardstone downloads into a stage folder inside `data/miojo-wardstone/`, writes `server.json` (keeping the token), then places the files with `ArcaneMPServer.exe` last. If anything fails, what was placed is removed, `server.json` goes back to what it was and the stage is deleted.
10. Click **Start server**. From now on Wardstone works as in section 2, and new ArcaneMP releases arrive through **Updates**.

On Linux the ArcaneMP server needs glibc 2.38 or newer (Ubuntu 24.04, Debian 13 or newer); the page warns when the machine has less.

### Changing the server folder

Under **Configuration**, **Server folder** (grade 3 with `server.update` and `config.edit`, only with Wardstone started on its own, not by the resource) shows the current folder and, with the game server stopped, the same chooser as step 1. Wardstone saves the choice and restarts itself; after the restart every part uses the new folder (`server.json`, `resources/miojo-wardstone`, `.database`, HMP Foundations, updates, logs, disk readings). Choosing Wardstone's own folder again clears `server.path`. The restarted Wardstone runs in the background, like after a Wardstone update. The settings of the database Wardstone runs (`data/miojo-wardstone/database.json`) belong to Wardstone, not to the folder: when switching between two servers that each have their own `.database`, check the database after the switch.

### HMP Foundations and the database

HMP Foundations is the official pack of `hmp-*` resources (accounts, characters, inventory, admin and more); it needs a MySQL/MariaDB database. On the Install page the box **Also install HMP Foundations + database** is ticked by default and runs right after ArcaneMP. On a server that is already installed but has no `hmp-*` resource, the Overview shows a link and the **Install** page offers **Install HMP Foundations + database** (grade 3 with `server.update` and `config.edit`, server stopped, one operation at a time).

- **Where it comes from.** Wardstone downloads the latest HMP Foundations release straight from its official GitHub page (<https://github.com/arcane-mp/foundations/releases>) at install time, and only one whose `COMPATIBILITY.md` supports the installed ArcaneMP (same major line, not older than the host version it names; otherwise it tries older releases). On Windows the database is MariaDB: the no-installer ZIP (winx64) of the newest stable LTS series, downloaded at install time from the MariaDB Foundation's official site (<https://downloads.mariadb.org/rest-api/mariadb/>) and checked against the SHA-256 that site publishes before anything is unpacked (the file itself may come from a mirror the MariaDB Foundation picks). Wardstone does not host, bundle or redistribute HMP Foundations or MariaDB.
- **What it does.** Steps shown on the page: download HMP Foundations, download MariaDB, initialize the database, create the database and its user, write the configuration. Only the `resources/hmp-*` the pack lists go to `resources/`; the example configs of the pack's `examples/config/data` that are missing go to `data/` (existing ones are kept); `data/hmp-mysql.json` is written with the generated password and made readable only by the account that runs Wardstone. Gamemodes (`hmp-gamemodes-*.zip`) are not installed. A server that already has an `hmp-*` resource, a `data/hmp-mysql.json` or a `.database` folder is refused. If anything fails, what this run created is removed (resources, config files, the `.database` folder, variables); the data of a database that was already there is never touched.
- **Where the database lives (Windows).** `<server>\.database\mariadb` (programs), `<server>\.database\data` (data) and `<server>\.database\my.ini`. It listens only on `127.0.0.1`, port 3307 or the next free one. Database `hogwartsmp`, user `hogwartsmp` (at `localhost` and `127.0.0.1`). Wardstone starts it before the game and waits until it answers, stops it with `mariadb-admin shutdown` after the game stops and when the panel closes, and reuses it when it is still running after the panel was killed. The Overview shows whether it is running.
- **Passwords.** Root's password is random, kept encrypted in `data/miojo-wardstone/database.json` (with `master.key`) and never shown. The game user's password is in `data/hmp-mysql.json`, which the game reads. Passwords reach the MariaDB programs through a private option file or standard input, never a command line.
- **First admin.** Wardstone keeps a random `HMP_ADMIN_BOOTSTRAP_SECRET` as a secret server variable (**Configuration › Environment**), plus the pack's safe defaults `HMP_ADMIN_REQUIRE_VERIFIED=true` and `HMP_ADMIN_UNSAFE_ASSERTED_BANS=false` when they are not set yet. The page shows the secret once: in the game, type `/admin` and paste it into the masked field; it gives admin rights for that session only. Give your staff real admin groups, then remove the variable.
- **Backup.** With the server stopped, copy the whole `.database` folder. While it runs: `.database\mariadb\bin\mariadb-dump.exe --host=127.0.0.1 --port=3307 --user=hogwartsmp --password --single-transaction --result-file=hogwartsmp-backup.sql hogwartsmp` (the password is in `data/hmp-mysql.json`; use the port shown on the Overview). Keep `data/hmp-*.json` too. Wardstone does not back up the database by itself.
- **Turning it off.** Stop the server: the database stops with it. To stop using the managed database, close Wardstone, delete `data/miojo-wardstone/database.json` and point `data/hmp-mysql.json` at another MySQL/MariaDB; after a backup, the `.database` folder can go.
- **Linux.** Wardstone does not download a database. After placing the resources and writing `data/hmp-mysql.json` (port 3306) it shows the MariaDB/MySQL programs it found and the commands to run (`apt install mariadb-server` and the SQL that creates the database and the user with the generated password). Run them and click **Done, continue**; Wardstone then tries the user with the system's `mariadb`/`mysql` client when there is one. The system service starts and stops the database.
- **Later HMP Foundations releases** are not installed automatically: only the first install is done here.

## 3. Create the first account

1. Find the **URL and setup code** in the large box in Wardstone's own window. The code works once for 60 minutes. While there are no accounts Wardstone replaces expired codes. The current code is also in `data/miojo-wardstone/setup-code.txt`.
   When you double-click the executable, Wardstone opens the browser with the code already filled in (set `MIOJO_WARDSTONE_OPEN_BROWSER=0` to turn this off). On a PC without a public IP the URL is `http://127.0.0.1:40130`, with no certificate warning.
2. Open that URL. For remote access wait for a trusted certificate: the provisional one, which makes the browser warn, only lasts the first minutes while Let's Encrypt issues the real one (longer if port 80 is blocked).
3. Enter the code and create the grade 3 account. Choose a password of 12–128 characters with at least six distinct characters and no username. By default you must add Wardstone to an authenticator app and enter its six-digit code.

The setup code stays out of `logs/hogwarts-mp.log` and `panel.log`. Protect the terminal and any captured output, including service logs.

## 4. Set up HTTPS and the firewall

| TCP port | Who needs access |
|---|---|
| `40130` | Staff browsers over HTTPS. Restrict access to staff addresses where possible. |
| `80` | Everyone on the internet for automatic issuance and renewal. Wardstone serves only the Let's Encrypt HTTP-01 challenge here and redirects other normal requests to HTTPS. |
| `40131` | The local bridge on `127.0.0.1`. Never forward it. |

Check the machine firewall, hosting provider and router. Behind NAT, forward public TCP 80 and the panel port to the server. Change `https.httpPort` only if external port 80 maps to a different local port. On Linux, run `sudo setcap cap_net_bind_service=+ep ./wardstone` in the server folder to let Wardstone use port 80 as a normal user. The capability belongs to the `wardstone` file itself (never to `node`, which 0.5.0 does not use), so apply it again after every update or replacement of the file.

Edit `data/miojo-wardstone/config.json` and restart Wardstone. With the defaults, the executable detects a public IP and requests a certificate for it (about six days, renewed automatically). Choose the settings that match your network.

- **No public IP detected.** With the default configuration Wardstone reports local access only and serves plain HTTP at `http://127.0.0.1:40130`, reachable only from the machine itself; browsers treat `127.0.0.1` as secure, so there is no certificate warning. For remote access behind NAT (with the ports forwarded) or if detection picks the wrong address, set `https.publicIp` to your actual public IP and leave `https.domain` empty, then restart: Wardstone then requests a Let's Encrypt certificate.
- **Domain.** Point the DNS record at your server. Set `https.domain` to the hostname alone. It takes precedence over the IP. The optional `https.email` is the contact address for Let's Encrypt.

This example uses a domain and a daily restart at 06:00 local time. Replace the example name and email, merge the relevant settings into your file and keep the rest. An empty `allowedIps` allows all addresses.

```json
{
  "port": 40130,
  "https": {
    "mode": "auto",
    "domain": "panel.example.com",
    "publicIp": "",
    "email": "admin@example.com"
  },
  "security": { "require2faMinGrade": 3, "allowedIps": [] },
  "schedule": { "restartTimes": ["06:00"], "warnMinutes": [15, 5, 1] }
}
```

### If the browser warns

Only with HTTPS (public IP or domain): while issuance is pending or fails, Wardstone uses a provisional self-signed certificate without HSTS. Normally this lasts only the first minutes; it stays while port 80 is blocked. The connection is encrypted, but the browser cannot verify the server. Check the certificate status in **Overview** with grade 3 and read `data/miojo-wardstone/panel.log`. Check DNS, forwarding and whether another program owns port 80. Wardstone retries automatically and applies new certificates without restarting.

Let's Encrypt enforces issuance quotas for each IP or name. Wardstone reuses a valid saved certificate. For tests set `https.acmeDirectory` to `https://acme-staging-v02.api.letsencrypt.org/directory`. Browsers do not trust staging certificates. Restore `https://acme-v02.api.letsencrypt.org/directory` and restart for production. To start over, stop Wardstone, back up the private data and delete **only** `data/miojo-wardstone/https/` before restarting. This discards the saved ACME account and certificates.

### Your own certificate or reverse proxy

- **PEM files.** Set both `tls.cert` and `tls.key` to the certificate chain and private key paths, relative to the config folder or absolute. Wardstone switches to manual HTTPS automatically (`https.mode` set to `"manual"`). Wardstone reloads changed files.
- **Local HTTPS reverse proxy.** Clear both TLS paths. Set `bind` to `"127.0.0.1"`, `https.mode` to `"off"` and `trustProxy` to `true`. Forward to `http://127.0.0.1:40130`, preserve the original `Host` and set `X-Forwarded-Proto` to `https` and `X-Forwarded-For` to the client address. Plain HTTP on a public bind prevents startup.

**Only enable `trustProxy` on a machine where no other user can run programs.** Any local program could claim another client address and bypass `security.allowedIps` or per-IP lockouts.

## Other ways to start

After the bridge is installed, starting ArcaneMP directly lets the resource start Wardstone in the background or reconnect to it. Windows supports control through the game console window. Linux starts in observation mode. **Take control** restarts the game and disconnects players. See [control modes and security](how-it-works.md).

For unattended startup, use a dedicated ordinary account. Wardstone logs a warning and alerts grade 3 users when running as Administrator, SYSTEM or root.

- **Windows Task Scheduler.** Create a startup task that runs the full path to `Wardstone.exe` with the server folder in **Start in**. Leave highest privileges off.
- **Windows service (NSSM).** `nssm install Wardstone "C:\path\to\server\Wardstone.exe"`, then `nssm set Wardstone AppDirectory "C:\path\to\server"` and `nssm set Wardstone ObjectName .\<account> <password>` for the ordinary account. Point NSSM at `Wardstone.exe` itself, never at `node.exe` (0.5.0 has no Node). Set `AppStopMethodConsole` above `server.stopTimeoutSeconds` so the game stops cleanly. A self-update replaces the file in place, so the service keeps working.
- **Linux systemd.** Set `User=` to the server account, `WorkingDirectory=` to the server folder and `ExecStart=` to the absolute path of `wardstone`. Use `Restart=on-failure` and `TimeoutStopSec=` longer than `server.stopTimeoutSeconds` (30 seconds by default). `AmbientCapabilities=CAP_NET_BIND_SERVICE` can grant port 80 access instead of `setcap`.

## Players and moderation

The player history, bans and inventory (see the [usage guide](usage.md#players)) need bridge 0.3.0 or newer. Updating Wardstone installs the new bridge; restart the game server (or run `ensure miojo-wardstone`) to load it. The defaults sit in the `players` section of `config.json`, read when the panel starts:

```json
"players": {
  "retentionDays": 90,
  "limits": { "maxItemAmount": 1000, "maxMoney": 100000, "confirmAbove": 1000 },
  "bans": { "matchReportedIds": true }
}
```

Tell players in the server's privacy policy what the panel keeps and for how long (`retentionDays`).

## Updates and backups

1. Verify the new ZIP, warn players and stop the game and Wardstone. See [commands and recovery](usage.md).
2. Back up all of `data/miojo-wardstone/` privately. Restore `accounts.json` and `master.key` together to keep 2FA working.
3. Replace the executable, reapply `setcap` if used and start Wardstone. It restores missing or changed bridge files from the embedded copy.

### Coming from 0.4.x and going back

0.5.0 reads and writes the same data files as 0.4.x: accounts, 2FA, remembered browsers, encrypted webhooks and variables, player history, bans and certificates carry over unchanged. Everyone signs in again (as after any restart).

- **Self-update.** With `updates.panelMode` `notify` or `auto`, 0.4.x installs 0.5.0 itself once the update feed announces it. You can also replace the executable by hand (see above). The previous executable stays as `Wardstone.old.exe` (`wardstone.old` on Linux) until the second successful start of the new one, or for 7 days.
- **Back to 0.4.x.** Stop Wardstone (`Wardstone.exe stop`), delete `Wardstone.exe`, rename `Wardstone.old.exe` to `Wardstone.exe` and start it. Without the `.old` file, extract `Wardstone.exe` from the official 0.4.x ZIP instead (verify it first). On Linux reapply `setcap`. The data folder needs nothing, with one exception: if you added `stats.view` to `permissions` in `config.json` (the default file does not have it), remove that line first, because 0.4.x refuses unknown permissions. The `stats` section and the `stats/` folder are ignored by 0.4.x.
- **Running from the source tree** (`node dist/painel.js`, `start.cmd`/`start.sh`, a service pointing at `node.exe`) ends with 0.5.0: use the release executable. Move the old `data/` folder of the source tree to `data/miojo-wardstone/` beside the executable (or point `MIOJO_WARDSTONE_DATA` at it), point the service at `Wardstone.exe`/`wardstone` and move `setcap` from `node` to `wardstone`. Developers build with `cargo build --release` in `rust/` (see `rust/README.md`); the old Node server code in `panel/src/server` is frozen.
