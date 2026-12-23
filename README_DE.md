<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/wordmark-light.svg">
    <img src="docs/assets/wordmark-light.svg" alt="MiniMax Code" width="760">
  </picture>
</p>

<h1 align="center">MiniMax Code</h1>
<p align="center">Open-Source-Agent-Coding-Harness und lokale Runtime — Terminal-TUI, Headless-CLI, TypeScript- & Python-SDKs, ACP-Server und der Bunny-Multi-Workline-Koordinator.</p>
<p align="center">
  <a href="https://code.minimax.io/about"><strong>MCode herunterladen</strong></a> ·
  <a href="#quick-start"><strong>CLI installieren</strong></a> ·
  <a href="#technical-report">Technischer Bericht</a> ·
  <a href="#core-capabilities">Fähigkeiten</a> ·
  <a href="#programmatic-surfaces-cli-sdks-and-acp">SDKs & ACP</a> ·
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
  <a href="LICENSE-STATUS.md"><img src="docs/assets/license.svg" alt="First-Party-Standardlizenz: MIT"></a>
</p>

**MiniMax Code (`mcode`, v0.8.5)** paart einen interaktiven Terminal-Coding-Agenten mit einer In-Process-Agent-Runtime. Nutze es mit einem MiniMax-Konto / Token Plan oder bringe deinen eigenen API-Key über OpenAI-, Anthropic- und Google-Gemini-Protokolle mit — aus einem interaktiven Terminal, CI-Pipelines, Node.js- und Python-Anwendungen oder Agent-Client-Protocol-(ACP)-Editoren.

| Säule | Was in diesem Repository ausgeliefert wird |
| --- | --- |
| **Bunny-Koordinator (Preview)** | Langlebige „AI Chief“-Hauptkonversation mit SQLite-Working-State-Ledger, Segment-Kompaktierung, parallelen **Spaces** (`/space`), delegierten **Assignments** und einem Deliverable-Browser (`/library`). |
| **PTC & Context Engineering** | Standard-mäßiges QuickJS-WebAssembly-Tool-Orchestrierung (`run_code`), Session-`store` / `load`, wiederverwendbare Skripte und cache-freundliche Auto-Kompaktierung, die Arbeitsbefehle und Sackgassen behält. |
| **Multi-Surface-Runtime** | Interaktive Terminal-TUI (`mcode`), Headless-CI-Runner (`mcode exec` & `exec review`), offizielle [TypeScript](packages/code-sdk/README.md)- & [Python](packages/code-sdk-python/README.md)-SDKs und [ACP](packages/code-acp/README.md)-Editor-Server. |
| **Offene Modelle, MCP & Sandbox** | MiniMax Token Plan oder 4-Protokoll-BYOK (OpenAI, Anthropic, Gemini), multimodales Medien-Budgeting, Remote-MCP-OAuth + `tool_search`, Plugin V1 + Hooks, Headless-Chrome `run_script` und OS-Sandboxing. |

<p align="center"><a href="https://arxiv.org/abs/2612.13801">Technischen Bericht auf arXiv lesen →</a> · <a href="docs/architecture.md">Runtime-Architektur erkunden →</a> · <a href="packages/tui/CHANGELOG.md">Neu in 0.8.5 →</a> · <a href="docs/demo.md">Aufgezeichnete Demos ansehen →</a></p>

## Technischer Bericht

**MiniMax Code: Harness Engineering for Agent Efficiency** — [arXiv:2612.13801](https://arxiv.org/abs/2612.13801) · [arXiv PDF](https://arxiv.org/pdf/2612.13801) · [GitHub PDF](docs/MiniMax_Code_Technical_Report.pdf) · [简体中文 PDF](docs/MiniMax_Code_Technical_Report_ZH.pdf)

Agent-Harnesses werden oft als dünne Hüllen um ein Modell abgetan, doch der gleiche M4-Checkpoint über acht Mainstream-Coding-Harnesses auf 230 Aufgaben zeigt: Top-Scores konvergieren, aber der Token-Kosten pro Aufgabe variiert fast dreifach. Weil ein Agent, der Compute spart, indem er seinen Nutzer erschöpft, die Rechnung nur in eine menschliche Aufmerksamkeitssteuer verschiebt, formulieren wir Ganz-System-Effizienz — akzeptierte Arbeit pro Einheit knapper Ressource unter einem Nicht-Unterlegenheits-Qualitätsgate — über drei mensch-zentrierte Schichten: *Token-Effizienz* (quadratisches Wiederlesen des Kontexts eliminieren), *Aufmerksamkeits-Effizienz* (Entwickler von Multi-Fenster-Aufsicht via asymmetrischer Modell-Koordination befreien) und *Hebel-Effizienz* (bewährte Workflows in wiederverwendbare Skills, Plugins und Mini Apps bündeln, die über Aufgaben hinweg kompounden). Über alle drei Schichten konstruiert, steht MiniMax Code auf der Pareto-Front — erreicht die Frontier-Qualität von Claude Code mit **57% weniger Tokens** (weniger als die Hälfte der Token-Kosten pro Aufgabe), ohne Harness, der mit weniger Tokens höher scoret — und ist unter der MIT-Lizenz open-source.

![Ganz-System-Effizienz in MiniMax Code: dreischichtige Agent-Effizienz und Acht-Harness-Pareto-Front auf 230 Aufgaben](docs/assets/technical-report-overview.png)

## Kernfähigkeiten

### Agentic Harness & Programmatic Tool Calling (PTC)

- **Standard-mäßige QuickJS-Tool-Orchestrierung (`run_code`)**: Statt eines Tool-Call-Roundtrips pro Turn schreibt der Agent gesandboxte JavaScript-Programme in einem eingebetteten QuickJS-WebAssembly-Worker, bündelt parallele `read`, `grep`, `glob`- und `web_fetch`-Calls, filtert große Ausgaben lokal und gibt kompakte strukturierte Ergebnisse in den Modell-Kontext zurück. Optionale session-lokale `store` / `load` (`beta.ptcStore`) und wiederverwendbare Skripte (`beta.ptcScripts`) halten Multi-Step-State aus der Prompt-Historie; `--no-ptc` für direkte Tool-Calls.
- **Cache-freundliches Context Engineering**: Token-budgetierte Auto-Kompaktierung (`compactionTriggerAt`, eigenes `compaction.model` und BYOK-Prompt-Cache-Präfix-Wiederverwendung) fasst lange Trajektorien zusammen und behält kopierfertige Befehle und ausgeschlossene Sackgassen. Historie jederzeit mit `/context`, `/compact`, `/fork` und `/rewind` prüfen und umformen.
- **Resiliente Long-Horizon-Turns**: Vereinheitlichte Retry-Budgets achten auf `Retry-After`- und Rate-Limit-Reset-Header, erholen unterbrochene Streams, erkennen Wiederholungsschleifen und wiederholen automatisch Turns, die Output-Budgets während des Reasonings erschöpfen.

### Multi-Agent-Ausführung, Side-Fragen & Bunny-Koordinator

- **Subagents & 24-Stunden-Hintergrundarbeit**: Delegiere begrenzte Exploration, Implementierung oder Verifikation an eingebaute (`explore`, `worker`, `verifier`), eigene oder Plugin-definierte Subagents. Hintergrund-Shell-Befehle mit `timeout_ms` bis 24 Stunden (`86400000` ms) laufen lassen und Live-Fortschritt via `/tasks` ansehen.
- **Gleichzeitige Side-Fragen (`/btw`)**: Eine Side-Frage an der letzten committeten Session-Grenze stellen, während ein langer Turn noch läuft — verfügbar in der interaktiven TUI (`/btw`) und in ACP-Editoren (`mcode/session/btw`), ohne die Hauptkonversation zu unterbrechen oder zu verunreinigen.
- **Plan-, Review- & Autonomes Ziel-Modus**: Plan-Mode umschalten (`Shift+Tab` / `/plan`, Vollansicht via `Ctrl+O`), lokale Diffs mit `/review` oder `mcode exec review` auditieren, begrenzte Multi-Turn-Ziele mit `/goal`-Token-Budgets fahren und ein optionales zweites Modell für Architektur-Checks in Source-/Test-Builds koppeln (`/advisor` / `--advisor`).
- **Bunny-Koordinator (Preview)**: Open-Source-Multi-Workline-AI-Chief-Runtime (`packages/local-runtime-v2/src/service/bunny`) mit persistentem SQLite-Working-State-Ledger, Segment-Kompaktierung, **Spaces**-Worklines (`/space`), delegierten **Assignments** und einem Deliverable-Artefakt-Browser (`/library`).

### Offenes Modell-Ökosystem, multimodale Eingaben & Erweiterbarkeit

- **MiniMax-Konto oder 4-Protokoll-BYOK**: Mit MiniMax-Konto (`cn` oder `global`) anmelden oder Third-Party- und Self-Hosted-Endpunkte verbinden, die `anthropic-messages`, `openai-completions`, `openai-responses` oder natives `google-generative-ai` (Gemini) sprechen, mit Multi-Key-Rotation (`options.apiKeys`) und eigenen Relay-Headern.
- **Multimodal & Medien-Budgeting**: Bilder, PDFs, Audio und Video auf Modellen verarbeiten, die Unterstützung deklarieren, gestützt durch einheitliche `requestMedia`-Encoding-Grenzen und automatische Erholung von übergroßen Anfragen (HTTP 413), plus `mcode-tools`-Medien und verwaltete Konnektoren.
- **Remote-MCP-OAuth & progressive Tool-Offenlegung**: OAuth-geschützte MCP-Server via `/mcp` oder `mcode mcp login <name>` autorisieren (inkl. `--project`-`.mcp.json`-Server, lokale `--plugin`-Server und `--no-browser`-URL-Paste-back über SSH). Kataloge mit mehr als 64 MCP-Tools laden Schemata on-demand über `tool_search`.
- **Plugin V1, Hooks & OS-Sandboxing**: MCode mit offiziellen Marketplace- oder lokalen Plugins erweitern ([Plugin-V1-Spezifikation](docs/plugins/package-format-v1.md), öffentlichen JSON-Schemas und `pnpm check:plugin`), synchrone Lifecycle-[Hooks](docs/hooks.md), controlled-tab Headless-Chrome-Automation (`run_script`), recoverable Trash-Lösch-Guardrails und natives OS-Sandboxing (`third_party/sandbox-runtime`).

Kontofunktionen, Updates, Feedback und begrenzte Diagnostik sind ebenfalls enthalten. Verwaltete Dienste benötigen Netzwerkerreich und Konto-Autorisierung; siehe [Fähigkeiten und Service-Grenzen](docs/tui-capabilities.md).

## Programmatic Surfaces: CLI, SDKs und ACP

Jede Surface treibt dieselbe lokale Runtime und den persistierten Session-Store (`~/.minimax` standardmäßig, oder `~/.minimax-<name>` mit `--profile <name>` / `MINIMAX_PROFILE`).

| Surface | Einstieg | Am besten für |
| --- | --- | --- |
| **Interaktive TUI** | `mcode [prompt]` | Täglicher Terminal-Coding, Plan-/Diff-Review, interaktive Permissions, `/btw` und Session-Verwaltung. |
| **Headless-CLI** | `mcode exec [prompt]` | CI-Pipelines, Shell-Automation, strukturierte `--output-schema`-Runs und Batch-Evaluationen. |
| **Headless-Diff-Review** | `mcode exec review` | Automatisierter Code-Review gestagerter, ungestagerter und unverfolgter lokaler Änderungen. |
| **TypeScript-SDK** | [@minimax-ai/code-sdk](packages/code-sdk/README.md) | `mcode` in Node.js-Diensten, CI-Bots oder Orchestratoren ohne Laufzeit-Dependencies einbetten. |
| **Python-SDK** | [minimax-code-sdk](packages/code-sdk-python/README.md) | Multi-Turn async (`MCode`) oder blockierende (`SyncMCode`) Threads aus Python-3.10+-Workflows steuern. |
| **ACP-Server** | `mcode acp` / [@minimax-ai/code-acp](packages/code-acp/README.md) | Editoren und Clients verbinden, die Agent Client Protocol unterstützen (Zed, JetBrains, Neovim u. a.). |

<details>
<summary><strong>Beispiel TypeScript-SDK</strong> (<code>npm install @minimax-ai/code-sdk</code>)</summary>

```ts
import { MCode } from "@minimax-ai/code-sdk";

const mcode = new MCode();
const thread = mcode.startThread({
  cwd: "/path/to/repo",
  permission: "smart",
});

const turn = await thread.run("Diagnose and fix the failing test suite", {
  files: ["./ci.log"],
  timeoutMs: 10 * 60_000,
});
console.log(thread.id, turn.finalResponse, turn.usage);
```

Siehe [packages/code-sdk/README.md](packages/code-sdk/README.md) für Streaming (`runStreamed`), Thread-Wiederaufnahme (`resumeThread`) und CLI-Binary-Auflösung.

</details>

<details>
<summary><strong>Beispiel Python-SDK</strong> (<code>pip install minimax-code-sdk</code> oder <code>uv add minimax-code-sdk</code>)</summary>

```python
import asyncio
from minimax_code import MCode, ThreadOptions


async def main() -> None:
    client = MCode()
    thread = client.start_thread(ThreadOptions(cwd=".", permission="smart"))

    turn = await thread.run("Summarize this repository in one sentence.")
    print(turn.final_response, turn.usage)

    # Resume the same workspace session later by thread.id
    resumed = client.resume_thread(thread.id, ThreadOptions(cwd="."))
    print((await resumed.run("List its top-level packages.")).final_response)


asyncio.run(main())
```

Ein synchroner `SyncMCode`-Client und ein `run_streamed()`-async-Generator sind ebenfalls enthalten; siehe [packages/code-sdk-python/README.md](packages/code-sdk-python/README.md).

</details>

<details>
<summary><strong>Beispiele Headless-CLI & ACP-Launcher</strong></summary>

```bash
# Headless JSON-Streaming oder schema-konsignierte Ausgabe in CI
mcode exec --cwd /path/to/repo --permission smart --output-format stream-json "Fix lint errors"

# Automatisierter Review nicht committeter Workspace-Änderungen
mcode exec review --cwd /path/to/repo -o review-report.md

# Zero-Dependency-ACP-Launcher (antwortet ACP initialize sofort, während mcode wiederverwendet oder gebootstrapt wird)
npx -y @minimax-ai/code-acp@latest acp
```

`mcode acp` unterstützt `--profile <name>`, `contextWindow`-Konfiguration und Usage-Reporting, strukturierte `models`-Kataloge mit `session/set_model` und gleichzeitige `mcode/session/btw`-Side-Fragen.

</details>

## Schnellstart

### 1. MCode installieren

> Suchst du die Desktop-App? **[MiniMax Code für macOS oder Windows herunterladen →](https://code.minimax.io/about)** (siehe [Desktop-App und Support](#desktop-app-and-support)).

Nutze den offiziellen Installer für deine Plattform. Er installiert die aktuelle CLI, bereitet bei Bedarf eine kompatible Node.js-Runtime vor und benötigt kein `sudo` oder Administrator-Rechte. Alpine / musl Linux wird vom One-Command-Installer nicht unterstützt.

**macOS / Linux / WSL**

```bash
curl -fsSL https://filecdn.minimax.chat/public/install.sh | bash
```

**Windows (PowerShell)**

```powershell
irm https://filecdn.minimax.chat/public/install.ps1 | iex
```

Die Skripte installieren nach `~/.minimax-code` auf macOS / Linux / WSL und `%USERPROFILE%\.minimax-code` auf Windows. Die Launcher sind `bin/mcode` und `bin/mcode-tools` auf POSIX oder `mcode.cmd` / `mcode.ps1` und `mcode-tools.cmd` / `mcode-tools.ps1` auf Windows. Setze `MCODE_INSTALL_DIR` vor der Installation, um einen anderen Ort zu wählen. Siehe [Deinstallation](#uninstall), um die CLI zu entfernen.

**npm** — wenn du schon **Node.js 22.19+ (22.x), 24.2+ (24.x), 25 oder 26** hast:

```bash
npm install -g @minimax-ai/code@latest --registry=https://registry.npmjs.org/ --ignore-scripts=false --include=optional --allow-scripts=@minimax-ai/code,better-sqlite3
```

Der npm-Befehl nutzt das öffentliche Registry, enthält die optionale SQLite-Dependency und erlaubt die Installations-Skripte von Paket und SQLite. Siehe [Installationsleitfaden](docs/installation.md) für Version-Pinning und Node.js-Kompatibilität.

Öffne dein Terminal neu und verifiziere die Installation:

```bash
mcode --version
mcode --help
```

Siehe den offiziellen [Schnellstart](https://agent.minimax.io/docs/cli/quick-start), [Funktionen](https://agent.minimax.io/docs/cli/features) und [Troubleshooting](https://agent.minimax.io/docs/cli/faq).

### 2. Anmelden oder eigenen API-Key mitbringen

Für ein Konto aus Festlandchina:

```bash
mcode login
```

Für ein Global-Konto:

```bash
mcode login --region global
```

Schließe die Anmeldung im Browser ab, öffne dann `mcode` und nutze `/status` für dein Konto, `/provider` für Credentials und `/model` zum Wechseln von Modellen oder Thinking-Effort. `mcode logout` meldet ab.

Token Plan erfordert ein Konto mit verfügbaren Credits. Builds aus diesem Repository und die publizierte npm-CLI `@minimax-ai/code@0.8.5` nutzen standardmäßig `~/.minimax` für Nutzerdaten (oder `~/.minimax-<profile>` bei `--profile <profile>` oder `MINIMAX_PROFILE`). `MINIMAX_DATA_DIR` oder `MAVIS_DATA_DIR` können das Datenverzeichnis übersteuern. Das `~/.minimax-code`-Installationsverzeichnis des Installers ist getrennt von Nutzerdaten. Siehe [Konten und Daten](docs/installation.md#accounts-and-data), bevor du Konfiguration und Sessions lokalisierst oder entfernst.

<details>
<summary><strong>Eigenen API-Key nutzen (BYOK: OpenAI, Anthropic oder Google Gemini)</strong></summary>

BYOK erfordert kein MiniMax-Login. Setze `MCODE_PROVIDER_API_KEY` in deiner aktuellen Shell und füge dann einen Provider hinzu. Ersetze Beispiel-URL, API-Format und Modellnamen durch die Werte deines Providers:

```bash
mcode provider add --name my-provider --base-url https://example.com/v1 \
  --api-format openai-completions --model my-model \
  --api-key-env MCODE_PROVIDER_API_KEY --use
mcode
```

Unterstützte `--api-format`-Protokolle: `openai-completions`, `openai-responses`, `anthropic-messages` und `google-generative-ai`.

`--use` testet das erste gelistete Modell vor dem Speichern und Auswählen; ein fehlgeschlagener Verbindungstest speichert nichts. Lass `--use` weg, um ohne Test zu speichern und ohne das Default-Modell zu ändern. Für eigene oder lokale Modelle füge `--context-limit 32768 --output-limit 4096` (positive Safe-Integers, angewandt auf jeden wiederholten `--model`) und ggf. `--support-image` hinzu. Konfigurierte Limits ansehen mit `mcode provider list --json`. Siehe [Modellbeispiele](docs/examples.md#2-choose-your-own-model) für Umgebungs-Setup, Verbindungschecks und Single-Run-`--model`-Overrides.

So hinzugefügte Provider liegen unter `custom_provider` in der `config.yaml` des aktiven Profils (inkl. optionaler Multi-Key-Rotation via `options.apiKeys`), während `minimax_api` der offiziellen MiniMax-API vorbehalten bleibt. Relays, die `Authorization: Bearer` auf einem Anthropic-kompatiblen Endpunkt verlangen, können eigene Header in `config.yaml` konfigurieren; siehe [Third-Party-Relays und eigene Auth-Header](docs/examples.md#third-party-relays-and-custom-auth-headers).

</details>

### 3. In deinem Projekt arbeiten

Öffne ein beliebiges Repository und starte die interaktive TUI, oder übergib eine Aufgabe direkt:

```bash
cd /path/to/your/project
mcode "Find a failing test, fix the implementation, and run the relevant tests."
```

`mcode init .` analysiert die Codebase und erzeugt Projektrichtlinien in `AGENTS.md`. Später mit `mcode --continue` (letzte Workspace-Session) oder `mcode --session` (interaktiver Picker) fortsetzen.

| Aktion | Shortcut / Befehl |
| --- | --- |
| Nachricht senden oder laufenden Turn lenken | `Enter` (oder `/steer <message>`) |
| Follow-up in Warteschlange, während ein Turn läuft | `Alt+Enter` |
| Gleichzeitige Side-Frage ohne Unterbrechung | `/btw <question>` |
| Workspace-Datei oder -Verzeichnis referenzieren | `@` |
| Plan-Mode umschalten / vollen Plan ansehen | `Shift+Tab` (`Ctrl+O` in Plan Review) |
| Permission-Modi wechseln (`ask`, `auto`, `full`) | `Alt+M` (oder `/permission`) |
| Lokale git-Änderungen reviewen / Goal oder Tasks verwalten | `/review` · `/goal` · `/tasks` |
| Kontext prüfen, kompaktieren, forken oder zurückspulen | `/context` · `/compact` · `/fork` · `/rewind` |
| Modelle, MCP-Server, Plugins und Einstellungen verwalten | `/model` · `/mcp` · `/plugins` · `/settings` |
| Laufende Aufgabe unterbrechen oder Panel schließen | `Esc` |

<details>
<summary><strong>Leichter Konversationsmodus & interaktive Starter-Beispiele</strong></summary>

**Leichte Konversationen (`--mode lightweight`)**: Für schnelles Q&A ohne Workspace-Kontext oder Tool-Schemata starte eine neue Root-Session mit `mcode --mode lightweight "Explain how DNS caching works."` oder `mcode exec --mode lightweight "Summarize the CAP theorem."`. Der Lightweight-Modus lässt Workspace-Instruktionen, Skills, Memory-Blöcke, MCP-Schemas und lokale Datei-Tools weg. Der Session-Modus ist bei der Erstellung fix (nicht kombinierbar mit `--session` oder `--continue`; Subagents, `/compact` und ACP bleiben Standard).

**Praktisches Pocket-Pet-Beispiel**: Baue einen Zero-Dependency-Browser-Fokus-Companion in zwei Prompts:

[![Pocket Pet: from a blinking face to a working focus companion](docs/assets/pocket-pet-demo.png)](docs/demo.md)

```bash
git clone https://github.com/MiniMax-AI/minimax-code.git
cd minimax-code
node examples/pocket-pet/setup.mjs ../my-pocket-pet
cd ../my-pocket-pet && node serve.mjs
```

Öffne `http://127.0.0.1:4173` (oder previewe die fertige App direkt aus diesem Checkout mit `node examples/pocket-pet/serve.mjs finished` und `?demo=1`). Die CLI zum Code-Editieren zu bitten erfordert ein MiniMax-Konto mit verfügbaren Credits oder eine kompatible BYOK-API; Modell-Calls können Kosten verursachen.

[Pocket-Pet-Walkthrough](examples/pocket-pet) · [Aufgezeichnete Demos](docs/demo.md) · [Kleines Code-Repair-Beispiel](examples/clamp) · [Modell-, Such- und MCP-Beispiele](docs/examples.md)

</details>

## Bunny-Koordinator (Preview)

Version `0.8.5` open-sourced **Bunny**, den Long-Horizon-Koordinations-Agenten von MiniMax Code („AI Chief“) in `packages/local-runtime-v2/src/service/bunny` und `packages/tui/src/tui/features/bunny`. Statt Kontext über isolierte Chat-Threads zu streuen, erhält Bunny eine kontinuierliche Hauptkonversation, gestützt durch:

- **Working-State-Ledger & Segment-Kompaktierung**: Persistiert Spaces, aktive Ziele und Task-State in einem eigenen SQLite-Store (`bunny-store`), während ältere Konversations-Segmente vor Ort kompaktiert werden.
- **Spaces & delegierte Assignments**: Organisiert parallele Workstreams in Spaces, dispatcht langlaufende Implementierungs-Tasks im Hintergrund und verifiziert Deliverables mit Read-only-Helfer-Subagents (`explore` und `verifier`).
- **Eigener TUI-Workflow**: Aktive Workline mit `/space [query | clear]` wechseln oder leeren, gelieferte Dateien mit `/library` browse-und zur produzierenden Task-Session springen, laufende Tasks via `/tasks` prüfen und mit `/new-bunny [message]` vor Ort ein frisches Konversations-Segment starten.

**Bunny ausprobieren**: In öffentlichen Produktions-Releases ist Bunny aktuell hinter der Konto-Rollout-Policy gated (`prod`-Builds sind default aus, bis per Policy aktiviert, und der `--bunny`-CLI-Flag ist für interne Distributions-Builds reserviert). Wenn du einen Source-Build aus diesem Repository fährst — oder eine Umgebung, in der `bunny.enabled: true` in `config.yaml` aktiv ist —, opte in der interaktiven TUI in Bunnys Hauptkonversation mit:

```bash
MCODE_TUI_DEFAULT_AGENT=bunny pnpm mcode
```

## Architektur und Source-Build

`TUI / exec / ACP → CliService → Local Applications → Session / Turn / Bunny / Agent Services → Pi / Model Providers / Sandboxed Tools`

| Pfad | Rolle in dieser Distribution |
| --- | --- |
| `packages/tui` | Interaktive Terminal-UI, Headless-`mcode exec` / `exec review` und `mcode acp`-Server. |
| `packages/local-runtime-v2` | In-Process Session-, Queue-, Turn-, Kompaktierungs-, Memory- und Bunny-Koordinator-Services. |
| `packages/harness` & `packages/agent-core` | Agent-Ausführungsschleife, Prompt-Zusammenstellung, Token-Buchhaltung, Cache-Breakpoints und Stream-Erholung. |
| `packages/agent-modules/*` | Modulare Runtime-Fähigkeiten: `context-manager`, `mcp`, `permission`, `plugin-hooks`, `skills`, `goal`, `cron`, `background-task`, `runaway-guard`, `system-reminder`, `session-report`, `conversation-contract`. |
| `packages/agent-tools` & `packages/browser-core` | Datei-/Such-/Bash-Tools, QuickJS-PTC-`run_code`-Sandbox-Host und controlled-tab Headless-Chrome-Automation. |
| `packages/local-runtime`, `packages/oauth-core`, `packages/mcode-tools-host` | SQLite-Storage, Permissions, Channel-Bridges, MiniMax-OAuth-Profile und kurzlebige Tool-Token-Leases. |
| `packages/code-sdk`, `packages/code-sdk-python`, `packages/code-acp` | Offizielles TypeScript-SDK, Python-SDK und Zero-Dependency-ACP-`npx`-Bootstrapper. |
| `third_party/pi-mono` & `third_party/sandbox-runtime` | Vendorisierte Modell-/TUI-Basis und Cross-Platform-OS-Sandbox-Runtime mit nativen Integritätschecks. |

### Build aus dem Source

Um MCode zu entwickeln oder diesen Checkout direkt zu fahren, installiere Git, **Node.js 22.19+ (22.x), 24.2+ (24.x), 25 oder 26** und **pnpm 9.12.0**. Halte den Checkout auf Windows auf einem lokalen NTFS-Volume außerhalb cloud-synchrone-Ordnern; das Preflight-Skript unten prüft das Volume, bevor pnpm Workspace-Links erzeugt.

```bash
git clone https://github.com/MiniMax-AI/minimax-code.git
cd minimax-code
node scripts/check-windows-source-location.mjs
pnpm install --frozen-lockfile
pnpm build
pnpm mcode
```

Der erste Build benötigt Internet-Zugriff, um öffentliche npm-Dependencies und das Integritäts-geprüfte `mcode-tools`-Bundle zu holen. Siehe [Source-Installationsleitfaden](docs/installation.md) für pnpm-Setup, System-Dependencies und Updates. Um deine gebaute CLI in einem anderen Projekt zu fahren:

```bash
node /absolute/path/to/minimax-code/dist/cli.js
```

Dieses Repository folgt **MiniMax Code 0.8.5** (`package.json` und `packages/tui/package.json`). Das publizierte npm-Paket zu installieren und aus dem Source zu bauen sind getrennte Pfade; gleiche Versions-Strings beweisen keine identische Build-Provenienz. Siehe [Source-Status und Evidenz-Baseline](docs/open-source-status.md#version-and-evidence-baseline) und [Architektur-Grenzen](docs/architecture.md).

## Deinstallation

Schließe laufende MCode-Sessions (inkl. Editor-ACP-Integrationen) vor der Deinstallation. Lokalisieren die aktive Binary zuerst mit `command -v mcode` (macOS / Linux / WSL) oder `Get-Command mcode -All` (PowerShell), dann die passende Installationsmethode unten erweitern. Die aktuellen offiziellen Install-Skripte bieten **kein** Deinstallations-Flag.

<details>
<summary><strong>Offizielle Skript-Installation, npm Global-Paket oder optionale Nutzerdaten entfernen</strong></summary>

#### Mit offiziellem Skript installiert

Die Befehle unten entfernen das Default-Installationsverzeichnis, inkl. Launcher, geladene Releases und jeder Installer-verwalteten Node.js-Runtime. Ersetze `MCODE_INSTALL_DIR`, wenn du einen eigenen Pfad genutzt hast. Prüfe das Verzeichnis zuerst: frühe Source-Builds lagerten Nutzerdaten unter `~/.minimax-code`, und ein eigenes Datenverzeichnis kann sich mit der Installation überschneiden. Sichere Konfiguration oder Sessions, die du behalten willst, vor dem Löschen.

**macOS / Linux / WSL**

```bash
rm -rf -- "$HOME/.minimax-code"
```

Entferne den Kommentar `# MiniMax Code CLI` und die folgende PATH-Zeile (`export PATH="/absolute/install/path/bin:$PATH"`, oder `fish_add_path -g "/absolute/install/path/bin"` für fish) aus dem Shell-Profil, das der Installer aktualisiert hat (`~/.zshrc`, `~/.bashrc` / `~/.bash_profile` / `~/.profile`, oder `~/.config/fish/config.fish`). Unverwandte PATH-Einträge behalten. Der Installer überspringt diesen Edit, wenn `MCODE_NO_MODIFY_PATH` gesetzt war oder der Pfad schon vorhanden war.

**Windows (PowerShell)**

```powershell
Remove-Item -LiteralPath "$env:USERPROFILE\.minimax-code" -Recurse -Force
```

Öffne **Umgebungsvariablen für dein Konto bearbeiten**, editiere den Benutzer-**Path** und entferne nur den Installationseintrag (default `%USERPROFILE%\.minimax-code`, der expandiert erscheinen kann). Der Windows-Installer aktualisiert den Benutzer-Path statt deines PowerShell-Profils; `MCODE_NO_MODIFY_PATH` überspringt dieses persistente Update.

#### Mit npm installiert oder aus Source gebaut

Nutze dieselbe npm-Installation/präfix, mit der du MCode installiert hast:

```bash
npm uninstall -g @minimax-ai/code
```

Für einen Source-Checkout: Arbeit speichern und nur das geklonte Verzeichnis entfernen; siehe [Aktualisieren oder entfernen](docs/installation.md#update-or-remove). Terminal neu öffnen (Editoren mit integrierten Terminals komplett neu starten) und `command -v mcode` oder `Get-Command mcode -All` erneut laufen lassen, um die Entfernung zu bestätigen.

#### Optional: lokale Nutzerdaten löschen

Die CLI-Deinstallation lässt separat gespeicherte Nutzerdaten bestehen. Bestätige dein aktives Datenverzeichnis via [Konten und Daten](docs/installation.md#accounts-and-data) und sichere alles, was du brauchst — andere MCode-Installationen können es teilen. Nur für das Default-Verzeichnis `~/.minimax`:

```bash
# macOS / Linux / WSL — löscht Default-Nutzerdaten dauerhaft
rm -rf -- "$HOME/.minimax"
```

```powershell
# Windows — löscht Default-Nutzerdaten dauerhaft
Remove-Item -LiteralPath "$env:USERPROFILE\.minimax" -Recurse -Force
```

Benannte Profile nutzen `~/.minimax-<profile>`, und `MINIMAX_DATA_DIR` / `MAVIS_DATA_DIR` wählen eigene Pfade. Lösche nur konkrete Verzeichnisse, die du verwerfen willst (nie Wildcards), und entferne MCode-Umgebungsvariablen, die du Shell-Profilen hinzugefügt hast.

</details>

## Dokumentation und Mitwirken

- **Leitfäden**: [Installation und Updates](docs/installation.md) · [Beispiele](docs/examples.md) · [TUI-Changelog](packages/tui/CHANGELOG.md) · [TUI-Statuszeile](packages/tui/docs/status-line-config.md)
- **Erweiterbarkeit**: [Ein Plugin autorieren](docs/plugins/README.md) · [Plugin-V1-Paketformat](docs/plugins/package-format-v1.md) · [Hook-Nachrichten](docs/hooks.md)
- **SDKs & ACP**: [TypeScript-SDK](packages/code-sdk/README.md) · [Python-SDK](packages/code-sdk-python/README.md) · [ACP-Launcher](packages/code-acp/README.md)
- **Projekt & Governance**: [Technischer Bericht (arXiv)](https://arxiv.org/abs/2612.13801) ([PDF](docs/MiniMax_Code_Technical_Report.pdf)) · [Alle Dokumentation](docs/README.md) · [Architektur](docs/architecture.md) · [Fähigkeiten & Privacy-Grenzen](docs/tui-capabilities.md) · [Contributor-Leitfaden](CONTRIBUTING.md) · [Sicherheitspolitik](SECURITY.md)

Englisch ist die primäre Dokumentationssprache. Der [chinesische README](README_ZH.md) spiegelt diese Seite.

Derzeit werden Code- und Dokumentations-Pull-Requests nur von Repository-Collaborators angenommen. Wenn du kein Collaborator bist, aber eine Idee oder einen Vorschlag hast, eröffne bitte ein [Issue](https://github.com/MiniMax-AI/minimax-code/issues/new/choose), damit wir es besprechen können. Entferne Secrets, Kontodetails und private Projektinhalte aus Meldungen.

## Desktop-App und Support

<a href="https://code.minimax.io/about" title="MiniMax Code herunterladen">
  <img src="docs/assets/desktop-download-en.png" alt="MiniMax Code Desktop-App — klicken zum Herunterladen" width="100%" />
</a>

[Für macOS oder Windows herunterladen](https://code.minimax.io/about) · [Problem melden oder Frage stellen](https://github.com/MiniMax-AI/minimax-code/issues/new/choose)

Dieses Repository hostet auch Issue-Reporting für die MiniMax-Code-Desktop-App. Der publizierte Source deckt Terminal-TUI, Headless-CLI, SDKs, ACP und eingebettete lokale Runtime ab; er enthält nicht den UI-Source der Desktop-Anwendung. Wähle beim Eröffnen eines Issues das betroffene Produkt. Für einen Desktop-Bug die App-Version, das Betriebssystem und eine Log-Upload-ID aus **Settings → General → Upload logs** beifügen, falls verfügbar. Für einen CLI-Bug `mcode --version`, deine Einstiegs-Surface und eine minimale Reproduktion beifügen. Credentials und private Projektinhalte aus Meldungen entfernen.

## Feedback und Kontakt

| Kanal | Nutzen für |
| --- | --- |
| [GitHub Issues](https://github.com/MiniMax-AI/minimax-code/issues/new/choose) | Öffentliche Bug-Reports, Feature-Wünsche und Fragen zu CLI, SDKs, ACP oder Desktop-App. |
| [MiniMaxCode@minimax.io](mailto:MiniMaxCode@minimax.io) | Allg. Feedback und Support-Anfragen. |
| [security.mcode@minimax.io](mailto:security.mcode@minimax.io) | Private Vulnerability-Reports. Reproduktionsdetails und geschwärzte Evidenz hierher senden; siehe [Security](SECURITY.md). |
| [Discord](https://minimax.io/discord) | Community-Diskussion und Feedback. |
| [Feishu-Feedback-Gruppe QR-Code](https://cdn.hailuoai.com/hailuo-video-web/public_assets/minimax_code_feishu_group_url.png) | Chinesisches Community-Feedback. Mit Feishu scannen oder QR-Code in der chinesischen Desktop-App im Benutzermenü → **Contact us → Feishu** finden. |

Folle [@MiniMax_Code auf X](https://x.com/MiniMax_Code) für Updates. Vulnerability-Details, Credentials und private Projektinhalte aus öffentlichen Issues und Community-Chats fernhalten.

## Zitation

Wenn MiniMax Code oder unser Harness-Effizienz-Framework in deiner Forschung oder Ingenieursarbeit nützlich ist, zitiere bitte unseren technischen Bericht:

```bibtex
@misc{minimaxcode2026harness,
  title={MiniMax Code: Harness Engineering for Agent Efficiency},
  author={{MiniMax Code} and Bowen Mao and Canyu Cai and Chenhao Zhang and Chunfu Zhou and Dian Li and Dongyang Lian and Fanjing Luo and Guang Zheng and Hanyu Wang and Haotian Long and Hezijian Xiao and Honglin Wang and Hongyan Li and Jiachen Yu and Jiahao Zheng and Jue Dong and Junjie Yan and Kewei Li and Li Xiong and Lirui Wang and Minlong Zhou and Peng Yu and Qihua Han and Qiyue Sun and Shijie Xie and Shuangyuan Wang and Sijie Tong and Tao He and Wenhui Gu and Xiaojie Wu and Xiaoyu Que and Xihao Song and Yan Zhang and Yixuan Diao and Yonghong Duan and Yuan He and Yuan Li and Yuping Guo and Yuting Tao and Zhen Wang and Zhixuan Li and Zijie Han},
  year={2026},
  eprint={2612.13801},
  archivePrefix={arXiv},
  primaryClass={cs.SE},
  url={https://arxiv.org/abs/2612.13801}
}
```

## Lizenz

First-Party-Code defaultet zu [MIT](LICENSE). Bestehende Datei- und Paket-Lizenzen bleiben bestehen. Siehe [Third-Party-Hinweise](THIRD_PARTY_NOTICES.md) und [Lizenz-Status](LICENSE-STATUS.md) für Dependencies, Assets und `mcode-tools`.