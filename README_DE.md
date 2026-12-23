<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/wordmark-light.svg">
    <img src="docs/assets/wordmark-light.svg" alt="MiniMax Code" width="760">
  </picture>
</p>

<h1 align="center">MiniMax Code</h1>
<p align="center">Open-Source-Agent-Coding-Harness und lokale Runtime — Terminal-TUI, Headless-CLI, TypeScript- und Python-SDKs, ACP-Server und der Bunny-Multi-Workline-Koordinator.</p>
<p align="center">
  <a href="https://code.minimax.io/about"><strong>MCode herunterladen</strong></a> ·
  <a href="#quick-start"><strong>CLI installieren</strong></a> ·
  <a href="#technical-report">Technical Report</a> ·
  <a href="#core-capabilities">Fähigkeiten</a> ·
  <a href="#programmatic-surfaces-cli-sdks-and-acp">SDKs &amp; ACP</a> ·
  <a href="#bunny-coordinator-preview">Bunny (Preview)</a> ·
  <a href="docs/README.md">Dokumentation</a> ·
  <a href="CONTRIBUTING.md">Mitwirken</a>
</p>
<p align="center"><a href="README.md">English</a> · <a href="README_ZH.md">简体中文</a> · <strong>Deutsch</strong></p>
<p align="center">
  <a href="https://code.minimax.io/about"><img src="docs/assets/download.svg" alt="MiniMax Code herunterladen: macOS, Windows und CLI"></a>
  <a href="https://arxiv.org/abs/2612.13801"><img src="docs/assets/arxiv.svg" alt="arXiv: 2612.13801"></a>
  <img src="docs/assets/source-preview.svg" alt="Quellvorschau">
  <img src="docs/assets/node.svg" alt="Kompatibilität: Node.js 22.19+, 24.2+, 25 und 26">
  <a href="LICENSE-STATUS.md"><img src="docs/assets/license.svg" alt="Standardlizenz First-Party: MIT"></a>
</p>

**MiniMax Code (`mcode`, v0.8.5)** paart einen interaktiven Terminal-Coding-Agenten mit einer In-Process-Agent-Runtime. Nutze ihn mit einem MiniMax-Konto / Token Plan oder bringe deinen eigenen API-Key über OpenAI-, Anthropic- und Google-Gemini-Protokolle mit — aus einem interaktiven Terminal, CI-Pipelines, Node.js- und Python-Anwendungen oder Agent-Client-Protocol-(ACP)-Editoren.

| Säule | Was in diesem Repository shipped |
| --- | --- |
| **Bunny Coordinator (Preview)** | Langlebige «AI Chief»-Hauptkonversation mit SQLite-Arbeitsstatus-Ledger, Segment-Kompaktierung, parallelen **Spaces** (`/space`), delegierten **Assignments** und einem Lieferungs-Browser (`/library`). |
| **PTC & Context Engineering** | Default-on QuickJS-WebAssembly-Tool-Orchestrierung (`run_code`), Session-`store` / `load`, wiederverwendbare Skripte und cache-freundliche Auto-Kompaktierung, die arbeitsame Befehle und Sackgassen behält. |
| **Multi-Surface-Runtime** | Interaktive Terminal-TUI (`mcode`), Headless-CI-Runner (`mcode exec` & `exec review`), offizielle [TypeScript](packages/code-sdk/README.md)- und [Python](packages/code-sdk-python/README.md)-SDKs und [ACP](packages/code-acp/README.md)-Editor-Server. |
| **Offene Modelle, MCP & Sandbox** | MiniMax Token Plan oder 4-Protokoll-BYOK (OpenAI, Anthropic, Gemini), multimodales Medien-Budgeting, Remote-MCP-OAuth + `tool_search`, Plugin V1 + Hooks, Headless-Chrome `run_script` und OS-Sandboxing. |

<p align="center"><a href="https://arxiv.org/abs/2612.13801">Technical Report auf arXiv lesen →</a> · <a href="docs/architecture.md">Runtime-Architektur erkunden →</a> · <a href="packages/tui/CHANGELOG.md">Neu in 0.8.5 →</a> · <a href="docs/demo.md">Aufgezeichnete Demos ansehen →</a></p>

## Technical Report

**MiniMax Code: Harness Engineering for Agent Efficiency** — [arXiv:2612.13801](https://arxiv.org/abs/2612.13801) · [arXiv PDF](https://arxiv.org/pdf/2612.13801) · [GitHub PDF](docs/MiniMax_Code_Technical_Report.pdf) · [简体中文 PDF](docs/MiniMax_Code_Technical_Report_ZH.pdf)

Agent-Harnesses werden oft als dünne Wrapper um ein Modell abgetan, doch der gleiche M4-Checkpoint über acht Mainstream-Coding-Harnesses auf 230 Aufgaben zeigt: Während Top-Scores konvergieren, variiert der Token-Kosten pro Aufgabe fast dreifach. Weil ein Agent, der Rechenkosten spart, indem er seinen Nutzer erschöpft, die Rechnung nur in eine Aufmerksamkeit-Steuer verschiebt, formulieren wir Whole-System-Effizienz — akzeptierte Arbeit pro Einheit knapper Ressource unter einem Nicht-Unterlegenheits-Qualitätsgate — über drei menschzentrierte Ebenen: *Token-Effizienz* (quadratische Kontext-Rewrites eliminieren), *Aufmerksamkeits-Effizienz* (Entwickler von Multi-Fenster-Aufsicht durch asymmetrische Modell-Koordination befreien) und *Hebel-Effizienz* (bewährte Workflows als wiederverwendbare Skills, Plugins und Mini Apps bündeln, die über Aufgaben hinweg kompounden). Über alle drei Ebenen konstruiert steht MiniMax Code auf der Pareto-Front — Claude-Code-Frontier-Qualität bei **57% weniger Tokens** (weniger als halbe Token-Kosten pro Aufgabe), ohne dass ein Harness mit weniger Tokens höher scoret — und ist unter MIT lizenziert open source.

![Whole-System-Effizienz in MiniMax Code: dreischichtige Agent-Effizienz und Acht-Harness-Pareto-Front auf 230 Aufgaben](docs/assets/technical-report-overview.png)

## Kernfähigkeiten

### Agentic Harness & Programmatic Tool Calling (PTC)

- **Default-on QuickJS-Tool-Orchestrierung (`run_code`)**: Statt eines Tool-Call-Roundtrips pro Turn schreibt der Agent gesandboxte JavaScript-Programme in einen eingebetteten QuickJS-WebAssembly-Worker, um parallele `read`, `grep`, `glob`- und `web_fetch`-Calls zu bündeln, große Ausgaben lokal zu filtern und kompakte strukturierte Ergebnisse in den Modellkontext zurückzugeben. Optionale sessionlokale `store` / `load` (`beta.ptcStore`) und wiederverwendbare Skripte (`beta.ptcScripts`) halten Multi-Step-Status aus der Prompt-Historie; `--no-ptc` schaltet auf direkte Tool-Calls.
- **Cache-freundliches Context Engineering**: Token-budgetierte Auto-Kompaktierung (`compactionTriggerAt`, dediziertes `compaction.model` und BYOK-Prompt-Cache-Prefix-Wiederverwendung) fasst lange Trajektorien zusammen und behält kopierfertige Befehle und ausgeschlossene Sackgassen. Mit `/context`, `/compact`, `/fork` und `/rewind` siehst du die Historie an und formst sie um.
- **Robuste Langhorizont-Turns**: Vereinheitlichte Retry-Budgets respektieren `Retry-After`- und Rate-Limit-Reset-Header, erholen unterbrochene Streams, erkennen Wiederholungsschleifen und wiederholen Turns automatisch, die Ausgabe-Budgets während des Reasonings erschöpfen.

### Multi-Agent-Ausführung, Side-Fragen & Bunny-Koordinator

- **Subagents & 24-Stunden-Hintergrundarbeit**: Delegiere begrenzte Exploration, Implementierung oder Verifikation an eingebaute (`explore`, `worker`, `verifier`), eigene oder Plugin-definierte Subagents. Führe Hintergrund-Shell-Befehle mit `timeout_ms` bis 24 Stunden (`86400000` ms) aus und sieh Live-Fortschritt über `/tasks`.
- **Gleichzeitige Side-Fragen (`/btw`)**: Stelle eine Side-Frage an der letzten committeten Session-Grenze, während ein langer Turn noch läuft — verfügbar in der interaktiven TUI (`/btw`) und in ACP-Editoren (`mcode/session/btw`), ohne die Hauptkonversation zu unterbrechen oder zu verunreinigen.
- **Plan-, Review- & Autonomes-Ziel-Modus**: Schalte Plan Mode (`Shift+Tab` / `/plan`, Vollansicht über `Ctrl+O`), auditiere lokale Diffs mit `/review` oder `mcode exec review`, fahre begrenzte Multi-Turn-Ziele mit `/goal`-Token-Budgets und paare ein optionales zweites Modell für Architektur-Checks in Source-/Test-Builds (`/advisor` / `--advisor`).
- **Bunny-Koordinator (Preview)**: Open-Source-Multi-Workline-AI-Chief-Runtime (`packages/local-runtime-v2/src/service/bunny`) mit persistentem SQLite-Arbeitsstatus-Ledger, Segment-Kompaktierung, **Spaces**-Worklines (`/space`), delegierten **Assignments** und einem gelieferten-Artefakt-Browser (`/library`).

### Offenes Modell-Ökosystem, multimodale Eingaben & Erweiterbarkeit

- **MiniMax-Konto oder 4-Protokoll-BYOK**: Melde dich mit einem MiniMax-Konto an (`cn` oder `global`) oder verbinde Dritt- und selbst gehostete Endpunkte, die `anthropic-messages`, `openai-completions`, `openai-responses` oder natives `google-generative-ai` (Gemini) sprechen, mit Multi-Key-Rotation (`options.apiKeys`) und eigenen Relay-Headern.
- **Multimodal & Medien-Budgeting**: Verarbeite Bilder, PDFs, Audio und Video auf Modellen, die Unterstützung deklarieren, gestützt durch einheitliche `requestMedia`-Encoding-Grenzen und automatische Oversized-Request-(HTTP 413)-Fallback-Erholung, plus `mcode-tools`-Medien und verwaltete Konnektoren.
- **Remote-MCP-OAuth & progressive Tool-Disclosure**: Authorisiere OAuth-geschützte MCP-Server über `/mcp` oder `mcode mcp login <name>` (einschließlich `--project`-`.mcp.json`-Server, lokale `--plugin`-Server und `--no-browser`-URL-Rückgabe über SSH). Kataloge mit über 64 MCP-Tools laden Schemata bei Bedarf über `tool_search`.
- **Plugin V1, Hooks & OS-Sandboxing**: Erweitere MCode mit offiziellen Marketplace- oder lokalen Plugins ([Plugin-V1-Spezifikation](docs/plugins/package-format-v1.md), öffentlichen JSON-Schemas und `pnpm check:plugin`), synchronen Lifecycle-[Hooks](docs/hooks.md), Controlled-Tab-Headless-Chrome-Automatisierung (`run_script`), wiederherstellbaren Trash-Löscher-Guardrails und nativem OS-Sandboxing (`third_party/sandbox-runtime`).

Kontofunktionen, Updates, Feedback und begrenzte Diagnostik sind ebenfalls enthalten. Verwaltete Dienste brauchen Netzwerkzugriff und Kontoadutorisierung; siehe [Fähigkeiten und Dienstgrenzen](docs/tui-capabilities.md).

## Programatische Oberflächen: CLI, SDKs und ACP

Jede Oberfläche treibt dieselbe lokale Runtime und denselben persistierten Session-Store an (`~/.minimax` default, oder `~/.minimax-<name>` mit `--profile <name>` / `MINIMAX_PROFILE`).

| Oberfläche | Einstieg | Am besten für |
| --- | --- | --- |
| **Interaktive TUI** | `mcode [prompt]` | Täglicher Terminal-Coding, Plan-/Diff-Review, interaktive Permissions, `/btw` und Session-Verwaltung. |
| **Headless-CLI** | `mcode exec [prompt]` | CI-Pipelines, Shell-Automatisierung, strukturierte `--output-schema`-Runs und Batch-Evaluationen. |
| **Headless-Diff-Review** | `mcode exec review` | Automatisierter Code-Review gestageder, ungestageder und ungetrackter lokaler Änderungen. |
| **TypeScript-SDK** | [@minimax-ai/code-sdk](packages/code-sdk/README.md) | Einbetten von `mcode` in Node.js-Diensten, CI-Bots oder Orchestratoren ohne Runtime-Dependencies. |
| **Python-SDK** | [minimax-code-sdk](packages/code-sdk-python/README.md) | Multi-Turn async (`MCode`) oder blockierend (`SyncMCode`) aus Python-3.10+-Workflows. |
| **ACP-Server** | `mcode acp` / [@minimax-ai/code-acp](packages/code-acp/README.md) | Editoren und Clients mit Agent Client Protocol (Zed, JetBrains, Neovim und andere). |

## Schnellstart

### 1. MCode installieren

> Du suchst die Desktop-App? **[MiniMax Code für macOS oder Windows herunterladen →](https://code.minimax.io/about)** (siehe [Desktop-App und Support](#desktop-app-and-support)).

Nutze den offiziellen Installer für deine Plattform. Er installiert die neueste CLI, bereitet bei Bedarf eine kompatible Node.js-Runtime vor und braucht weder `sudo` noch Admin-Rechte. Alpine / musl Linux wird vom Ein-Befehl-Installer nicht unterstützt.

**macOS / Linux / WSL**

```bash
curl -fsSL https://filecdn.minimax.chat/public/install.sh | bash
```

**Windows (PowerShell)**

```powershell
irm https://filecdn.minimax.chat/public/install.ps1 | iex
```

Die Skripte installieren nach `~/.minimax-code` auf macOS / Linux / WSL und `%USERPROFILE%\.minimax-code` auf Windows. Die Launcher sind `bin/mcode` und `bin/mcode-tools` auf POSIX bzw. `mcode.cmd` / `mcode.ps1` und `mcode-tools.cmd` / `mcode-tools.ps1` auf Windows. Setze `MCODE_INSTALL_DIR` vor der Installation für einen anderen Ort. Siehe [Deinstallation](#uninstall) zum Entfernen der CLI.

**npm** — wenn du schon **Node.js 22.19+ (22.x), 24.2+ (24.x), 25 oder 26** hast:

```bash
npm install -g @minimax-ai/code@latest --registry=https://registry.npmjs.org/ --ignore-scripts=false --include=optional --allow-scripts=@minimax-ai/code,better-sqlite3
```

Der npm-Befehl nutzt das öffentliche Registry, inklusive der optionalen SQLite-Dependency, und erlaubt die Installations-Skripte von Paket und SQLite. Siehe [Installationsguide](docs/installation.md) für Version-Pinning und Node.js-Kompatibilität.

Öffne dein Terminal neu und verifiziere die Installation:

```bash
mcode --version
mcode --help
```

Siehe den offiziellen [Schnellstart](https://agent.minimax.io/docs/cli/quick-start), [Funktionen](https://agent.minimax.io/docs/cli/features) und [Troubleshooting](https://agent.minimax.io/docs/cli/faq).

### 2. Anmelden oder eigenen API-Key bringen

Für ein Festlandchina-Konto:

```bash
mcode login
```

Für ein Global-Konto:

```bash
mcode login --region global
```

Schließe die Anmeldung im Browser ab, öffne dann `mcode` und nutze `/status` für dein Konto, `/provider` für Credentials und `/model` zum Wechseln von Modellen oder Thinking-Effort. `mcode logout` meldet ab.

Token Plan braucht ein Konto mit verfügbaren Credits. Builds aus diesem Repository und die publizierte npm-CLI `@minimax-ai/code@0.8.5` nutzen default `~/.minimax` für Nutzerdaten (oder `~/.minimax-<profile>` bei `--profile <profile>` oder `MINIMAX_PROFILE`). `MINIMAX_DATA_DIR` oder `MAVIS_DATA_DIR` können das Datenverzeichnis überstimmen. Das Installationsverzeichnis `~/.minimax-code` des Installers ist getrennt von Nutzerdaten. Siehe [Konten und Daten](docs/installation.md#accounts-and-data) vor dem Locating oder Entfernen von Konfiguration und Sessions.

### 3. In deinem Projekt arbeiten

Öffne ein beliebiges Repository und starte die interaktive TUI, oder übergib eine Aufgabe direkt:

```bash
cd /path/to/your/project
mcode "Find a failing test, fix the implementation, and run the relevant tests."
```

`mcode init .` analysiert die Codebasis und erzeugt Projektleitfäden in `AGENTS.md`. Setze die Arbeit mit `mcode --continue` (letzte Workspace-Session) oder `mcode --session` (interaktiver Picker) fort.

| Aktion | Shortcut / Befehl |
| --- | --- |
| Nachricht senden oder laufenden Turn steuern | `Enter` (oder `/steer <message>`) |
| Follow-up in die Queue, während ein Turn läuft | `Alt+Enter` |
| Gleichzeitige Side-Frage ohne Unterbrechung | `/btw <question>` |
| Workspace-Datei oder -Verzeichnis referenzieren | `@` |
| Plan Mode umschalten / vollen Plan sehen | `Shift+Tab` (`Ctrl+O` in Plan Review) |
| Permission-Modi wechseln (`ask`, `auto`, `full`) | `Alt+M` (oder `/permission`) |
| Lokale git-Änderungen reviewen / Goal oder Tasks verwalten | `/review` · `/goal` · `/tasks` |
| Kontext ansehen, kompaktieren, forken oder zurückspulen | `/context` · `/compact` · `/fork` · `/rewind` |
| Modelle, MCP-Server, Plugins und Präferenzen verwalten | `/model` · `/mcp` · `/plugins` · `/settings` |
| Laufende Aufgabe unterbrechen oder Panel schließen | `Esc` |

## Bunny-Koordinator (Preview)

Version `0.8.5` open-sourced **Bunny**, den Langhorizont-Koordinator-Agenten von MiniMax Code («AI Chief») in `packages/local-runtime-v2/src/service/bunny` und `packages/tui/src/tui/features/bunny`. Statt Kontext über isolierte Chat-Threads zu streuen, führt Bunny eine kontinuierliche Hauptkonversation, gestützt durch:

- **Arbeitsstatus-Ledger & Segment-Kompaktierung**: Persistiert Spaces, aktive Ziele und Task-Status in einem dedizierten SQLite-Store (`bunny-store`) und kompaktiert ältere Konversations-Segmente inplace.
- **Spaces & delegierte Assignments**: Organisiert parallele Workstreams in Spaces, dispatcht langlaufende Implementierungs-Tasks im Hintergrund und verifiziert Lieferungen mit Read-only-Helfer-Subagents (`explore` und `verifier`).
- **Dedizierter TUI-Workflow**: Wechsle oder lösche die aktive Workline mit `/space [query | clear]`, durchsuche gelieferte Dateien und springe zur produzierenden Task-Session mit `/library`, sieh laufende Tasks über `/tasks` und starte ein frisches Konversations-Segment inplace mit `/new-bunny [message]`.

## Architektur und Source-Build

`TUI / exec / ACP → CliService → Local Applications → Session / Turn / Bunny / Agent Services → Pi / Model Providers / Sandboxed Tools`

### Aus Source bauen

Um MCode zu entwickeln oder diesen Checkout direkt zu betreiben, installiere Git, **Node.js 22.19+ (22.x), 24.2+ (24.x), 25 oder 26** und **pnpm 9.12.0**. Halte den Checkout auf Windows auf einem lokalen NTFS-Volume außerhalb cloud-synchrone-Ordner; das Preflight-Skript unten prüft das Volume, bevor pnpm Workspace-Links erzeugt.

```bash
git clone https://github.com/MiniMax-AI/minimax-code.git
cd minimax-code
node scripts/check-windows-source-location.mjs
pnpm install --frozen-lockfile
pnpm build
pnpm mcode
```

Der erste Build braucht Internetzugriff für öffentliche npm-Dependencies und das Integritäts-geprüfte `mcode-tools`-Bundle. Siehe [Source-Installationsguide](docs/installation.md) für pnpm-Setup, System-Dependencies und Updates. Deine gebaute CLI in einem anderen Projekt ausführen:

```bash
node /absolute/path/to/minimax-code/dist/cli.js
```

Dieses Repository trackt **MiniMax Code 0.8.5** (`package.json` und `packages/tui/package.json`). Das publizierte npm-Paket zu installieren und aus Source zu bauen sind getrennte Pfade; gleiche Version-Strings beweisen keine identische Build-Provenienz. Siehe [Source-Status und Evidence-Baseline](docs/open-source-status.md#version-and-evidence-baseline) und [Architekturgrenzen](docs/architecture.md).

## Deinstallation

Schließe laufende MCode-Sessions (einschließlich Editor-ACP-Integrationen) vor der Deinstallation. Finde das aktive Binary zuerst mit `command -v mcode` (macOS / Linux / WSL) oder `Get-Command mcode -All` (PowerShell) und expandiere dann die passende Installation. Die aktuellen offiziellen Install-Skripte bieten **keinen** Uninstall-Flag.

## Dokumentation und Mitwirken

- **Guides**: [Installation und Updates](docs/installation.md) · [Beispiele](docs/examples.md) · [TUI-Changelog](packages/tui/CHANGELOG.md) · [TUI-Statuszeile](packages/tui/docs/status-line-config.md)
- **Erweiterbarkeit**: [Ein Plugin schreiben](docs/plugins/README.md) · [Plugin-V1-Paketformat](docs/plugins/package-format-v1.md) · [Hook-Messages](docs/hooks.md)
- **SDKs & ACP**: [TypeScript-SDK](packages/code-sdk/README.md) · [Python-SDK](packages/code-sdk-python/README.md) · [ACP-Launcher](packages/code-acp/README.md)
- **Projekt & Governance**: [Technical Report (arXiv)](https://arxiv.org/abs/2612.13801) ([PDF](docs/MiniMax_Code_Technical_Report.pdf)) · [Alle Dokumentation](docs/README.md) · [Architektur](docs/architecture.md) · [Fähigkeiten & Privatsphäre-Grenzen](docs/tui-capabilities.md) · [Contributor-Guide](CONTRIBUTING.md) · [Security-Policy](SECURITY.md)

Deutsch ist dieser Übersetzungstext; Englisch bleibt die primäre Dokumentationssprache. Der [chinesische README](README_ZH.md) spiegelt diese Seite.

Zulassungsstatus: Code- und Doku-Pull-Requests werden derzeit nur von Repository-Collabororen angenommen. Wenn du kein Collaborator bist, aber eine Idee oder einen Vorschlag hast, öffne bitte ein [Issue](https://github.com/MiniMax-AI/minimax-code/issues/new/choose). Entferne Secrets, Kontodetails und private Projektinhalte aus Meldungen.

## Lizenz

First-Party-Code steht default unter [MIT](LICENSE). Bestehende Datei- und Paket-Lizenzen bleiben. Siehe [Third-Party-Notices](THIRD_PARTY_NOTICES.md) und [Lizenzstatus](LICENSE-STATUS.md) für Dependencies, Assets und `mcode-tools`.