<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/wordmark-light.svg">
    <img src="docs/assets/wordmark-light.svg" alt="MiniMax Code" width="760">
  </picture>
</p>

<h1 align="center">MiniMax Code</h1>
<p align="center">Harnais de codage agentique open-source et runtime local — TUI terminal, CLI headless, SDK TypeScript et Python, serveur ACP, et le coordinateur multi-lignes Bunny.</p>
<p align="center">
  <a href="https://code.minimax.io/about"><strong>Télécharger MCode</strong></a> ·
  <a href="#quick-start"><strong>Installer la CLI</strong></a> ·
  <a href="#technical-report">Rapport technique</a> ·
  <a href="#core-capabilities">Capacités</a> ·
  <a href="#programmatic-surfaces-cli-sdks-and-acp">SDK et ACP</a> ·
  <a href="#bunny-coordinator-preview">Bunny (aperçu)</a> ·
  <a href="docs/README.md">Documentation</a> ·
  <a href="CONTRIBUTING.md">Contribuer</a>
</p>
<p align="center"><strong>English</strong> · <a href="README_ZH.md">简体中文</a> · <a href="README_FR.md">Français</a></p>
<p align="center">
  <a href="https://code.minimax.io/about"><img src="docs/assets/download.svg" alt="Télécharger MiniMax Code : macOS, Windows et CLI"></a>
  <a href="https://arxiv.org/abs/2612.13801"><img src="docs/assets/arxiv.svg" alt="arXiv: 2612.13801"></a>
  <img src="docs/assets/source-preview.svg" alt="Aperçu du source">
  <img src="docs/assets/node.svg" alt="Compatibilité : Node.js 22.19+, 24.2+, 25 et 26">
  <a href="LICENSE-STATUS.md"><img src="docs/assets/license.svg" alt="Licence par défaut first-party : MIT"></a>
</p>

**MiniMax Code (`mcode`, v0.8.5)** associe un agent de codage terminal interactif à un runtime agentique in-process. Utilisez-le avec un compte MiniMax / Token Plan ou apportez votre propre clé API sur les protocoles OpenAI, Anthropic et Google Gemini — depuis un terminal interactif, des pipelines CI, des applications Node.js et Python, ou des éditeurs Agent Client Protocol (ACP).

| Pilier | Ce qui est livré dans ce dépôt |
| --- | --- |
| **Coordinateur Bunny (aperçu)** | Conversation principale « AI Chief » de longue durée adossée à un registre d'état de travail SQLite, compaction de segments, **Spaces** parallèles (`/space`), **Assignments** délégués, et un navigateur de livrables (`/library`). |
| **PTC et ingénierie de contexte** | Orchestration d'outils QuickJS WebAssembly activée par défaut (`run_code`), `store` / `load` de session, scripts réutilisables, et compaction automatique amicale au cache qui préserve les commandes de travail et les impasses. |
| **Runtime multi-surfaces** | TUI terminal interactif (`mcode`), runner CI headless (`mcode exec` et `exec review`), SDK [TypeScript](packages/code-sdk/README.md) et [Python](packages/code-sdk-python/README.md) officiels, et serveur éditeur [ACP](packages/code-acp/README.md). |
| **Modèles ouverts, MCP et bac à sable** | MiniMax Token Plan ou BYOK 4 protocoles (OpenAI, Anthropic, Gemini), budgétisation de médias multimodaux, OAuth MCP distant + `tool_search`, Plugin V1 + Hooks, Chrome headless `run_script`, et sandboxing OS. |

<p align="center"><a href="https://arxiv.org/abs/2612.13801">Lire le rapport technique sur arXiv →</a> · <a href="docs/architecture.md">Explorer l'architecture du runtime →</a> · <a href="packages/tui/CHANGELOG.md">Nouveautés de 0.8.5 →</a> · <a href="docs/demo.md">Voir les démos enregistrées →</a></p>

## Rapport technique

**MiniMax Code : ingénierie de harnais pour l'efficacité des agents** — [arXiv:2612.13801](https://arxiv.org/abs/2612.13801) · [arXiv PDF](https://arxiv.org/pdf/2612.13801) · [GitHub PDF](docs/MiniMax_Code_Technical_Report.pdf) · [简体中文 PDF](docs/MiniMax_Code_Technical_Report_ZH.pdf)

Les harnais d'agents sont souvent réduits à de fines enveloppes autour d'un modèle, mais exécuter le même checkpoint M4 sur huit harnais de codage courants avec 230 tâches montre que si les meilleurs scores convergent, le coût en tokens par tâche varie presque au triple. Parce qu'un agent qui économise du calcul en épuisant son utilisateur déplace simplement la facture vers un impôt d'attention humaine, nous formulons l'efficacité système entière — travail accepté par unité de ressource rare sous un garde-fou de qualité non-inférieure — à travers trois couches centrées sur l'humain : *efficacité de tokens* (éliminer la relecture quadratique du contexte), *efficacité d'attention* (libérer les développeurs de la supervision multi-fenêtres via la coordination asymétrique de modèles), et *efficacité de levier* (emballer des workflows éprouvés en skills, plugins et Mini Apps réutilisables qui composent à travers les tâches). Ingénieré sur les trois couches, MiniMax Code se tient sur la frontière de Pareto — égale la qualité frontière de Claude Code avec **57 % de tokens en moins** (moins de la moitié du coût en tokens par tâche), sans harnais qui score plus haut avec moins de tokens — et est open-sourcé sous licence MIT.

![Efficacité système entière dans MiniMax Code : efficacité agentique en trois couches et frontière de Pareto de huit harnais sur 230 tâches](docs/assets/technical-report-overview.png)

## Capacités principales

### Harnais agentique et Programmatic Tool Calling (PTC)

- **Orchestration d'outils QuickJS activée par défaut (`run_code`)** : au lieu d'un aller-retour par appel d'outil par tour, l'agent écrit des programmes JavaScript sandboxés dans un worker QuickJS WebAssembly embarqué pour regrouper des appels `read`, `grep`, `glob` et `web_fetch` parallèles, filtrer localement les grandes sorties, et renvoyer des résultats structurés compacts dans le contexte du modèle. Le `store` / `load` local à session optionnel (`beta.ptcStore`) et les scripts réutilisables (`beta.ptcScripts`) gardent l'état multi-étapes hors de l'historique de prompt ; passez `--no-ptc` pour des appels d'outils directs.
- **Ingénierie de contexte amicale au cache** : compaction automatique budgétée en tokens (`compactionTriggerAt`, `compaction.model` dédié, et réutilisation du préfixe de prompt-cache BYOK) résume les trajectoires longues tout en conservant les commandes copiables et les impasses écartées. Inspectez et remodelez l'historique à tout moment avec `/context`, `/compact`, `/fork` et `/rewind`.
- **Tours de longue durée résilients** : budgets de reprise unifiés qui respectent `Retry-After` et les en-têtes de réinitialisation de rate-limit, récupèrent les streams interrompus, détectent les boucles de répétition, et réessaient automatiquement les tours qui épuisent leur budget de sortie pendant le raisonnement.

### Exécution multi-agents, questions latérales et coordinateur Bunny

- **Sous-agents et travail d'arrière-plan de 24 heures** : délégez l'exploration, l'implémentation ou la vérification bornées à des sous-agents intégrés (`explore`, `worker`, `verifier`), personnalisés ou définis par Plugin. Exécutez des commandes shell d'arrière-plan avec `timeout_ms` jusqu'à 24 heures (`86400000` ms) et inspectez la progression vive via `/tasks`.
- **Questions latérales concurrentes (`/btw`)** : posez une question latérale depuis la frontière de session engagée la plus récente pendant qu'un tour long tourne — disponible dans le TUI interactif (`/btw`) et les éditeurs ACP (`mcode/session/btw`) sans interrompre ni polluer la conversation principale.
- **Plan, Review et mode Objectif autonome** : basculez le Plan Mode (`Shift+Tab` / `/plan`, vue complète via `Ctrl+O`), auditez les diffs locaux avec `/review` ou `mcode exec review`, exécutez des objectifs multi-tours bornés avec des budgets de tokens `/goal`, et associez un second modèle optionnel pour des vérifications d'architecture dans les builds source/test (`/advisor` / `--advisor`).
- **Coordinateur Bunny (aperçu)** : runtime « AI Chief » multi-lignes open-sourcé (`packages/local-runtime-v2/src/service/bunny`) avec registre d'état de travail SQLite persistant, compaction de segments, lignes de travail **Spaces** (`/space`), **Assignments** délégués, et navigateur d'artefacts livrés (`/library`).

### Écosystème de modèles ouverts, entrées multimodales et extensibilité

- **Compte MiniMax ou BYOK 4 protocoles** : connectez-vous avec un compte MiniMax (`cn` ou `global`), ou reliez des endpoints tiers et auto-hébergés parlant `anthropic-messages`, `openai-completions`, `openai-responses`, ou `google-generative-ai` natif (Gemini), avec rotation multi-clés (`options.apiKeys`) et en-têtes de relais personnalisés.
- **Multimodal et budgétisation de médias** : traitez images, PDF, audio et vidéo sur les modèles qui déclarent le support, adossés à des limites d'encodage `requestMedia` unifiées et une récupération automatique de requête trop grande (HTTP 413), plus les médias `mcode-tools` et les connecteurs gérés.
- **OAuth MCP distant et divulgation progressive d'outils** : autorisez les serveurs MCP protégés par OAuth via `/mcp` ou `mcode mcp login <name>` (y compris les serveurs `.mcp.json` de `--project`, les serveurs `--plugin` locaux, et le collage d'URL `--no-browser` sur SSH). Les catalogues dépassant 64 outils MCP chargent les schémas à la demande via `tool_search`.
- **Plugin V1, Hooks et sandboxing OS** : étendez MCode avec le Marketplace officiel ou des Plugins locaux ([spécification Plugin V1](docs/plugins/package-format-v1.md), JSON Schemas publics, et `pnpm check:plugin`), [Hooks](docs/hooks.md) de cycle de vie synchrones, automatisation Chrome headless à onglet contrôlé (`run_script`), garde-fous de suppression corbeille récupérables, et sandboxing OS natif (`third_party/sandbox-runtime`).

Les fonctions de compte, mises à jour, retours et diagnostics bornés sont aussi inclus. Les services gérés exigent un accès réseau et une autorisation de compte ; voir [capacités et frontières de service](docs/tui-capabilities.md).

## Surfaces programmatiques : CLI, SDK et ACP

Chaque surface pilote le même runtime local et le même magasin de sessions persisté (`~/.minimax` par défaut, ou `~/.minimax-<name>` avec `--profile <name>` / `MINIMAX_PROFILE`).

| Surface | Point d'entrée | Idéal pour |
| --- | --- | --- |
| **TUI interactif** | `mcode [prompt]` | Codage terminal quotidien, revue plan/diff, permissions interactives, `/btw`, gestion de session. |
| **CLI headless** | `mcode exec [prompt]` | Pipelines CI, automatisation shell, exécutions `--output-schema` structurées, évaluations par lots. |
| **Revue de diff headless** | `mcode exec review` | Revue de code automatisée des changements locaux stagés, non stagés et non suivis. |
| **SDK TypeScript** | [@minimax-ai/code-sdk](packages/code-sdk/README.md) | Incrustez `mcode` dans des services Node.js, bots CI ou orchestrateurs sans dépendance runtime. |
| **SDK Python** | [minimax-code-sdk](packages/code-sdk-python/README.md) | Pilotez des threads async multi-tours (`MCode`) ou bloquants (`SyncMCode`) depuis des workflows Python 3.10+. |
| **Serveur ACP** | `mcode acp` / [@minimax-ai/code-acp](packages/code-acp/README.md) | Reliez les éditeurs et clients supportant Agent Client Protocol (Zed, JetBrains, Neovim, et autres). |

<details>
<summary><strong>Exemple SDK TypeScript</strong> (<code>npm install @minimax-ai/code-sdk</code>)</summary>

```ts
import { MCode } from "@minimax-ai/code-sdk";

const mcode = new MCode();
const thread = mcode.startThread({
  cwd: "/path/to/repo",
  permission: "smart",
});

const turn = await thread.run("Diagnostique et corrige la suite de tests en échec", {
  files: ["./ci.log"],
  timeoutMs: 10 * 60_000,
});
console.log(thread.id, turn.finalResponse, turn.usage);
```

Voir [packages/code-sdk/README.md](packages/code-sdk/README.md) pour le streaming (`runStreamed`), la reprise de thread (`resumeThread`) et la résolution du binaire CLI.

</details>

<details>
<summary><strong>Exemple SDK Python</strong> (<code>pip install minimax-code-sdk</code> ou <code>uv add minimax-code-sdk</code>)</summary>

```python
import asyncio
from minimax_code import MCode, ThreadOptions


async def main() -> None:
    client = MCode()
    thread = client.start_thread(ThreadOptions(cwd=".", permission="smart"))

    turn = await thread.run("Résume ce dépôt en une phrase.")
    print(turn.final_response, turn.usage)

    # Reprends la même session de workspace plus tard via thread.id
    resumed = client.resume_thread(thread.id, ThreadOptions(cwd="."))
    print((await resumed.run("Liste ses packages de premier niveau.")).final_response)


asyncio.run(main())
```

Un client synchrone `SyncMCode` et un générateur async `run_streamed()` sont aussi inclus ; voir [packages/code-sdk-python/README.md](packages/code-sdk-python/README.md).

</details>

<details>
<summary><strong>Exemples CLI headless et lanceur ACP</strong></summary>

```bash
# Streaming JSON headless ou sortie contrainte par schéma en CI
mcode exec --cwd /path/to/repo --permission smart --output-format stream-json "Corrige les erreurs de lint"

# Revue automatisée des changements de workspace non engagés
mcode exec review --cwd /path/to/repo -o review-report.md

# Lanceur ACP sans dépendance (répond immédiatement à ACP initialize en réutilisant ou amorçant mcode)
npx -y @minimax-ai/code-acp@latest acp
```

`mcode acp` supporte `--profile <name>`, la configuration `contextWindow` et le rapport d'usage, des catalogues `models` structurés avec `session/set_model`, et des questions latérales concurrentes `mcode/session/btw`.

</details>

## Démarrage rapide

### 1. Installer MCode

> Vous cherchez l'application bureau ? **[Télécharger MiniMax Code pour macOS ou Windows →](https://code.minimax.io/about)** (voir [Application bureau et support](#desktop-app-and-support)).

Utilisez l'installeur officiel de votre plateforme. Il installe la dernière CLI, prépare un runtime Node.js compatible si besoin, et n'exige ni `sudo` ni privilèges administrateur. Alpine / musl Linux n'est pas supporté par l'installeur une commande.

**macOS / Linux / WSL**

```bash
curl -fsSL https://filecdn.minimax.chat/public/install.sh | bash
```

**Windows (PowerShell)**

```powershell
irm https://filecdn.minimax.chat/public/install.ps1 | iex
```

Les scripts installent dans `~/.minimax-code` sur macOS / Linux / WSL et `%USERPROFILE%\.minimax-code` sur Windows. Les lanceurs sont `bin/mcode` et `bin/mcode-tools` sur POSIX, ou `mcode.cmd` / `mcode.ps1` et `mcode-tools.cmd` / `mcode-tools.ps1` sur Windows. Fixez `MCODE_INSTALL_DIR` avant l'installation pour choisir un autre emplacement. Voir [Désinstaller](#uninstall) pour retirer la CLI.

**npm** — si vous avez déjà **Node.js 22.19+ (22.x), 24.2+ (24.x), 25 ou 26** :

```bash
npm install -g @minimax-ai/code@latest --registry=https://registry.npmjs.org/ --ignore-scripts=false --include=optional --allow-scripts=@minimax-ai/code,better-sqlite3
```

La commande npm utilise le registre public, inclut la dépendance SQLite optionnelle, et autorise les scripts d'installation du paquet et de SQLite. Voir le [guide d'installation](docs/installation.md) pour l'épinglage de version et la compatibilité Node.js.

Rouvrez votre terminal et vérifiez l'installation :

```bash
mcode --version
mcode --help
```

Voir le [démarrage rapide](https://agent.minimax.io/docs/cli/quick-start), les [fonctionnalités](https://agent.minimax.io/docs/cli/features) et le [dépannage](https://agent.minimax.io/docs/cli/faq) officiels.

### 2. Connectez-vous ou apportez votre clé API

Pour un compte Chine continentale :

```bash
mcode login
```

Pour un compte Global :

```bash
mcode login --region global
```

Terminez la connexion dans votre navigateur, puis ouvrez `mcode` et utilisez `/status` pour vérifier votre compte, `/provider` pour gérer les identifiants, et `/model` pour changer de modèle ou d'effort de réflexion. Exécutez `mcode logout` pour vous déconnecter.

Token Plan exige un compte avec des crédits disponibles. Les builds de ce dépôt et la CLI npm publiée `@minimax-ai/code@0.8.5` utilisent `~/.minimax` par défaut pour les données utilisateur (ou `~/.minimax-<profile>` quand `--profile <profile>` ou `MINIMAX_PROFILE` est choisi). `MINIMAX_DATA_DIR` ou `MAVIS_DATA_DIR` peut remplacer le répertoire de données. Le répertoire d'installation `~/.minimax-code` de l'installeur est séparé des données utilisateur. Voir [Comptes et données](docs/installation.md#accounts-and-data) avant de localiser ou retirer configuration et sessions.

<details>
<summary><strong>Utilisez votre propre clé API (BYOK : OpenAI, Anthropic ou Google Gemini)</strong></summary>

BYOK n'exige pas de connexion MiniMax. Fixez `MCODE_PROVIDER_API_KEY` dans votre shell courant, puis ajoutez un provider. Remplacez l'URL d'exemple, le format d'API et le nom de modèle par les valeurs de votre provider :

```bash
mcode provider add --name my-provider --base-url https://example.com/v1 \
  --api-format openai-completions --model my-model \
  --api-key-env MCODE_PROVIDER_API_KEY --use
mcode
```

Protocoles `--api-format` supportés : `openai-completions`, `openai-responses`, `anthropic-messages`, et `google-generative-ai`.

`--use` teste le premier modèle listé avant de sauvegarder et le sélectionner ; un test de connexion échoué ne sauvegarde rien. Omettez `--use` pour sauvegarder sans tester ni changer le modèle par défaut. Pour des modèles personnalisés ou locaux, ajoutez `--context-limit 32768 --output-limit 4096` (entiers sûrs positifs appliqués à chaque `--model` répété) et `--support-image` le cas échéant. Inspectez les limites configurées avec `mcode provider list --json`. Voir les [exemples de modèles](docs/examples.md#2-choose-your-own-model) pour la configuration d'environnement, les vérifications de connexion, et les remplacements `--model` ponctuels.

Les providers ajoutés ainsi sont stockés sous `custom_provider` dans le `config.yaml` du profil actif (y compris la rotation multi-clés optionnelle via `options.apiKeys`), tandis que `minimax_api` reste réservé à l'API MiniMax officielle. Les relais exigeant `Authorization: Bearer` sur un endpoint compatible Anthropic peuvent configurer des en-têtes personnalisés dans `config.yaml` ; voir [Relais tiers et en-têtes d'auth personnalisés](docs/examples.md#third-party-relays-and-custom-auth-headers).

</details>

### 3. Travaillez dans votre projet

Ouvrez n'importe quel dépôt et lancez le TUI interactif, ou passez une tâche initiale directement :

```bash
cd /path/to/your/project
mcode "Trouve un test en échec, corrige l'implémentation, et lance les tests concernés."
```

Exécutez `mcode init .` pour analyser le code de base et générer un guide de projet dans `AGENTS.md`. Reprenez plus tard avec `mcode --continue` (dernière session de workspace) ou `mcode --session` (sélecteur interactif).

| Action | Raccourci / commande |
| --- | --- |
| Envoyer un message ou diriger le tour en cours | `Enter` (ou `/steer <message>`) |
| Mettre en file un suivi pendant un tour | `Alt+Enter` |
| Poser une question latérale sans interrompre | `/btw <question>` |
| Référencer un fichier ou répertoire du workspace | `@` |
| Basculer le Plan Mode / revoir le plan complet | `Shift+Tab` (`Ctrl+O` en Plan Review) |
| Changer de mode de permission (`ask`, `auto`, `full`) | `Alt+M` (ou `/permission`) |
| Revoir les changements git locaux / gérer Goal ou Tasks | `/review` · `/goal` · `/tasks` |
| Inspecter le contexte, compacter, forker, rembobiner | `/context` · `/compact` · `/fork` · `/rewind` |
| Gérer modèles, serveurs MCP, plugins, préférences | `/model` · `/mcp` · `/plugins` · `/settings` |
| Interrompre une tâche en cours ou fermer un panneau | `Esc` |

<details>
<summary><strong>Mode conversation léger et exemples de démarrage interactifs</strong></summary>

**Conversations légères (`--mode lightweight`)** : pour un Q&A rapide sans contexte de workspace ni schémas d'outils, démarrez une nouvelle session racine avec `mcode --mode lightweight "Explique comment fonctionne le cache DNS."` ou `mcode exec --mode lightweight "Résume le théorème CAP."`. Le mode léger omet les instructions de workspace, les Skills, les blocs de mémoire, les schémas MCP et les outils de fichiers locaux. Le mode de session est figé à la création (non combinable avec `--session` ou `--continue` ; sous-agents, `/compact` et ACP restent standards).

**Exemple Pocket Pet concret** : construisez un compagnon de focus navigateur sans dépendance en deux prompts :

[![Pocket Pet : d'un visage clignotant à un compagnon de focus fonctionnel](docs/assets/pocket-pet-demo.png)](docs/demo.md)

```bash
git clone https://github.com/MiniMax-AI/minimax-code.git
cd minimax-code
node examples/pocket-pet/setup.mjs ../my-pocket-pet
cd ../my-pocket-pet && node serve.mjs
```

Ouvrez `http://127.0.0.1:4173` (ou prévisualisez l'app terminée depuis ce checkout avec `node examples/pocket-pet/serve.mjs finished` et `?demo=1`). Demander à la CLI d'éditer du code exige un compte MiniMax avec crédits disponibles ou une API BYOK compatible ; les appels de modèle peuvent engendrer des frais.

[Walkthrough Pocket Pet](examples/pocket-pet) · [Démos enregistrées](docs/demo.md) · [Petit exemple de réparation de code](examples/clamp) · [Exemples modèles, recherche et MCP](docs/examples.md)

</details>

## Coordinateur Bunny (aperçu)

La version `0.8.5` open-source **Bunny**, l'agent coordinateur de longue durée de MiniMax Code (« AI Chief ») dans `packages/local-runtime-v2/src/service/bunny` et `packages/tui/src/tui/features/bunny`. Au lieu de disperser le contexte à travers des threads de chat isolés, Bunny maintient une conversation principale continue adossée à :

- **Registre d'état de travail et compaction de segments** : persiste espaces, objectifs actifs et état de tâches dans un magasin SQLite dédié (`bunny-store`) tout en compactsant sur place les segments de conversation plus anciens.
- **Spaces et Assignments délégués** : organise les flux de travail parallèles en Spaces, dispatche en arrière-plan les tâches d'implémentation longues, et vérifie les livrables avec des sous-agents auxiliaires en lecture seule (`explore` et `verifier`).
- **Workflow TUI dédié** : basculez ou videz la ligne de travail active avec `/space [query | clear]`, parcourez les fichiers livrés et sautez à la session de tâche productrice avec `/library`, inspectez les tâches en cours via `/tasks`, et démarrez un nouveau segment de conversation sur place avec `/new-bunny [message]`.

**Essayer Bunny** : dans les releases de production publiques, Bunny est actuellement sous la politique de déploiement par compte (les builds `prod` sont par défaut off jusqu'à activation par politique, et le drapeau CLI `--bunny` est réservé aux builds de distribution interne). Quand vous exécutez un build source depuis ce dépôt — ou un environnement où `bunny.enabled: true` est actif dans `config.yaml` — optez pour la conversation principale de Bunny dans le TUI interactif avec :

```bash
MCODE_TUI_DEFAULT_AGENT=bunny pnpm mcode
```

## Architecture et build source

`TUI / exec / ACP → CliService → Local Applications → Session / Turn / Bunny / Agent Services → Pi / Model Providers / Sandboxed Tools`

| Chemin | Rôle dans cette distribution |
| --- | --- |
| `packages/tui` | UI terminal interactif, `mcode exec` / `exec review` headless, et serveur `mcode acp`. |
| `packages/local-runtime-v2` | Services de session, file, tour, compaction, mémoire et coordinateur Bunny in-process. |
| `packages/harness` et `packages/agent-core` | Boucle d'exécution de l'agent, assemblage de prompt, comptage de tokens, points de rupture de cache, et récupération de stream. |
| `packages/agent-modules/*` | Capacités runtime modulaires : `context-manager`, `mcp`, `permission`, `plugin-hooks`, `skills`, `goal`, `cron`, `background-task`, `runaway-guard`, `system-reminder`, `session-report`, `conversation-contract`. |
| `packages/agent-tools` et `packages/browser-core` | Outils fichier/recherche/bash, hôte de sandbox QuickJS PTC `run_code`, et automatisation Chrome headless à onglet contrôlé. |
| `packages/local-runtime`, `packages/oauth-core`, `packages/mcode-tools-host` | Stockage SQLite, permissions, ponts de canal, profils OAuth MiniMax, et baux de tokens d'outils courts. |
| `packages/code-sdk`, `packages/code-sdk-python`, `packages/code-acp` | SDK TypeScript officiel, SDK Python, et amorceur ACP `npx` sans dépendance. |
| `third_party/pi-mono` et `third_party/sandbox-runtime` | Fondations modèle/TUI vendorées et runtime de sandbox OS cross-platform avec vérifications d'intégrité natives. |

### Build depuis les sources

Pour développer MCode ou exécuter ce checkout directement, installez Git, **Node.js 22.19+ (22.x), 24.2+ (24.x), 25 ou 26**, et **pnpm 9.12.0**. Sous Windows, gardez le checkout sur un volume NTFS local hors des dossiers synchronisés par le cloud ; le script de pré-vol ci-dessous vérifie le volume avant que pnpm ne crée les liens de workspace.

```bash
git clone https://github.com/MiniMax-AI/minimax-code.git
cd minimax-code
node scripts/check-windows-source-location.mjs
pnpm install --frozen-lockfile
pnpm build
pnpm mcode
```

Le premier build exige un accès internet pour récupérer les dépendances npm publiques et le bundle `mcode-tools` vérifié par intégrité. Voir le [guide d'installation source](docs/installation.md) pour la configuration pnpm, les dépendances système et les mises à jour. Pour exécuter votre CLI buildée dans un autre projet :

```bash
node /absolute/path/to/minimax-code/dist/cli.js
```

Ce dépôt suit **MiniMax Code 0.8.5** (`package.json` et `packages/tui/package.json`). Installer le paquet npm publié et builder depuis les sources sont deux chemins séparés ; des chaînes de version identiques ne prouvent pas une provenance de build identique. Voir [statut source et base de preuves](docs/open-source-status.md#version-and-evidence-baseline) et [frontières d'architecture](docs/architecture.md).

## Désinstaller

Fermez les sessions MCode en cours (y compris les intégrations ACP d'éditeur) avant de désinstaller. Localisez d'abord le binaire actif avec `command -v mcode` (macOS / Linux / WSL) ou `Get-Command mcode -All` (PowerShell), puis dépliez la méthode d'installation correspondante ci-dessous. Les scripts d'installation officiels actuels ne fournissent **pas** d'option de désinstallation.

<details>
<summary><strong>Retirer une installation par script officiel, un paquet npm global, ou des données utilisateur optionnelles</strong></summary>

#### Installé avec le script officiel

Les commandes ci-dessous retirent le répertoire d'installation par défaut, y compris les lanceurs, les releases téléchargées et tout runtime Node.js géré par l'installeur. Substituez `MCODE_INSTALL_DIR` si vous avez utilisé un chemin personnalisé. Inspectez d'abord le répertoire : les premiers builds source stockaient les données utilisateur sous `~/.minimax-code`, et un répertoire de données personnalisé peut chevaucher l'installation. Sauvegardez toute configuration ou session à conserver avant de le supprimer.

**macOS / Linux / WSL**

```bash
rm -rf -- "$HOME/.minimax-code"
```

Retirez le commentaire `# MiniMax Code CLI` et la ligne PATH suivante (`export PATH="/absolute/install/path/bin:$PATH"`, ou `fish_add_path -g "/absolute/install/path/bin"` pour fish) du profil shell que l'installeur a mis à jour (`~/.zshrc`, `~/.bashrc` / `~/.bash_profile` / `~/.profile`, ou `~/.config/fish/config.fish`). Préservez les entrées PATH sans rapport. L'installeur saute cette édition quand `MCODE_NO_MODIFY_PATH` était fixé ou que le chemin était déjà présent.

**Windows (PowerShell)**

```powershell
Remove-Item -LiteralPath "$env:USERPROFILE\.minimax-code" -Recurse -Force
```

Ouvrez **Modifier les variables d'environnement pour votre compte**, éditez le **Path** utilisateur, et ne retirez que l'entrée du répertoire d'installation (par défaut `%USERPROFILE%\.minimax-code`, qui peut apparaître développée). L'installeur Windows met à jour le Path utilisateur plutôt que votre profil PowerShell ; `MCODE_NO_MODIFY_PATH` saute cette mise à jour persistante.

#### Installé avec npm ou buildé depuis les sources

Utilisez la même installation/préfixe npm que celle employée pour installer MCode :

```bash
npm uninstall -g @minimax-ai/code
```

Pour un checkout source, sauvegardez votre travail et ne retirez que le répertoire que vous avez cloné ; voir [Mettre à jour ou retirer](docs/installation.md#update-or-remove). Rouvrez votre terminal (redémarrez complètement les éditeurs pour les terminaux intégrés) et relancez `command -v mcode` ou `Get-Command mcode -All` pour confirmer le retrait.

#### Optionnel : supprimer les données utilisateur locales

Désinstaller la CLI laisse en place les données utilisateur stockées séparément. Confirmez votre répertoire de données actif via [Comptes et données](docs/installation.md#accounts-and-data) et sauvegardez ce dont vous avez besoin — d'autres installations MCode peuvent le partager. Pour le répertoire par défaut `~/.minimax` uniquement :

```bash
# macOS / Linux / WSL — supprime définitivement les données utilisateur par défaut
rm -rf -- "$HOME/.minimax"
```

```powershell
# Windows — supprime définitivement les données utilisateur par défaut
Remove-Item -LiteralPath "$env:USERPROFILE\.minimax" -Recurse -Force
```

Les profils nommés utilisent `~/.minimax-<profile>`, et `MINIMAX_DATA_DIR` / `MAVIS_DATA_DIR` sélectionnent des chemins personnalisés. Ne supprimez que les répertoires spécifiques que vous entendez jeter (jamais de jokers), et retirez toute variable d'environnement MCode ajoutée à vos profils shell.

</details>

## Documentation et contribution

- **Guides** : [Installation et mises à jour](docs/installation.md) · [Exemples](docs/examples.md) · [Changelog TUI](packages/tui/CHANGELOG.md) · [Ligne de statut TUI](packages/tui/docs/status-line-config.md)
- **Extensibilité** : [Écrire un Plugin](docs/plugins/README.md) · [Format de paquet Plugin V1](docs/plugins/package-format-v1.md) · [Messages de Hook](docs/hooks.md)
- **SDK et ACP** : [SDK TypeScript](packages/code-sdk/README.md) · [SDK Python](packages/code-sdk-python/README.md) · [Lanceur ACP](packages/code-acp/README.md)
- **Projet et gouvernance** : [Rapport technique (arXiv)](https://arxiv.org/abs/2612.13801) ([PDF](docs/MiniMax_Code_Technical_Report.pdf)) · [Toute la documentation](docs/README.md) · [Architecture](docs/architecture.md) · [Capacités et frontières de confidentialité](docs/tui-capabilities.md) · [Guide du contributeur](CONTRIBUTING.md) · [Politique de sécurité](SECURITY.md)

L'anglais est la langue principale de la documentation. Le [README en chinois simplifié](README_ZH.md) reflète cette page.

Pour l'instant, les pull requests de code et de documentation ne sont acceptées que depuis des collaborateurs du dépôt. Si vous n'êtes pas collaborateur mais avez une idée ou une proposition, merci d'[ouvrir un issue](https://github.com/MiniMax-AI/minimax-code/issues/new/choose) pour en discuter. Retirez les secrets, détails de compte et contenu de projet privé des rapports.

## Application bureau et support

<a href="https://code.minimax.io/about" title="Télécharger MiniMax Code">
  <img src="docs/assets/desktop-download-en.png" alt="Application bureau MiniMax Code — cliquez pour télécharger" width="100%" />
</a>

[Télécharger pour macOS ou Windows](https://code.minimax.io/about) · [Signaler un problème ou poser une question](https://github.com/MiniMax-AI/minimax-code/issues/new/choose)

Ce dépôt héberge aussi le signalement d'issues pour l'application bureau MiniMax Code. Le source publié couvre le TUI terminal, la CLI headless, les SDK, ACP et le runtime local embarqué ; il n'inclut pas le source de l'UI de l'application bureau. Sélectionnez le produit affecté en créant un issue. Pour un bug bureau, incluez la version de l'app, le système d'exploitation, et un ID d'upload de log si disponible depuis **Paramètres → Général → Upload logs**. Pour un bug CLI, incluez `mcode --version`, votre surface d'entrée, et une reproduction minimale. Retirez les identifiants et le contenu de projet privé des rapports.

## Retours et contact

| Canal | Pour |
| --- | --- |
| [GitHub Issues](https://github.com/MiniMax-AI/minimax-code/issues/new/choose) | Rapports de bugs publics, demandes de fonctionnalités, et questions sur la CLI, les SDK, ACP ou l'app bureau. |
| [MiniMaxCode@minimax.io](mailto:MiniMaxCode@minimax.io) | Retours généraux et demandes de support. |
| [security.mcode@minimax.io](mailto:security.mcode@minimax.io) | Rapports de vulnérabilités privés. Envoyez ici les détails de reproduction et preuves masquées ; voir [Sécurité](SECURITY.md). |
| [Discord](https://minimax.io/discord) | Discussion et retours de la communauté. |
| [QR du groupe de retours Feishu](https://cdn.hailuoai.com/hailuo-video-web/public_assets/minimax_code_feishu_group_url.png) | Retours de la communauté en chinois. Scannez avec Feishu, ou trouvez le QR dans l'app bureau chinoise sous le menu utilisateur → **Contact us → Feishu**. |

Suivez [@MiniMax_Code sur X](https://x.com/MiniMax_Code) pour les mises à jour. Gardez les détails de vulnérabilités, identifiants et contenu de projet privé hors des issues publics et des chats communautaires.

## Citation

Si MiniMax Code ou notre cadre d'efficacité de harnais vous est utile dans votre travail de recherche ou d'ingénierie, citez notre rapport technique :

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

## Licence

Le code first-party est par défaut sous [MIT](LICENSE). Les licences existantes au niveau fichier et paquet restent en place. Voir les [avis tiers](THIRD_PARTY_NOTICES.md) et le [statut des licences](LICENSE-STATUS.md) pour les dépendances, ressources et `mcode-tools`.