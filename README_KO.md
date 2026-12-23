<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/wordmark-light.svg">
    <img src="docs/assets/wordmark-light.svg" alt="MiniMax Code" width="760">
  </picture>
</p>

<h1 align="center">MiniMax Code</h1>
<p align="center">오픈소스 에이전틱 코딩 하네스와 로컬 런타임 — 터미널 TUI, 헤드리스 CLI, TypeScript & Python SDK, ACP 서버, 그리고 Bunny 멀티 워크라인 코디네이터.</p>
<p align="center">
  <a href="https://code.minimax.io/about"><strong>MCode 다운로드</strong></a> ·
  <a href="#quick-start"><strong>CLI 설치</strong></a> ·
  <a href="#technical-report">기술 보고서</a> ·
  <a href="#core-capabilities">기능</a> ·
  <a href="#programmatic-surfaces-cli-sdks-and-acp">SDK & ACP</a> ·
  <a href="#bunny-coordinator-preview">Bunny (Preview)</a> ·
  <a href="docs/README.md">문서</a> ·
  <a href="CONTRIBUTING.md">기여</a>
</p>
<p align="center"><a href="README.md">English</a> · <a href="README_ZH.md">简体中文</a> · <strong>한국어</strong></p>
<p align="center">
  <a href="https://code.minimax.io/about"><img src="docs/assets/download.svg" alt="MiniMax Code 다운로드: macOS, Windows, CLI"></a>
  <a href="https://arxiv.org/abs/2612.13801"><img src="docs/assets/arxiv.svg" alt="arXiv: 2612.13801"></a>
  <img src="docs/assets/source-preview.svg" alt="소스 미리보기">
  <img src="docs/assets/node.svg" alt="호환성: Node.js 22.19+, 24.2+, 25, 26">
  <a href="LICENSE-STATUS.md"><img src="docs/assets/license.svg" alt="퍼스트파티 기본 라이선스: MIT"></a>
</p>

**MiniMax Code(`mcode`, v0.8.5)**는 대화형 터미널 코딩 에이전트와 프로세스 내 에이전틱 런타임으로 구성된다. MiniMax 계정 / Token Plan과 쓰거나, OpenAI·Anthropic·Google Gemini 프로토콜로 자체 API 키를 가져와라 — 대화형 터미널, CI 파이프라인, Node.js·Python 애플리케이션, 또는 Agent Client Protocol(ACP) 에디터에서.

| 기둥 | 이 저장소에 포함되는 것 |
| --- | --- |
| **Bunny 코디네이터 (Preview)** | SQLite 작업 상태 장부, 세그먼트 컴팩션, 병렬 **Spaces**(`/space`), 위임 **Assignments**, 산출물 브라우저(`/library`)로 뒷받침되는 장수명 „AI Chief“ 메인 대화. |
| **PTC & Context Engineering** | 기본 켜짐 QuickJS WebAssembly 툴 오케스트레이션(`run_code`), 세션 `store` / `load`, 재사용 스크립트, 작업 명령과 막다른 길을 보존하는 캐시 친화 자동 컴팩션. |
| **멀티 서피스 런타임** | 대화형 터미널 TUI(`mcode`), 헤드리스 CI 러너(`mcode exec` & `exec review`), 공식 [TypeScript](packages/code-sdk/README.md) & [Python](packages/code-sdk-python/README.md) SDK, [ACP](packages/code-acp/README.md) 에디터 서버. |
| **오픈 모델, MCP & 샌드박스** | MiniMax Token Plan 또는 4-프로토콜 BYOK(OpenAI, Anthropic, Gemini), 멀티모달 미디어 버저닝, 원격 MCP OAuth + `tool_search`, Plugin V1 + Hooks, 헤드리스 Chrome `run_script`, OS 샌드박스. |

<p align="center"><a href="https://arxiv.org/abs/2612.13801">arXiv에서 기술 보고서 읽기 →</a> · <a href="docs/architecture.md">런타임 아키텍처 탐구 →</a> · <a href="packages/tui/CHANGELOG.md">0.8.5의 신규 사항 →</a> · <a href="docs/demo.md">녹화 데모 보기 →</a></p>

## 기술 보고서

**MiniMax Code: Harness Engineering for Agent Efficiency** — [arXiv:2612.13801](https://arxiv.org/abs/2612.13801) · [arXiv PDF](https://arxiv.org/pdf/2612.13801) · [GitHub PDF](docs/MiniMax_Code_Technical_Report.pdf) · [简体中文 PDF](docs/MiniMax_Code_Technical_Report_ZH.pdf)

에이전트 하네스는 흔히 모델 주위의 얇은 래퍼로 무시되지만, 같은 M4 체크포인트를 230개 작업에서 여덟 주류 코딩 하네스로 돌리면 상위 점수는 수렴while 작업당 토큰 비용은 거의 세 배로 갈린다는 것이 드러난다. 에이전트가 사용자를 소진해 컴퓨트를 아끼면 청구서가 인간 주의세로 옮겨갈 뿐이므로, 우리는 비열등성 품질 게이트 아래 희소 자원 단위당 승인된 작업 — 전 시스템 효율 — 을 세 인간 중심 계층으로 정식화한다: *토큰 효율*(제곱"context 재읽기 제거), *주의 효율*(비대칭 모델 조율로 다중 창 감독에서 개발자 해방), *레버리지 효율*(검증된 워크플로를 재사용 스킬, 플러그인, Mini App으로 묶어 작업에 걸쳐 복리). 세 계층 모두에서 엔지니어링된 MiniMax Code는 파레토 프론티어 위에 선다 — Claude Code의 프론티어 품질을 **57% 적은 토큰**(작업당 토큰 비용의 절반 미만)으로 맞대고, 더 적은 토큰으로 더 높은 점수를 준 하네스는 없으며 — MIT 라이선스로 오픈소스다.

![MiniMax Code의 전 시스템 효율: 3계층 에이전트 효율과 230개 작업에서의 8-하네스 파레토 프론티어](docs/assets/technical-report-overview.png)

## 핵심 기능

### 에이전틱 하네스 & Programmatic Tool Calling (PTC)

- **기본 켜짐 QuickJS 툴 오케스트레이션(`run_code`)**: 턴마다 툴 호출 왕복 대신, 에이전트는 임베디드 QuickJS WebAssembly 워커에 샌드박스 JavaScript 프로그램을 써서 병렬 `read`, `grep`, `glob`, `web_fetch` 호출을 묶고, 큰 출력을 로컬에서 필터링하고, 컴팩트한 구조화 결과를 모델 컨텍스트로 돌려준다. 선택 세션 로컬 `store` / `load`(`beta.ptcStore`)와 재사용 스크립트(`beta.ptcScripts`)로 다단계 상태를 프롬프트 히스토리 밖으로; 직접 툴 호출은 `--no-ptc`.
- **캐시 친화 컨텍스트 엔지니어링**: 토큰 예산 자동 컴팩션(`compactionTriggerAt`, 전용 `compaction.model`, BYOK 프롬프트 캐시 프리픽스 재사용)이 긴 궤적을 요약하면서 복사 가능한 명령과 배제된 막다른 길을 보존. `/context`, `/compact`, `/fork`, `/rewind`로 히스토리를 언제든 점검·재구성.
- **내성 있는 장수명 턴**: 통일된 재시도 예산이 `Retry-After`와 레이트 리밋 리셋 헤더를 존중, 끊긴 스트림 복구, 반복 루프 감지, 추론 중 출력 예산을 소진한 턴 자동 재시도.

### 멀티 에이전트 실행, 사이 질문 & Bunny 코디네이터

- **서브에이전트 & 24시간 백그라운드 작업**: 한정된 탐색, 구현, 검증을 내장(`explore`, `worker`, `verifier`), 커스텀 또는 Plugin 정의 서브에이전트에 위임. `timeout_ms` 최대 24시간(`86400000` ms) 백그라운드 셸 명령 실행, `/tasks`로 라이브 진행 점검.
- **동시 사이 질문(`/btw`)**: 긴 턴이 아직 도는 동안 최신 커밋된 세션 경계에서 사이 질문 — 대화형 TUI(`/btw`)와 ACP 에디터(`mcode/session/btw`) 모두에서 메인 대화를 끊거나 오염시키지 않고.
- **Plan, Review & 자율 목표 모드**: Plan Mode 토글(`Shift+Tab` / `/plan`, 전체 보기 `Ctrl+O`), `/review`나 `mcode exec review`로 로컬 diff 감사, `/goal` 토큰 예산으로 한정 다턴 목표 실행, 소스/테스트 빌드에서 아키텍처 체크용 선택 제2 모델 커플(`/advisor` / `--advisor`).
- **Bunny 코디네이터 (Preview)**: 오픈소스 멀티 워크라인 AI Chief 런타임(`packages/local-runtime-v2/src/service/bunny`) — 영속 SQLite 작업 상태 장부, 세그먼트 컴팩션, **Spaces** 워크라인(`/space`), 위임 **Assignments**, 전달 산출물 브라우저(`/library`).

### 오픈 모델 생태계, 멀티모달 입력 & 확장성

- **MiniMax 계정 또는 4-프로토콜 BYOK**: MiniMax 계정(`cn` 또는 `global`)으로 로그인, 또는 `anthropic-messages`, `openai-completions`, `openai-responses`, 네이티브 `google-generative-ai`(Gemini)를 말하는 서드파티·셀프호스트드 엔드포인트 연결, 멀티 키 로테이션(`options.apiKeys`)과 커스텀 릴레이 헤더.
- **멀티모달 & 미디어 버저닝**: 지원 선언 모델에서 이미지, PDF, 오디오, 비디오 처리 — 통일된 `requestMedia` 인코딩 한계와 과대 요청(HTTP 413) 자동 복구, плюс `mcode-tools` 미디어와 관리형 커넥터.
- **원격 MCP OAuth & 점진적 툴 공개**: `/mcp`나 `mcode mcp login <name>`로 OAuth 보호 MCP 서버 승인(`--project` `.mcp.json` 서버, 로컬 `--plugin` 서버, `--no-browser` URL 붙여넣기 포함). 64개 초과 MCP 카탈로그는 `tool_search`로 온디맨드 스키마 로드.
- **Plugin V1, Hooks & OS 샌드박스**: 공식 Marketplace 또는 로컬 Plugin으로 MCode 확장([Plugin V1 명세](docs/plugins/package-format-v1.md), 공개 JSON Schema, `pnpm check:plugin`), 동기 라이프사이클 [Hooks](docs/hooks.md), controlled-tab 헤드리스 Chrome 자동화(`run_script`), 복구 가능한 휴지통 삭제 가드레일, 네이티브 OS 샌드박스(`third_party/sandbox-runtime`).

계정 기능, 업데이트, 피드백, 한정 진단도 포함. 관리형 서비스는 네트워크 접근과 계정 승인 필요; [기능과 서비스 경계](docs/tui-capabilities.md) 참조.

## 프로그래매틱 서피스: CLI, SDK, ACP

모든 서피스는 같은 로컬 런타임과 영속 세션 스토어(`~/.minimax` 기본, 또는 `--profile <name>` / `MINIMAX_PROFILE`로 `~/.minimax-<name>`)를 구동한다.

| 서피스 | 진입점 | 최적 |
| --- | --- | --- |
| **대화형 TUI** | `mcode [prompt]` | 일상 터미널 코딩, plan/diff 리뷰, 대화형 권한, `/btw`, 세션 관리. |
| **헤드리스 CLI** | `mcode exec [prompt]` | CI 파이프라인, 셸 자동화, 구조화 `--output-schema` 실행, 배치 평가. |
| **헤드리스 diff 리뷰** | `mcode exec review` | 스테이징·언스테이징·언트랙킹 로컬 변경의 자동 코드 리뷰. |
| **TypeScript SDK** | [@minimax-ai/code-sdk](packages/code-sdk/README.md) | 런타임 의존성 없이 Node.js 서비스, CI 봇, 오케스트레이터에 `mcode` 임베드. |
| **Python SDK** | [minimax-code-sdk](packages/code-sdk-python/README.md) | Python 3.10+ 워크플로에서 멀티턴 async(`MCode`) 또는 블로킹(`SyncMCode`) 스레드 구동. |
| **ACP 서버** | `mcode acp` / [@minimax-ai/code-acp](packages/code-acp/README.md) | Agent Client Protocol 지원 에디터·클라이언트 연결(Zed, JetBrains, Neovim 등). |

<details>
<summary><strong>TypeScript SDK 예시</strong> (<code>npm install @minimax-ai/code-sdk</code>)</summary>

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

스트리밍(`runStreamed`), 스레드 재개(`resumeThread`), CLI 바이너리 해석은 [packages/code-sdk/README.md](packages/code-sdk/README.md) 참조.

</details>

<details>
<summary><strong>Python SDK 예시</strong> (<code>pip install minimax-code-sdk</code> 또는 <code>uv add minimax-code-sdk</code>)</summary>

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

동기 `SyncMCode` 클라이언트와 `run_streamed()` async 제너레이터도 포함; [packages/code-sdk-python/README.md](packages/code-sdk-python/README.md) 참조.

</details>

<details>
<summary><strong>헤드리스 CLI & ACP 러너 예시</strong></summary>

```bash
# CI에서 헤드리스 JSON 스트리밍 또는 스키마 제약 출력
mcode exec --cwd /path/to/repo --permission smart --output-format stream-json "Fix lint errors"

# 미커밋 워크스페이스 변경의 자동 리뷰
mcode exec review --cwd /path/to/repo -o review-report.md

# 의존성 없는 ACP 러너(재사용 또는 부트스트랩하는 동안 ACP initialize에 즉시 응답)
npx -y @minimax-ai/code-acp@latest acp
```

`mcode acp`는 `--profile <name>`, `contextWindow` 설정과 사용 보고, `session/set_model`이 붙은 구조화 `models` 카탈로그, 동시 `mcode/session/btw` 사이 질문을 지원.

</details>

## 빠른 시작

### 1. MCode 설치

> 데스크톱 앱을 찾나? **[macOS 또는 Windows용 MiniMax Code 다운로드 →](https://code.minimax.io/about)** ([데스크톱 앱과 지원](#desktop-app-and-support) 참조).

플랫폼별 공식 인스톨러를 써라. 최신 CLI를 설치하고 필요 시 호환 Node.js 런타임을 준비하며, `sudo`나 관리자 권한을 요구하지 않는다. Alpine / musl Linux는 원커맨드 인스톨러가 지원 안 함.

**macOS / Linux / WSL**

```bash
curl -fsSL https://filecdn.minimax.chat/public/install.sh | bash
```

**Windows (PowerShell)**

```powershell
irm https://filecdn.minimax.chat/public/install.ps1 | iex
```

스크립트는 macOS / Linux / WSL에 `~/.minimax-code`, Windows에 `%USERPROFILE%\.minimax-code`로 설치. 러너는 POSIX에서 `bin/mcode`, `bin/mcode-tools`, Windows에서 `mcode.cmd` / `mcode.ps1`과 `mcode-tools.cmd` / `mcode-tools.ps1`. 설치 전 `MCODE_INSTALL_DIR`로 다른 위치 선택. CLI 제거는 [제거](#uninstall) 참조.

**npm** — 이미 **Node.js 22.19+ (22.x), 24.2+ (24.x), 25 또는 26**이 있다면:

```bash
npm install -g @minimax-ai/code@latest --registry=https://registry.npmjs.org/ --ignore-scripts=false --include=optional --allow-scripts=@minimax-ai/code,better-sqlite3
```

npm 명령은 공개 레지스트리를 쓰고, 선택 SQLite 의존성을 포함하고, 패키지와 SQLite 설치 스크립트를 허용. 버전 핀과 Node.js 호환은 [설치 가이드](docs/installation.md) 참조.

터미널을 다시 열고 설치 확인:

```bash
mcode --version
mcode --help
```

공식 [빠른 시작](https://agent.minimax.io/docs/cli/quick-start), [기능](https://agent.minimax.io/docs/cli/features), [트러블슈팅](https://agent.minimax.io/docs/cli/faq) 참조.

### 2. 로그인 또는 자체 API 키

중국 본토 계정:

```bash
mcode login
```

Global 계정:

```bash
mcode login --region global
```

브라우저에서 로그인 완료 후 `mcode`를 열고 `/status`로 계정, `/provider`로 크리덴셜, `/model`로 모델·생각 강도 전환. 로그아웃은 `mcode logout`.

Token Plan은 크레딧이 있는 계정 필요. 이 저장소 빌드와 공개 npm CLI `@minimax-ai/code@0.8.5`는 기본 `~/.minimax`를 사용자 데이터로(`--profile <profile>`나 `MINIMAX_PROFILE` 선택 시 `~/.minimax-<profile>`). `MINIMAX_DATA_DIR`나 `MAVIS_DATA_DIR`로 데이터 디렉토리 오버라이드 가능. 인스톨러의 `~/.minimax-code` 설치 디렉토리는 사용자 데이터와 별도. 설정·세션 위치나 제거 전 [계정과 데이터](docs/installation.md#accounts-and-data) 참조.

<details>
<summary><strong>자체 API 키 사용 (BYOK: OpenAI, Anthropic, Google Gemini)</strong></summary>

BYOK는 MiniMax 로그인을 요구하지 않음. 현재 셸에 `MCODE_PROVIDER_API_KEY`를 설정한 뒤 프로바이더 추가. 예시 URL, API 포맷, 모델명을 프로바이더 값으로 대체:

```bash
mcode provider add --name my-provider --base-url https://example.com/v1 \
  --api-format openai-completions --model my-model \
  --api-key-env MCODE_PROVIDER_API_KEY --use
mcode
```

지원 `--api-format` 프로토콜: `openai-completions`, `openai-responses`, `anthropic-messages`, `google-generative-ai`.

`--use`는 저장·선택 전 첫 모델 테스트; 연결 테스트 실패 시 아무것도 저장 안 함. 테스트 없이 저장하려면 `--use` 생략. 커스텀·로컬 모델은 `--context-limit 32768 --output-limit 4096`(반복 `--model`에 적용되는 양의 안전 정수)와 필요 시 `--support-image` 추가. 설정 한계는 `mcode provider list --json`으로 점검. 환경 설정, 연결 체크, 싱글런 `--model` 오버라이드는 [모델 예시](docs/examples.md#2-choose-your-own-model) 참조.

이 방식으로 추가된 프로바이더는 활성 프로파일 `config.yaml`의 `custom_provider` 아래 저장(`options.apiKeys` 멀티 키 로테이션 포함), `minimax_api`는 공식 MiniMax API 전용. Anthropic 호환 엔드포인트에서 `Authorization: Bearer`를 요구하는 릴레이는 `config.yaml`에 커스텀 헤더 설정 가능; [서드파티 릴레이와 커스텀 인증 헤더](docs/examples.md#third-party-relays-and-custom-auth-headers) 참조.

</details>

### 3. 프로젝트에서 작업

임의 저장소를 열고 대화형 TUI를 실행하거나 초깃asks를 직접 전달:

```bash
cd /path/to/your/project
mcode "Find a failing test, fix the implementation, and run the relevant tests."
```

`mcode init .`로 코드베이스 분석과 `AGENTS.md` 프로젝트 가이드 생성. 이후 `mcode --continue`(최신 워크스페이스 세션)나 `mcode --session`(대화형 피커)로 재개.

| 동작 | 단축키 / 명령 |
| --- | --- |
| 메시지 전송 또는 돌는 턴 조종 | `Enter`(또는 `/steer <message>`) |
| 턴 도중 팔로업 큐 | `Alt+Enter` |
| 끊기지 않는 동시 사이 질문 | `/btw <question>` |
| 워크스페이스 파일·디렉토리 참조 | `@` |
| Plan Mode 토글 / 전체 플랜 보기 | `Shift+Tab`(Plan Review에서 `Ctrl+O`) |
| 권한 모드 전환(`ask`, `auto`, `full`) | `Alt+M`(또는 `/permission`) |
| 로컬 git 변경 리뷰 / Goal·Tasks 관리 | `/review` · `/goal` · `/tasks` |
| 컨텍스트 점검, 컴팩트, 포크, 리와인드 | `/context` · `/compact` · `/fork` · `/rewind` |
| 모델, MCP 서버, 플러그인, 환경설정 관리 | `/model` · `/mcp` · `/plugins` · `/settings` |
| 돌는 작업 중단 또는 패널 닫기 | `Esc` |

<details>
<summary><strong>경량 대화 모드 & 대화형 스타터 예시</strong></summary>

**경량 대화(`--mode lightweight`)**: 워크스페이스 컨텍스트나 툴 스키마 없는 빠른 Q&A için `mcode --mode lightweight "Explain how DNS caching works."`나 `mcode exec --mode lightweight "Summarize the CAP theorem."`로 새 루트 세션 시작. 경량 모드는 워크스페이스 지침, Skills, 메모리 블록, MCP 스키마, 로컬 파일 툴을 생략. 세션 모드는 생성 시 고정(`--session`·`--continue`와 조합 불가; 서브에이전트, `/compact`, ACP는 표준 유지).

**실습 Pocket Pet 예시**: 두 프롬프트로 의존성 없는 브라우저 포커스 컴패니언 빌드:

[![Pocket Pet: from a blinking face to a working focus companion](docs/assets/pocket-pet-demo.png)](docs/demo.md)

```bash
git clone https://github.com/MiniMax-AI/minimax-code.git
cd minimax-code
node examples/pocket-pet/setup.mjs ../my-pocket-pet
cd ../my-pocket-pet && node serve.mjs
```

`http://127.0.0.1:4173` 열기(이 체크아웃에서 완성 앱 미리보기는 `node examples/pocket-pet/serve.mjs finished`와 `?demo=1`). CLI에 코드 편집을 시키려면 크레딧 있는 MiniMax 계정이나 호환 BYOK API 필요; 모델 호출은 비용 발생 가능.

[Pocket Pet 워크스루](examples/pocket-pet) · [녹화 데모](docs/demo.md) · [작은 코드 리페어 예시](examples/clamp) · [모델·검색·MCP 예시](docs/examples.md)

</details>

## Bunny 코디네이터 (Preview)

버전 `0.8.5`가 **Bunny**, MiniMax Code의 장수명 코디네이션 에이전트(„AI Chief“)를 `packages/local-runtime-v2/src/service/bunny`와 `packages/tui/src/tui/features/bunny`에서 오픈소스화. 격리된 채트 스레드에 컨텍스트를 흩뜨리는 대신 Bunny는 다음으로 뒷받침되는 하나의 연속 메인 대화를 유지:

- **작업 상태 장부 & 세그먼트 컴팩션**: 전용 SQLite 스토어(`bunny-store`)에 Spaces, 활성 목표, 태스크 상태 보존, 구형 대화 세그먼트는 제자리 컴팩션.
- **Spaces & 위임 Assignments**: 병렬 워크스트림을 Spaces로 조직, 장시간 구현 태스크를 백그라운드 디스패치, 읽기 전용 헬퍼 서브에이전트(`explore`, `verifier`)로 산출물 검증.
- **전용 TUI 워크플로**: `/space [query | clear]`로 활성 워크라인 전환·초기화, `/library`로 전달 파일/browse와 생성 태스크 세션 점프, `/tasks`로 돌는 태스크 점검, `/new-bunny [message]`로 제자리 새 대화 세그먼트 시작.

**Bunny 써보기**: 공개 프로덕션 릴리스에서 Bunny는 현재 계정 롤아웃 정책 뒤게이트(`prod` 빌드는 정책으로 켜질 때까지 기본 off, `--bunny` CLI 플래그는 내부 배포 빌드 전용). 이 저장소의 소스 빌드 — 또는 `config.yaml`에 `bunny.enabled: true`가 활성인 환경 — 를 돌 때 대화형 TUI에서 `MCODE_TUI_DEFAULT_AGENT=bunny pnpm mcode`로 Bunny 메인 대화에 옵트인.

## 아키텍처와 소스 빌드

`TUI / exec / ACP → CliService → Local Applications → Session / Turn / Bunny / Agent Services → Pi / Model Providers / Sandboxed Tools`

| 경로 | 이 배포에서의 역할 |
| --- | --- |
| `packages/tui` | 대화형 터미널 UI, 헤드리스 `mcode exec` / `exec review`, `mcode acp` 서버. |
| `packages/local-runtime-v2` | 프로세스 내 세션, 큐, 턴, 컴팩션, 메모리, Bunny 코디네이터 서비스. |
| `packages/harness` & `packages/agent-core` | 에이전트 실행 루프, 프롬프트 조립, 토큰 계정, 캐시 브레이크포인트, 스트림 복구. |
| `packages/agent-modules/*` | 모듈식 런타임 능력: `context-manager`, `mcp`, `permission`, `plugin-hooks`, `skills`, `goal`, `cron`, `background-task`, `runaway-guard`, `system-reminder`, `session-report`, `conversation-contract`. |
| `packages/agent-tools` & `packages/browser-core` | 파일/검색/bash 툴, QuickJS PTC `run_code` 샌드박스 호스트, controlled-tab 헤드리스 Chrome 자동화. |
| `packages/local-runtime`, `packages/oauth-core`, `packages/mcode-tools-host` | SQLite 스토리지, 권한, 채널 브리지, MiniMax OAuth 프로파일, 단기 툴 토큰 리스. |
| `packages/code-sdk`, `packages/code-sdk-python`, `packages/code-acp` | 공식 TypeScript SDK, Python SDK, 의존성 없는 ACP `npx` 부트스트래퍼. |
| `third_party/pi-mono` & `third_party/sandbox-runtime` | 벤더링된 모델/TUI 기반과 네이티브 무결성 체크 크로스 플랫폼 OS 샌드박스 런타임. |

### 소스에서 빌드

MCode를 개발하거나 이 체크아웃을 직접 돌려면 Git, **Node.js 22.19+ (22.x), 24.2+ (24.x), 25 또는 26**, **pnpm 9.12.0** 설치. Windows에서는 체크아웃을 클라우드 동기 폴더 밖 로컬 NTFS 볼륨에 유지; 아래 프리플라이트 스크립트가 pnpm이 워크스페이스 링크 만들기 전 볼륨을 점검.

```bash
git clone https://github.com/MiniMax-AI/minimax-code.git
cd minimax-code
node scripts/check-windows-source-location.mjs
pnpm install --frozen-lockfile
pnpm build
pnpm mcode
```

첫 빌드는 공개 npm 의존성과 무결성 체크된 `mcode-tools` 번들을 가져오기 위해 인터넷 접근 필요. pnpm 설정, 시스템 의존성, 업데이트는 [소스 설치 가이드](docs/installation.md) 참조. 빌드한 CLI를 다른 프로젝트에서 돌려면:

```bash
node /absolute/path/to/minimax-code/dist/cli.js
```

이 저장소는 **MiniMax Code 0.8.5**를 추적(`package.json`과 `packages/tui/package.json`). 공개 npm 패키지 설치와 소스 빌드는 별도 경로; 같은 버전 문자열이 동일한 빌드 기원을 증명하지 않음. [소스 상태와 증거 베이스라인](docs/open-source-status.md#version-and-evidence-baseline)과 [아키텍처 경계](docs/architecture.md) 참조.

## 제거

제거 전 돌는 MCode 세션(에디터 ACP 통합 포함) 닫기. `command -v mcode`(macOS / Linux / WSL)나 `Get-Command mcode -All`(PowerShell)로 활성 바이너리 먼저 찾고, 아래 맞는 설치 방법 확장. 현재 공식 설치 스크립트는 제거 플래그를 제공하지 **않음**.

<details>
<summary><strong>공식 스크립트 설치, npm 글로벌 패키지, 선택 사용자 데이터 제거</strong></summary>

#### 공식 스크립트로 설치한 경우

아래 명령은 런처, 다운로드 릴리스, 인스톨러 관리 Node.js 런타임 포함 기본 설치 디렉토리를 제거. 커스텀 경로 썼다면 `MCODE_INSTALL_DIR` 대체. 디렉토리 먼저 점검: 초깃 소스 빌드는 사용자 데이터를 `~/.minimax-code`에 두었고, 커스텀 데이터 디렉토리가 설치와 겹칠 수 있음. 보존할 설정·세션은 삭제 전 백업.

**macOS / Linux / WSL**

```bash
rm -rf -- "$HOME/.minimax-code"
```

인스톨러가 갱신한 셸 프로필(`~/.zshrc`, `~/.bashrc` / `~/.bash_profile` / `~/.profile`, `~/.config/fish/config.fish`)에서 `# MiniMax Code CLI` 주석과 다음 PATH 줄(`export PATH="/absolute/install/path/bin:$PATH"`, fish는 `fish_add_path -g "/absolute/install/path/bin"`) 제거. 무관한 PATH 항목 보존. `MCODE_NO_MODIFY_PATH`가:set됐거나 경로가 이미 있으면 인스톨러는 이 편집 건너뜀.

**Windows (PowerShell)**

```powershell
Remove-Item -LiteralPath "$env:USERPROFILE\.minimax-code" -Recurse -Force
```

**계정 환경 변수 편집** 열고 사용자 **Path**를 편집, 설치 디렉토리 항목만 제거(default `%USERPROFILE%\.minimax-code`, 확장되어 보일 수 있음). Windows 인스톨러는 PowerShell 프로필이 아닌 사용자 Path를 갱신; `MCODE_NO_MODIFY_PATH`가 이 영구 갱신을 건너뜀.

#### npm으로 설치하거나 소스에서 빌드한 경우

MCode 설치에 쓴 것과 같은 npm 설치/프리픽스 사용:

```bash
npm uninstall -g @minimax-ai/code
```

소스 체크아웃은 작업 저장하고 클론한 디렉토리만 제거; [업데이트 또는 제거](docs/installation.md#update-or-remove) 참조. 터미널 다시 열고(통합 터미널 에디터는 완전 재시작) `command -v mcode`나 `Get-Command mcode -All` 재실행으로 제거 확인.

#### 선택: 로컬 사용자 데이터 삭제

CLI 제거는 별도로 저장된 사용자 데이터를 남김. 활성 데이터 디렉토리는 [계정과 데이터](docs/installation.md#accounts-and-data)로 확인하고 필요한 것 백업 — 다른 MCode 설치가 공유할 수 있음. 기본 `~/.minimax` 디렉토리만:

```bash
# macOS / Linux / WSL — 기본 사용자 데이터 영구 삭제
rm -rf -- "$HOME/.minimax"
```

```powershell
# Windows — 기본 사용자 데이터 영구 삭제
Remove-Item -LiteralPath "$env:USERPROFILE\.minimax" -Recurse -Force
```

명명 프로파일은 `~/.minimax-<profile>` 사용, `MINIMAX_DATA_DIR` / `MAVIS_DATA_DIR`가 커스텀 경로 선택. 버릴 의도한 특정 디렉토리만 삭제(와일드카드 금지), 셸 프로필에 더한 MCode 환경변수 제거.

</details>

## 문서와 기여

- **가이드**: [설치와 업데이트](docs/installation.md) · [예시](docs/examples.md) · [TUI 체인지로그](packages/tui/CHANGELOG.md) · [TUI 상태 줄](packages/tui/docs/status-line-config.md)
- **확장성**: [Plugin 집필](docs/plugins/README.md) · [Plugin V1 패키지 포맷](docs/plugins/package-format-v1.md) · [Hook 메시지](docs/hooks.md)
- **SDK & ACP**: [TypeScript SDK](packages/code-sdk/README.md) · [Python SDK](packages/code-sdk-python/README.md) · [ACP 러너](packages/code-acp/README.md)
- **프로젝트 & 거버넌스**: [기술 보고서(arXiv)](https://arxiv.org/abs/2612.13801) ([PDF](docs/MiniMax_Code_Technical_Report.pdf)) · [전체 문서](docs/README.md) · [아키텍처](docs/architecture.md) · [기능과 프라이버시 경계](docs/tui-capabilities.md) · [기여자 가이드](CONTRIBUTING.md) · [보안 정책](SECURITY.md)

영어가 기본 문서 언어. [중국어 README](README_ZH.md)가 이 페이지를 미러링.

당분간 코드와 문서 풀 리퀘스트는 저장소 콜래보레이터에게만 허용. 콜래보레이터가 아니지만 아이디어나 제안이 있으면 [이슈를 열어](https://github.com/MiniMax-AI/minimax-code/issues/new/choose) 논의하자. 리포트에서 시크릿, 계정 세부, 프로젝트 비공개 내용 제거.

## 데스크톱 앱과 지원

<a href="https://code.minimax.io/about" title="MiniMax Code 다운로드">
  <img src="docs/assets/desktop-download-en.png" alt="MiniMax Code 데스크톱 앱 — 클릭해 다운로드" width="100%" />
</a>

[macOS 또는 Windows용 다운로드](https://code.minimax.io/about) · [문제 리포트나 질문](https://github.com/MiniMax-AI/minimax-code/issues/new/choose)

이 저장소는 MiniMax Code 데스크톱 앱 이슈 리포팅도 호스트. 공개 소스는 터미널 TUI, 헤드리스 CLI, SDK, ACP, 임베디드 로컬 런타임을 커버; 데스크톱 앱 UI 소스는 포함 안 함. 이슈 작성 시 영향 제품 선택. 데스크톱 버그는 앱 버전, OS, 가능하면 **Settings → General → Upload logs**의 로그 업로드 ID 포함. CLI 버그는 `mcode --version`, 진입 서피스, 최소 재현 포함. 크리덴셜과 비공개 프로젝트 내용은 리포트에서 제거.

## 피드백과 연락

| 채널 | 용도 |
| --- | --- |
| [GitHub Issues](https://github.com/MiniMax-AI/minimax-code/issues/new/choose) | 공개 버그 리포트, 기능 요청, CLI·SDK·ACP·데스크톱 앱 질문. |
| [MiniMaxCode@minimax.io](mailto:MiniMaxCode@minimax.io) | 일반 피드백과 지원 문의. |
| [security.mcode@minimax.io](mailto:security.mcode@minimax.io) | 비공개 취약점 리포트. 재현 세부와 마스킹 증거를 여기로; [Security](SECURITY.md) 참조. |
| [Discord](https://minimax.io/discord) | 커뮤니티 논의와 피드백. |
| [Feishu 피드백 그룹 QR](https://cdn.hailuoai.com/hailuo-video-web/public_assets/minimax_code_feishu_group_url.png) | 중국어 커뮤니티 피드백. Feishu로 스캔, 또는 중국어 데스크톱 앱 사용자 메뉴 → **Contact us → Feishu**에서 QR 찾기. |

[X에서 @MiniMax_Code 팔로우](https://x.com/MiniMax_Code)로 업데이트. 취약점 세부, 크리덴셜, 비공개 프로젝트 내용은 공개 이슈와 커뮤니티 채팅 밖으로.

## 인용

MiniMax Code나 하네스 효율 프레임워크가 연구·엔지니어링에 유용하면 기술 보고서를 인용:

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

## 라이선스

퍼스트파티 코드는 기본 [MIT](LICENSE). 기존 파일·패키지 수준 라이선스 유지. 의존성, 에셋, `mcode-tools`는 [서드파티 고지](THIRD_PARTY_NOTICES.md)와 [라이선스 상태](LICENSE-STATUS.md) 참조.