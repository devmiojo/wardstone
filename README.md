# Wardstone by miojo.dev.br

Wardstone is a free web panel for [ArcaneMP](https://docs.arcane.mp), the multiplayer mod for Hogwarts Legacy. Start Wardstone and it runs the game server for you. From a browser you can monitor performance and player statistics, schedule restarts, use the console, manage resources and players (profile, history, notes, bans, whitelist and, with HMP Foundations, inventory and Galleons), review the audit trail and give staff separate accounts. The panel, Discord alerts and in-game messages are available in 12 languages: English, Português (Brasil), Español, Deutsch, Nederlands, Français, Italiano, Magyar, Polski, ไทย, Türkçe and Norsk. The guides below are in English, Portuguese and Spanish.

## Quick start

1. Download the official `win-x64` or `linux-x64` release ZIP from <https://miojo.dev.br/wardstone/>. **Before running the download**, use an independently trusted copy of Wardstone to check it. Run `Wardstone.exe verify <zip>` in Command Prompt or `./wardstone verify <zip>` on Linux, replacing `<zip>` with the archive path. Continue only on `OK` (exit code 0). Windows SmartScreen may warn because the EXE has no Authenticode signature. VirusTotal reports 0/69 detections for the 0.5.0 `Wardstone.exe` and 0/64 for the Linux binary and the ZIPs (reports linked on the download page).
2. Stop ArcaneMP. Extract `Wardstone.exe` next to `ArcaneMPServer.exe` or `wardstone` next to `ArcaneMPServer`. Nothing else to install: since 0.5.0 Wardstone is one native executable (about 9 MB on Windows, 7 MB on Linux) with the UI and the bridge built in. Node.js is no longer needed.
3. Double-click `Wardstone.exe` or run `chmod +x wardstone` and `./wardstone`. Wardstone secures `data/miojo-wardstone/`, installs or repairs `resources/miojo-wardstone/` and starts ArcaneMP as a child process.
4. Open the URL in Wardstone's first-access box. Use the single-use code within 60 minutes to create the grade 3 account and set up two-factor authentication (2FA) with an authenticator app. Keep the window open. Ctrl+C stops the child before closing the panel.

The panel uses HTTPS on TCP **40130**. For automatic certificates, keep TCP **80** open to the internet for Let's Encrypt. A provisional self-signed certificate triggers a browser warning. Wait for a trusted certificate before signing in remotely. If no public IP is detected, the default is local HTTPS on `127.0.0.1`. Set `https.publicIp` or `https.domain` in `data/miojo-wardstone/config.json` and restart for remote access.

**Unofficial / modified build** means the signed check of the embedded code and files failed or was unavailable. The warning appears in the UI, console and audit trail. It never blocks use. Check the ZIP with a trusted copy before entering credentials.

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
