# Wardstone by miojo.dev.br

Wardstone is a free web panel for [ArcaneMP](https://docs.arcane.mp), the multiplayer mod for Hogwarts Legacy. Start Wardstone and it runs the game server for you. From a browser you can monitor performance and player statistics, schedule restarts, use the console, manage resources and players (profile, history, notes, bans, whitelist and, with HMP Foundations, inventory and Galleons), review the audit trail and give staff separate accounts. The panel, Discord alerts and in-game messages are available in 12 languages: English, Português (Brasil), Español, Deutsch, Nederlands, Français, Italiano, Magyar, Polski, ไทย, Türkçe and Norsk. The guides below are in English, Portuguese and Spanish.

## Quick start

1. Download the official `win-x64` or `linux-x64` release ZIP from <https://miojo.dev.br/wardstone/>. **Before running the download**, use an independently trusted copy of Wardstone to check it. Run `Wardstone.exe verify <zip>` in Command Prompt or `./wardstone verify <zip>` on Linux, replacing `<zip>` with the archive path. Continue only on `OK` (exit code 0). Windows SmartScreen may warn because the EXE has no Authenticode signature. Every release is scanned on VirusTotal; the report for each file is linked on the download page.
2. Stop ArcaneMP. Extract `Wardstone.exe` next to `ArcaneMPServer.exe` or `wardstone` next to `ArcaneMPServer`. Nothing else to install: since 0.5.0 Wardstone is one native executable (about 9 MB on Windows, 7 MB on Linux) with the UI and the bridge built in. Node.js is no longer needed.
3. Double-click `Wardstone.exe` or run `chmod +x wardstone` and `./wardstone`. Wardstone secures `data/miojo-wardstone/`, installs or repairs `resources/miojo-wardstone/` and starts ArcaneMP as a child process.
4. Open the URL in Wardstone's first-access box. Use the single-use code within 60 minutes to create the grade 3 account and set up two-factor authentication (2FA) with an authenticator app. Keep the window open. Ctrl+C stops the child before closing the panel.

The panel listens on TCP **40130**. If no public IP is detected (a PC behind NAT), the default is local access only over plain HTTP at `http://127.0.0.1:40130`, which browsers open without a certificate warning. On a machine with a public IP (a VPS) or with `https.publicIp` or `https.domain` set in `data/miojo-wardstone/config.json`, the panel uses HTTPS with a Let's Encrypt certificate: keep TCP **80** open to the internet for it. A provisional self-signed certificate, which triggers a browser warning, appears only for the first minutes while Let's Encrypt issues the certificate, or while port 80 is blocked. Wait for the trusted certificate before signing in remotely.

**Unofficial / modified build** means the signed check of the embedded code and files failed or was unavailable. The warning appears in the UI, console and audit trail. It never blocks use. Check the ZIP with a trusted copy before entering credentials.

## Starting from an empty folder

No ArcaneMP server yet? Since 0.6.0, put `Wardstone.exe` (or `wardstone` on Linux) in an empty folder and double-click it. Wardstone starts in **install mode**: create the grade 3 account with the setup code as above, and the panel opens the **Install ArcaneMP** page, in three steps. **1. Server folder:** Wardstone's own folder by default; it also lists the ArcaneMP servers it finds in its folder and up to three levels below (for example an extracted official ZIP), or you type another full local path. An existing server is adopted, an empty or new folder gets the install, anything else is refused; Wardstone saves the choice (`server.path`) and restarts itself. Placed in a folder with something else, Wardstone no longer exits: it opens on this step. **2. Server token (required):** created at <https://mafiahub.dev/dashboard/servers/new> (name, region, language and logo stay in MafiaHub's dashboard); it is saved in `server.json` and never shown again. **3. Install:** the version it found and where it comes from, `server.json` (port, maximum players, password, required CurseForge mods), the firewall ports with ready-to-copy commands, and one click. Then **Start server** and you are on the normal panel; later releases arrive through **Updates**. The server folder can be changed later under **Configuration** (game server stopped; Wardstone restarts).

Wardstone downloads the latest ArcaneMP release straight from the official API (`api.mafiahub.dev`, stable channel) at install time. Wardstone does not host, bundle or redistribute ArcaneMP. Only the three server files are downloaded; the game client is never downloaded or stored.

The box **Also install HMP Foundations + database** (ticked by default; also offered later on a server without `hmp-*` resources) installs the official `hmp-*` resource pack and its database right after the server. Wardstone downloads the latest HMP Foundations release straight from its official GitHub page (<https://github.com/arcane-mp/foundations/releases>) at install time, only one that supports the installed ArcaneMP. On Windows the database is MariaDB, downloaded at install time from the MariaDB Foundation's official site (<https://downloads.mariadb.org>) and checked against the SHA-256 it publishes; it lives in `.database/` (programs in `mariadb/`, data in `data/`), listens only on `127.0.0.1` (port 3307 or the next free one) and Wardstone starts it before the game and stops it after. Root's password is kept encrypted in `data/miojo-wardstone/database.json`; the game user's is in `data/hmp-mysql.json`. On Linux Wardstone shows the `apt` and SQL commands to run instead. Wardstone does not host, bundle or redistribute HMP Foundations or MariaDB. Backup: copy `.database/` with the server stopped, or run `mariadb-dump` (see the setup guide); stop the server and the database stops too. Details in [docs/en/setup.md](docs/en/setup.md#hmp-foundations-and-the-database).

If the folder holds anything that is not Wardstone's (another game's server, a half install, a Downloads folder), Wardstone does not install there: the panel opens on the **Server folder** step, names the item it found and lets you pick an existing server or another, empty folder.

## Documentation

These guides are in the project tree and in the ZIP (`docs/`). The ZIP contains the executable, this README, the guides, `VERSION`, the license with third-party notices, `SHA256SUMS` and `SHA256SUMS.sig`.

| Language | Installation | Security and control modes | Daily use and recovery |
|---|---|---|---|
| English | [Setup](docs/en/setup.md) | [How it works](docs/en/how-it-works.md) | [Usage and CLI](docs/en/usage.md) |
| Português (Brasil) | [Instalação](docs/pt-BR/instalacao.md) | [Como funciona](docs/pt-BR/como-funciona.md) | [Guia de uso e CLI](docs/pt-BR/guia-de-uso.md) |
| Español | [Instalación](docs/es/instalacion.md) | [Cómo funciona](docs/es/como-funciona.md) | [Guía de uso y CLI](docs/es/guia-de-uso.md) |

## Releases

This repository holds only the official builds and the guides; the source code is not published. Downloads: <https://miojo.dev.br/wardstone/> or the [Releases](https://github.com/devmiojo/wardstone/releases) page.

**First download (no trusted copy yet):** compare the ZIP's SHA-256 with the value listed both on <https://miojo.dev.br/wardstone/> and in the GitHub release notes (`certutil -hashfile <zip> SHA256` on Windows, `sha256sum <zip>` on Linux). From then on, use that copy to `verify` new downloads. Public key of the official releases (Ed25519, SPKI DER, base64):

```
MCowBQYDK2VwAyEAQb6SxmcL968sUp/dUWQcHkU8UNF19+1OZkx6NlHIrAI=
```

## License

Copyright © 2026 miojo.dev.br. All rights reserved. The [Wardstone Freeware License](LICENSE) allows free use on your own servers, including commercial servers. Keep all copyright notices and **Wardstone by miojo.dev.br** visible and intact. You may share only complete, unmodified official releases, free of charge, with a link to [miojo.dev.br](https://miojo.dev.br/). Modification, rebranding, resale and all other redistribution are prohibited.

Wardstone is independent and has no affiliation with or endorsement from ArcaneMP, MafiaHub, Hogwarts Legacy or Warner Bros. (WB).
