# TabGecko Releases

Official installers, checksums, and signed update metadata for **[TabGecko](https://tabgecko.com/go/github-releases)** - a dual-engine (Chromium and Firefox) anti-detect browser for Windows and macOS with modular MCP tools, local REST API (504 OpenAPI operations), RPA automation, and encrypted cloud sync.

[Download latest release (v0.7.37)](https://github.com/Sucukdeluxe/tabgecko-releases/releases/latest) · [Website](https://tabgecko.com/go/github-releases) · [Documentation](https://tabgecko.com/go/github-releases?to=docs) · [MCP Server & Bridge](https://github.com/Sucukdeluxe/tabgecko-mcp) · [SDKs & OpenAPI](https://github.com/Sucukdeluxe/tabgecko-sdk)

---

## English

On Windows x64 and macOS (Apple Silicon), **Chromium 160.0.8195.45-r1 (Stable)** is the default for new Chromium profiles alongside **Chromium 161.0.8219.4-r1 (Beta)**, selectable older builds (159, 158, 156, 146), and **Firefox 153.9.0-r22 (ESR)**. Existing profiles and explicit version choices stay unchanged.

The full MCP catalog in TabGecko 0.7.37 contains 452 tools. The selected toolset and permissions determine which tools a client can use.

### Downloads

| Platform | Asset | Notes |
| --- | --- | --- |
| Windows (x64) | `TabGecko-Setup-<version>.exe` | NSIS installer; installs and updates Chromium and Firefox kernels automatically |
| macOS (Apple Silicon, arm64) | `TabGecko-<version>-mac-arm64.dmg` / `.zip` | Requires macOS 13 Ventura or newer; Intel builds are published here when available |
| Verification | `SHA256SUMS.txt`, `latest.yml`, `latest-mac-arm64.yml`, `update-trust.json` | SHA-256 checksums and signed update metadata |

### Package Managers

**macOS (Homebrew)**

```bash
brew install --cask sucukdeluxe/tabgecko/tabgecko
```

Tap repository: [Sucukdeluxe/homebrew-tabgecko](https://github.com/Sucukdeluxe/homebrew-tabgecko)

**Windows (Scoop)**

```powershell
scoop bucket add tabgecko https://github.com/Sucukdeluxe/scoop-tabgecko
scoop install tabgecko
```

Bucket repository: [Sucukdeluxe/scoop-tabgecko](https://github.com/Sucukdeluxe/scoop-tabgecko)

**Windows (WinGet)**

The [first WinGet submission](https://github.com/microsoft/winget-pkgs/pull/502065) is awaiting review. Until it is accepted, use the [Windows installer](https://github.com/Sucukdeluxe/tabgecko-releases/releases/latest).

### Key Capabilities

- **Dual-Engine Profiles**: Isolated Chromium and Firefox profiles with separate cookies, storage, extensions, proxies (HTTP, HTTPS, SOCKS5), and fingerprint configurations.
- **Modular MCP Tools**: Built-in Streamable HTTP MCP server (`?toolset=core` with ~24 tools plus composable `?caps=...` and full catalog), OAuth 2.1 Remote MCP, and stdio bridge / CLI (`tabgecko.mjs`) for Claude Desktop, Claude Code, Cursor, Windsurf, Codex CLI, Antigravity, and VS Code - covering profile management, browser tab actions (`page_*`), Chrome DevTools (`devtools_*`), webhooks, and RPA workflows. See [Sucukdeluxe/tabgecko-mcp](https://github.com/Sucukdeluxe/tabgecko-mcp).
- **Local REST API & SDKs**: 504 OpenAPI operations across 419 paths, zero-dependency TypeScript/Python/C# SDKs, Playwright/Puppeteer/Selenium attachment, and AdsPower, Dolphin Anty, and GoLogin compatibility API modes. See [Sucukdeluxe/tabgecko-sdk](https://github.com/Sucukdeluxe/tabgecko-sdk).
- **RPA & Window Synchronizer**: Visual workflow recorder, schedule and step validation, and multi-window input synchronization.
- **Encrypted Cloud Sync & Teams**: Local-first profile storage with encrypted team sharing, roles, and permissions.

### Plans

| Plan | Price | Limits |
| --- | --- | --- |
| **Free** | €0 / month (no payment method required) | 10 stored profiles, 500 launches/day, 3 team members, 60 API/MCP requests/min, unlimited concurrent windows and groups |
| **Premium** | €9.99 / month (€24.99 / 3 mo · €89.99 / year) | 10,000 stored profiles, 50,000 launches/day, 25 team members, 1,800 API/MCP requests/min, Cloud Sync, RPA, Synchronizer, custom extensions |

**1 Month of Premium Free**: Create a Free account at [tabgecko.com](https://tabgecko.com/go/github-releases) and redeem gift code `TABGECKO10` under **Subscription** (valid through January 31, 2027 - no payment method, no automatic renewal).

### Verification & Signing

The Windows installer is currently not Authenticode-signed, and the macOS app is not Apple-notarized. Every release includes `SHA256SUMS.txt` for manual verification, and in-app application and browser kernel updates are verified using signed update metadata.

---

## Deutsch

Unter Windows x64 und macOS (Apple Silicon) ist **Chromium 160.0.8195.45-r1 (Stable)** der Standard für neue Chromium-Profile, ergänzt durch **Chromium 161.0.8219.4-r1 (Beta)**, ältere wählbare Versionen (159, 158, 156, 146) und **Firefox 153.9.0-r22 (ESR)**. Bestehende Profile und ausdrücklich gewählte Versionen bleiben unverändert.

Der vollständige MCP-Katalog in TabGecko 0.7.37 enthält 452 Werkzeuge. Die Auswahl und die Berechtigungen bestimmen, welche Werkzeuge ein Client nutzen kann.

### Downloads

| Plattform | Datei | Hinweis |
| --- | --- | --- |
| Windows (x64) | `TabGecko-Setup-<version>.exe` | NSIS-Installer; installiert und aktualisiert die Chromium- und Firefox-Kerne automatisch |
| macOS (Apple Silicon, arm64) | `TabGecko-<version>-mac-arm64.dmg` / `.zip` | Ab macOS 13 Ventura; Intel-Builds werden bei Verfügbarkeit ebenfalls hier veröffentlicht |
| Prüfung | `SHA256SUMS.txt`, `latest.yml`, `latest-mac-arm64.yml`, `update-trust.json` | SHA-256-Prüfsummen und signierte Update-Metadaten |

### Paketmanager

**macOS (Homebrew)**

```bash
brew install --cask sucukdeluxe/tabgecko/tabgecko
```

**Windows (Scoop)**

```powershell
scoop bucket add tabgecko https://github.com/Sucukdeluxe/scoop-tabgecko
scoop install tabgecko
```

**Windows (WinGet)**

Die [Erstaufnahme in WinGet](https://github.com/microsoft/winget-pkgs/pull/502065) wird noch geprüft. Bis zur Aufnahme kannst du den [Windows-Installer](https://github.com/Sucukdeluxe/tabgecko-releases/releases/latest) herunterladen.

### Funktionsumfang

- **Dual-Engine-Profile**: Getrennte Chromium- und Firefox-Profile mit eigenen Cookies, Browserdaten, Erweiterungen, Proxys (HTTP, HTTPS, SOCKS5) und Fingerprint-Einstellungen.
- **Modulare MCP-Werkzeuge**: Integrierter Streamable-HTTP-MCP-Server (`?toolset=core` mit ~24 Werkzeugen plus kombinierbare `?caps=...` und Gesamtkatalog), Remote-MCP per OAuth 2.1 sowie stdio-Bridge und CLI (`tabgecko.mjs`) für Claude Desktop, Claude Code, Cursor, Windsurf, Codex CLI, Antigravity und VS Code. Details im Repository [Sucukdeluxe/tabgecko-mcp](https://github.com/Sucukdeluxe/tabgecko-mcp).
- **Lokale REST-API & SDKs**: 504 OpenAPI-Operationen auf 419 Pfaden, SDKs für TypeScript, Python und C#, Anbindung an Playwright, Puppeteer und Selenium sowie Kompatibilitätsmodi für AdsPower, Dolphin Anty und GoLogin. Details im Repository [Sucukdeluxe/tabgecko-sdk](https://github.com/Sucukdeluxe/tabgecko-sdk).
- **RPA & Fenster-Synchronizer**: Visueller Workflow-Recorder, Validierung und synchrone Eingaben über mehrere Profilfenster.
- **Verschlüsselter Cloud-Abgleich & Teams**: Lokale Profilspeicherung mit verschlüsseltem Team-Abgleich, Rollen und Rechten.

### Tarife

- **Free (0,00 €/Monat, ohne Zahlungsdaten)**: 10 gespeicherte Profile, 500 Starts pro Tag, 3 Teammitglieder, 60 API-/MCP-Anfragen pro Minute.
- **Premium (9,99 €/Monat · 24,99 €/3 Monate · 89,99 €/Jahr)**: 10.000 gespeicherte Profile, 50.000 Starts pro Tag, 25 Teammitglieder, 1.800 API-/MCP-Anfragen pro Minute, Cloud-Abgleich, RPA, Synchronizer und eigene Erweiterungen.
- **1 Monat Premium kostenlos**: Kostenloses Konto auf [tabgecko.com](https://tabgecko.com/go/github-releases) anlegen und unter **Abonnement** den Gutscheincode `TABGECKO10` einlösen (gültig bis 31.01.2027, ohne Zahlungsdaten und ohne automatische Verlängerung).

### Prüfung & Signatur

Der Windows-Installer ist derzeit nicht Authenticode-signiert und die macOS-App nicht von Apple notarisiert. Jedes Release enthält `SHA256SUMS.txt`; Anwendungs- und Browserkern-Updates werden über signierte Metadaten geprüft.

---

## Related Repositories

- [Sucukdeluxe/tabgecko-mcp](https://github.com/Sucukdeluxe/tabgecko-mcp) - MCP stdio bridge, `SKILL.md`, client configs, and MCP Registry metadata
- [Sucukdeluxe/tabgecko-sdk](https://github.com/Sucukdeluxe/tabgecko-sdk) - TypeScript, Python, and C# SDKs, OpenAPI 3.x spec, and AdsPower migration guide
- [Sucukdeluxe/homebrew-tabgecko](https://github.com/Sucukdeluxe/homebrew-tabgecko) - Homebrew Cask tap for macOS
- [Sucukdeluxe/scoop-tabgecko](https://github.com/Sucukdeluxe/scoop-tabgecko) - Scoop bucket for Windows
