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

**Antivirus.** For 0.5.0, VirusTotal reports 0/69 detections for `Wardstone.exe` and 0/64 for the Linux binary and the ZIPs. The reports are linked on the download page. The 0.4 builds, which embedded Node.js, drew a false positive from Gridinsoft; the native 0.5.0 executable does not. A clean scan does not replace the `verify` check above.

## 2. Start the server

1. Stop ArcaneMP. Extract the verified executable into the folder containing `server.json`.
2. On Windows, put `Wardstone.exe` beside `ArcaneMPServer.exe` and double-click Wardstone. On Linux, put `wardstone` beside `ArcaneMPServer`, run `chmod +x wardstone` and then `./wardstone`.
3. Keep the Wardstone window open. It creates the private `data/miojo-wardstone/` folder, installs or repairs `resources/miojo-wardstone/` and starts ArcaneMP as its child. Ctrl+C stops the game before closing the panel.

If you double-click in the wrong folder, the window shows the path and “ArcaneMPServer.exe not found. Place Wardstone in the server folder. Press Enter to exit.” Press Enter, move the file and try again.

## 3. Create the first account

1. Find the **URL and setup code** in the large box in Wardstone's own window. The code works once for 60 minutes. While there are no accounts Wardstone replaces expired codes. The current code is also in `data/miojo-wardstone/setup-code.txt`.
2. Open that URL. For remote access wait for a trusted certificate. If access is local only, open `https://127.0.0.1:40130` on the server itself and confirm the address before accepting the local certificate.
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

- **No public IP detected.** Wardstone reports local access only and listens on `127.0.0.1` over HTTPS with the default configuration. Behind NAT or if detection picks the wrong address, set `https.publicIp` to your actual public IP and leave `https.domain` empty.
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

While issuance is pending or fails, Wardstone uses a provisional self-signed certificate without HSTS. The connection is encrypted, but the browser cannot verify the server. Check the certificate status in **Overview** with grade 3 and read `data/miojo-wardstone/panel.log`. Check DNS, forwarding and whether another program owns port 80. Wardstone retries automatically and applies new certificates without restarting.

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
