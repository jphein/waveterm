# Upstream sync triage, 2026-12-14

Fork jphein/waveterm against wavetermdev/waveterm `upstream/main` (2c128dd, committed 2026-12-10).
Merge base 021db67 (the git merge base; the fork's own last sync, 2026-10-21, was a squash commit d2ee9484, so
git still lists those upstream commits as missing). At triage: **101 behind, 3 ahead** (`git rev-list --count`).
This document changes no code; the sync itself is a later wave.

**Method: cherry-pick split, never a whole merge.** Every one of the 101 non-merge upstream commits in
`origin/main..upstream/main` was trial-picked ALONE and IN ORDER onto a scratch branch of `origin/main` in an unsynced clone
(abort and hard reset after each). A pick is CLEAN (applies, changes something), EMPTY (applies and changes nothing: the
fork already has it) or CONFLICT (many only because an earlier commit was not taken). No merge commits are in the range.

**Key finding:** 37 of the 101 are already in the fork, through the 2026-10-21 squash sync. Only 64 are really new.

| Verdict | Count | Meaning |
|---|---|---|
| PICK-NOW | 26 | clean and small: security/dep bumps and one bug fix; wave 1 |
| LATER | 29 | conflicts or features; Why says what each needs (waves 2 and 3) |
| SKIP | 9 | release version bumps and release-pipeline chores |
| HAVE | 37 | already in the fork (empty pick) |

## Fork changes that any sync must keep

The fork's three commits: 9b38ac80 (GPU monitor block and WAN bandwidth TUI widget), 7dda6086 (do not write empty XDG_*_HOME
into spawned shells) and d2ee9484 (the 2026-10-21 upstream sync squash, not a feature). Files touched by the two feature commits:

- `frontend/app/block/blockregistry.ts`
- `frontend/app/block/blockutil.tsx`
- `frontend/app/view/gpu/gpu.tsx`
- `pkg/wconfig/defaultconfig/widgets.json`
- `pkg/wshrpc/wshremote/sysinfo.go`
- `pkg/wshrpc/wshrpctypes.go`
- `pkg/shellexec/shellexec.go`

Only two upstream commits in the range touch any of them, both on `pkg/wshrpc/wshrpctypes.go`: bf4beb83 (already in the
fork, empty) and e78b228e (Wave cloud AI removal, LATER). The Overlap column below says YES for exactly those.
No other upstream commit touches a fork-feature file.

## Recommended wave order

- **W1, small clean fixes and bumps (26 commits):** 512bf732 (web handler fix) first, then the clean dependency bumps in upstream order.
  Do the npm ones as a batch and finish with `npm ci`; do the Go ones with `go mod tidy`. Pick-alone cleanliness is not
  batch cleanliness: package-lock.json is touched by most of them.
- **W2, adapt (security-relevant conflicts):** regenerate package-lock.json for the conflicting npm bumps and b9809eb0 (transitive
  security update), take the Go module bumps in order (x/crypto, x/net, grpc, x/term, api, jsonschema), and align Go 1.26.8 (9610c657).
- **W3, features:** GPT-6 BYOK (1c01a4a9), then the Wave cloud AI removal set in order: e78b228e, then 17a64d30, 073c147d, 79cace57.
  e78b228e touches the fork's `wshrpctypes.go`: re-check the GPU/sysinfo RPC entries survive.

## Not verified

Nothing was built or run: no `go build`, `go test`, `npm ci`, typecheck or app launch, and no combined pick of the PICK-NOW set.
Trials are per-commit cherry-picks onto `origin/main` only. Verdicts on usefulness are from commit subjects and file lists,
not from reading every diff; the dependency bumps' security value was not checked against advisories. Whether the fork
publishes release builds (which decides the CI SKIPs) was inferred, not confirmed.

## Per commit (upstream order)

| Upstream | Trial | Overlap with fork files | Verdict | Why |
|---|---|---|---|---|
| `c0687de2` Bump qs and express (#3328) | CONFLICT | no | LATER | npm bump; package-lock.json conflict only because an earlier bump was not taken; regenerate the lock (npm install) after W1, then re-check (W2) |
| `81f7b1a5` Update Google Gemini model details in documentation (#3324) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `a5ac0962` Bump google.golang.org/api from 0.275.0 to 0.277.0 (#3274) | CONFLICT | no | LATER | Go module bump; go.mod/go.sum conflict only because an earlier Go bump was not taken; re-pick in order after W1 Go bumps (W2) |
| `54cbf68a` Bump shell-quote from 1.8.3 to 1.8.4 (#3364) | CONFLICT | no | LATER | npm bump; package-lock.json conflict only because an earlier bump was not taken; regenerate the lock (npm install) after W1, then re-check (W2) |
| `e1fc9a09` Bump tmp from 0.2.5 to 0.2.7 (#3338) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `eec78e22` Bump golang.org/x/crypto from 0.50.0 to 0.52.0 (#3340) | CONFLICT | no | LATER | Go module bump; go.mod/go.sum conflict only because an earlier Go bump was not taken; re-pick in order after W1 Go bumps (W2) |
| `ee129047` Bump ws from 8.19.0 to 8.21.0 (#3337) | CONFLICT | no | LATER | npm bump; package-lock.json conflict only because an earlier bump was not taken; regenerate the lock (npm install) after W1, then re-check (W2) |
| `5a6be9c8` Bump mermaid from 11.12.3 to 11.15.0 (#3307) | CONFLICT | no | LATER | npm bump; package-lock.json conflict only because an earlier bump was not taken; regenerate the lock (npm install) after W1, then re-check (W2) |
| `98ef0ae9` Bump ip-address from 10.1.0 to 10.2.0 (#3297) | CONFLICT | no | LATER | npm bump; package-lock.json conflict only because an earlier bump was not taken; regenerate the lock (npm install) after W1, then re-check (W2) |
| `242124b2` Bump fast-uri from 3.1.0 to 3.1.2 (#3300) | CONFLICT | no | LATER | npm bump; package-lock.json conflict only because an earlier bump was not taken; regenerate the lock (npm install) after W1, then re-check (W2) |
| `858222bc` Bump github.com/mattn/go-sqlite3 from 1.14.40 to 1.14.44 (#3272) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `78f42ae3` Bump github.com/shirou/gopsutil/v4 from 4.26.3 to 4.26.4 (#3273) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `154fcb1e` Bump webpack-dev-server from 5.2.2 to 5.2.5 (#3321) | CONFLICT | no | LATER | npm bump; package-lock.json conflict only because an earlier bump was not taken; regenerate the lock (npm install) after W1, then re-check (W2) |
| `a3bbf777` Bump the dev-dependencies-minor group across 1 directory with 9 updates (#3352) | CONFLICT | no | LATER | npm bump; package-lock.json conflict only because an earlier bump was not taken; regenerate the lock (npm install) after W1, then re-check (W2) |
| `d180a0ea` Bump @xmldom/xmldom from 0.8.12 to 0.8.13 (#3240) | CONFLICT | no | LATER | npm bump; package-lock.json conflict only because an earlier bump was not taken; regenerate the lock (npm install) after W1, then re-check (W2) |
| `22197d49` Bump tar from 7.5.11 to 7.5.16 (#3377) | CONFLICT | no | LATER | npm bump; package-lock.json conflict only because an earlier bump was not taken; regenerate the lock (npm install) after W1, then re-check (W2) |
| `37e15434` Bump golang.org/x/term from 0.43.0 to 0.44.0 (#3391) | CONFLICT | no | LATER | Go module bump; go.mod/go.sum conflict only because an earlier Go bump was not taken; re-pick in order after W1 Go bumps (W2) |
| `0a434cfc` Bump launch-editor from 2.12.0 to 2.14.1 (#3378) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `8db3c976` Bump form-data from 4.0.5 to 4.0.6 (#3380) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `d8459413` Bump github.com/ebitengine/purego from 0.10.0 to 0.10.1 (#3390) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `c99022c1` Bump the prod-dependencies-minor group across 1 directory with 8 updates (#3392) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `54f18c63` Bump body-parser from 1.20.5 to 1.20.6 (#3452) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `8fef32b3` Bump webpack-dev-server from 5.2.5 to 5.2.6 (#3449) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `4289b1e3` Bump tar from 7.5.16 to 7.5.22 (#3448) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `f8a3d01e` Bump fast-uri from 3.1.2 to 3.1.4 (#3446) | CONFLICT | no | LATER | npm bump; package-lock.json conflict only because an earlier bump was not taken; regenerate the lock (npm install) after W1, then re-check (W2) |
| `9e884674` Bump immutable from 5.1.5 to 5.1.9 (#3444) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `bc507bb8` Bump google.golang.org/grpc from 1.80.0 to 1.82.1 (#3445) | CONFLICT | no | LATER | Go module bump; go.mod/go.sum conflict only because an earlier Go bump was not taken; re-pick in order after W1 Go bumps (W2) |
| `086efc40` Bump websocket-driver from 0.7.4 to 0.7.5 (#3437) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `35dc57f1` fix(wsh): accept block reference as positional arg for deleteblock (#3430) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `3ad0acad` feat(wsh): add 'tab list' and 'tab move' commands for scriptable tab management (#3426) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `a4447c15` Bump golang.org/x/net from 0.54.0 to 0.55.0 (#3410) | CONFLICT | no | LATER | Go module bump; go.mod/go.sum conflict only because an earlier Go bump was not taken; re-pick in order after W1 Go bumps (W2) |
| `16072c14` Add Linux quickdev task (#3521) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `bf4beb83` fix(wcore): add ListAllWorkspaces so wsh CLI sees unsaved/scratch workspaces (#3514) | EMPTY | YES: pkg/wshrpc/wshrpctypes.go | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `11128da6` Bump js-yaml from 3.14.1 to 3.15.2 (#3504) | CONFLICT | no | LATER | npm bump; package-lock.json conflict only because an earlier bump was not taken; regenerate the lock (npm install) after W1, then re-check (W2) |
| `3e2f57e8` Bump fast-uri from 3.1.4 to 3.1.7 (#3491) | CONFLICT | no | LATER | npm bump; package-lock.json conflict only because an earlier bump was not taken; regenerate the lock (npm install) after W1, then re-check (W2) |
| `0a2c437f` fix: preserve reasoning_content for DeepSeek chat completions (#3290) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `535ad362` Bump image-size from 2.0.2 to 2.0.4 (#3519) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `b713d179` Bump joi from 17.13.3 to 17.13.7 (#3503) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `c11ec2fc` Bump fflate from 0.7.4 to 0.7.5 (#3494) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `eab06faf` Bump @humanfs/node from 0.16.7 to 0.16.8 (#3493) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `57a4ab39` Bump @xmldom/xmldom from 0.8.13 to 0.8.15 (#3492) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `ef4ec561` Bump browserslist from 4.28.1 to 4.28.8 (#3489) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `6ae57d2f` Bump google.golang.org/grpc from 1.82.1 to 1.83.1 (#3488) | CONFLICT | no | LATER | Go module bump; go.mod/go.sum conflict only because an earlier Go bump was not taken; re-pick in order after W1 Go bumps (W2) |
| `f7d1a80f` Bump nanoid from 3.3.11 to 3.3.18 (#3473) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `a7e69c44` Bump google.golang.org/grpc from 1.83.1 to 1.83.2 (#3523) | CONFLICT | no | LATER | Go module bump; go.mod/go.sum conflict only because an earlier Go bump was not taken; re-pick in order after W1 Go bumps (W2) |
| `ed0d0a67` Bump brace-expansion (#3470) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `1a923fcd` Bump ip-address from 10.2.0 to 10.4.0 (#3461) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `d9dbbbfa` Bump vite from 6.4.2 to 6.4.3 (#3379) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `fd3e4440` Bump golang.org/x/crypto from 0.55.0 to 0.57.0 (#3398) | CONFLICT | no | LATER | Go module bump; go.mod/go.sum conflict only because an earlier Go bump was not taken; re-pick in order after W1 Go bumps (W2) |
| `cf193099` fix: declare sharp for image optimization (#3524) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `215171d3` build(deps): bump lodash from 4.17.23 to 4.18.1 (#3180) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `c58bf7f3` Fix OSC 8 links using Wave terminal web-link handling (#3528) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `6d61b999` Allow Cosmos tunnel domains in component preview (#3532) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `6251929f` Bump svgo from 3.3.2 to 3.3.5 (#3522) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `6cc03378` Bump actions/upload-pages-artifact from 4 to 5 in /.github/workflows (#3229) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `3c01cef5` Bump softprops/action-gh-release from 2 to 3 in /.github/workflows (#3227) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `9610c657` Align Go modules and CI on Go 1.26.8 (#3537) | CONFLICT | no | LATER | Go 1.26.8 toolchain alignment across go.mod, demos and CI; conflicts (touches go.mod and workflows); check local toolchain first (W2) |
| `8a02f543` Remove TestDriver.ai integration (#3535) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `bc6de9a1` build(deps): bump fast-uri from 3.1.7 to 3.1.8 (#3534) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `9f1c9670` Keep slow dev renderer startup recoverable (#3536) | EMPTY | no | HAVE | patch is already in the fork: it arrived in the 2026-10-21 sync squash (d2ee9484); the pick is empty |
| `6c56433d` build(deps): bump http-proxy-middleware from 2.0.9 to 2.0.12 (#3612) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `4b199f05` build(deps): bump joi from 17.13.7 to 17.13.9 (#3594) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `5142c8db` build(deps): bump fast-uri from 3.1.8 to 3.1.9 (#3576) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `6f294f7c` build(deps): bump source-map-js from 1.2.1 to 1.2.2 (#3562) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `8052998e` build(deps): bump compression from 1.8.1 to 1.8.2 (#3565) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `a3e0d910` build(deps): bump qs from 6.15.2 to 6.15.4 (#3593) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `1b30e9c7` build(deps): bump body-parser from 1.20.6 to 1.20.9 (#3592) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `280c801a` build(deps): bump postcss-selector-parser (#3577) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `be376a2a` build(deps): bump zod from 4.1.12 to 4.6.7 (#3578) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `2bc2ee12` build(deps): bump colord from 2.9.3 to 2.10.0 (#3499) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `4c917ee0` build(deps): bump go.opentelemetry.io/otel/trace from 1.44.0 to 1.47.0 (#3591) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `a4025602` build(deps-dev): bump vite from 6.4.3 to 6.4.5 (#3579) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `7b3525e5` build(deps): bump @babel/core from 7.28.4 to 7.29.13 (#3615) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `ed8e22a3` Bump github.com/fsnotify/fsnotify from 1.9.0 to 1.10.1 (#3397) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `29285ceb` build(deps): bump github.com/invopop/jsonschema from 0.13.0 to 0.14.0 (#3389) | CONFLICT | no | LATER | Go module bump; go.mod/go.sum conflict only because an earlier Go bump was not taken; re-pick in order after W1 Go bumps (W2) |
| `be6c9883` build(deps): bump path-to-regexp from 0.1.12 to 0.1.13 (#3624) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `33261c61` build(deps): bump follow-redirects from 1.15.11 to 1.16.3 (#3623) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `1d8d1c1c` build(deps): bump terser from 5.44.0 to 5.51.4 (#3619) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `67058db1` build(deps): bump webpack from 5.101.3 to 5.113.0 (#3622) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `f6f7c68b` build(deps): bump ws (#3625) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `671e0f01` build(deps): bump tar-fs (#3618) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `7afed5a6` build(deps-dev): bump sharp from 0.34.5 to 0.35.5 (#3610) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `6cb56d61` build(deps): bump webpack-dev-middleware from 7.4.5 to 7.4.6 (#3621) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `865f3a3c` build(deps-dev): bump ip-address from 10.4.0 to 10.7.2 (#3530) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `364acd76` build(deps): bump proxy-addr from 2.0.7 to 2.0.8 (#3614) | CLEAN | no | PICK-NOW | dependency bump, clean on its own; lock-only or manifest-only; verify together with `npm ci` / `go mod tidy` when taken as a batch |
| `1c01a4a9` Support GPT-6 models in Wave AI BYOK modes (#3626) | CLEAN | no | LATER | GPT-6 BYOK support (OpenAI backend, 8 files); clean, but a feature: take in W3 or W1 if the fork uses OpenAI BYOK |
| `e78b228e` Remove Wave AI cloud provider (BYOK-only) (#3627) | CONFLICT | YES: pkg/wshrpc/wshrpctypes.go | LATER | removes the Wave cloud AI provider, 40 files, touches fork file wshrpctypes.go; big feature-sized change, take as W3 after the fork decides to follow BYOK-only |
| `17a64d30` Remove Wave cloud AI references from docs and provider schema (#3628) | CLEAN | no | LATER | docs/UI follow-up of e78b228e (Wave cloud AI removal); depends on e78b228e (W3) |
| `512bf732` fix(web): stop handlers after error responses (#3529) | CLEAN | no | PICK-NOW | pkg/web handlers stop after error responses; fix with a test, clean, no fork-file overlap |
| `073c147d` v0.14.6 release notes, BYOK onboarding copy, docs/community cleanup (#3629) | CLEAN | no | LATER | docs/UI follow-up of e78b228e (Wave cloud AI removal); depends on e78b228e (W3) |
| `79cace57` Fix docsite build, remove Discord/Storybook references, refresh AI mo… (#3630) | CONFLICT | no | LATER | docs/UI follow-up of e78b228e (Wave cloud AI removal); depends on e78b228e (W3) |
| `b9809eb0` Update transitive npm dependencies for security fixes (#3635) | CONFLICT | no | LATER | security-driven transitive npm update; package-lock.json conflict: regenerate the lock after the W1 bumps (W2, security first) |
| `e25c7f10` chore: bump package version to 0.14.6-beta.0 | CLEAN | no | SKIP | release version bump; fork versions itself |
| `ca728247` Temporarily disable Windows build (#3636) | CLEAN | no | SKIP | upstream release-pipeline chore (build-helper.yml); take only if the fork starts publishing those builds |
| `2583a631` chore: bump package version to 0.14.6-beta.1 | CONFLICT | no | SKIP | release version bump; fork versions itself |
| `a665e915` Pin snapcraft to 8.x/stable in build helper (#3638) | CLEAN | no | SKIP | upstream release-pipeline chore (build-helper.yml); take only if the fork starts publishing those builds |
| `8c71b439` chore: bump package version to 0.14.6-beta.2 | CONFLICT | no | SKIP | release version bump; fork versions itself |
| `f678d71a` Preinstall core22 snap in build helper (#3639) | CONFLICT | no | SKIP | upstream release-pipeline chore (build-helper.yml); take only if the fork starts publishing those builds |
| `5b66344f` chore: bump package version to 0.14.6-beta.3 | CONFLICT | no | SKIP | release version bump; fork versions itself |
| `5f7f0182` chore: bump package version to 0.14.6-beta.4 | CONFLICT | no | SKIP | release version bump; fork versions itself |
| `2c128dd4` chore: bump package version to 0.14.6-beta.5 | CONFLICT | no | SKIP | release version bump; fork versions itself |
