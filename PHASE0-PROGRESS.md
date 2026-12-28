# Phase 0 Progress — Tizen Port (stopped 2026-12-28 ~16:40 SAST)

Status: **PAUSED mid-Phase 0. Nothing is running.** Pick up from "Resume
tomorrow" below.

No prompt file exists in the repo, so this file replaces "edit the original
prompt": it records the prompt checklist with live status, plus exact resume
commands.

## Environment checklist (verified)

| Item | Status | Detail |
|---|---|---|
| Workspace | NOTE | Prompt says `/home/samuel/Projects/MVP` (empty). Real workspace: `/home/samuel/CinemaOS-TV-App-Tizen`. Repo already cloned, branch `cinemaos`, clean, origin `TTG3301/CinemaOS-TV-App-Tizen`. Do not clone again. |
| OS: Ubuntu 20.04+ | **FAIL** | Host is **Arch Linux** (rolling). Tizen Studio officially supports Ubuntu only. Installer forced `ubuntu-64` packages. Native/emulator host libs were not installed (no apt/dpkg). Risk noted; CLI may still work; verify tomorrow. |
| Node.js 22+ | PASS | Installed user-level: `~/.local/opt/node-v22.12.0-linux-x64`, symlinked in `~/.local/bin`. v22.12.0. |
| npm | PASS | 10.9.0 (same install as Node). |
| pnpm | PASS | 10.34.10 (installed to `~/.local`, global prefix). |
| Git | PASS | 2.98.0. |
| VS Code 1.92+ | PASS | 1.138.0. VS Code Tizen extensions are **not** installed. |
| JDK 8+ | PASS | Temurin 17.0.21.1 at `~/.local/opt/jdk-17.0.21.1+2`. Needs `JAVA_HOME`/`PATH` set in each shell. |
| Python 3.8 (for VS Code Tizen ext) | **FAIL** | Only Python 3.14.10. Not needed for the `tizen-sdk` CLI path. |
| Free disk | PASS | 272 GB free on `/home`. **Trap:** `/tmp` is a 3.8 GB tmpfs and filled during SDK download/extract. Use `TMPDIR` on `/home` tomorrow. |
| Tizen SDK | **PARTIAL** | `/home/samuel/tizen-sdk` exists, 7.0 GB, **104 package manifests**. No `sdk.info`, no `.install-result` → `tizen` CLI currently fails with "Tizen Studio is not installed properly". |
| `tizen` CLI | **BLOCKED** | Fails until SDK install is resumed/finished. Binary present at `/home/samuel/tizen-sdk/tools/ide/bin/tizen`. |
| `sdb` | NOT INSTALLED YET | Comes with SDK finalization/TV tools. |
| Samsung agent skills | PASS | Downloaded to `.tools/tizen-agent-skills/` (tarball, not git clone; clone timed out). `tizen-sdk` CLI built at `.tools/tizen-agent-skills/tizen-sdk-skills/tizen-cli/dist/tizen-sdk.js`. `--doctor` passes except SDK/sdb. `.tools/` is untracked in git. |
| TV info (model/year, Tizen version, IP, same LAN, Samsung account) | **NEEDED FROM YOU** | Unknown. |
| API keys (TMDB, Supabase URL/key) | **NEEDED FROM YOU** | Unknown. Needed from Phase 2/3; keep in local `.env` (not created yet). |

## Phase 0 deliverables

| Deliverable | Status |
|---|---|
| Clone repo, read README, `docs/essential-mode.md`, `plugins/cinemaos/*.js` | DONE |
| `docs/PROVIDERS.md` | DONE. Covers all 7 provider files (6 in manifest + `animesalt` not in manifest). NOTE: `docs/` is in `.gitignore`, so the file is not tracked. |
| Hello World Tizen web app + signed `.wgt` | **NOT DONE** — blocked on SDK finalization (then TV SDK, project create, build). |
| Hello World install steps | **NOT DONE** — comes with the app. |
| Verify Hello World on TV | NOT DONE |

## SDK install details (state at stop)

Installer used:
`bash .tools/tizen-agent-skills/tizen-sdk-skills/tizen-cli/dist/scripts/tizen-sdk-install/tizen-sdk-install.sh --path /home/samuel/tizen-sdk --download-jobs 4`

- Reached pass 2, package 109/120; stopped by user. Resume support exists:
  packages with a manifest in `/home/samuel/tizen-sdk/.package/*.manifest` are skipped on re-run.
- Downloaded packages: 104 manifests (includes WebCLI, TIZEN-10.0,
  TIZEN-10.0-WebAppDevelopment(-CLI), COMMON-*, embedded-java,
  certificate-manager-product, certificate-generator, aarch64/riscv64 cross gcc).
- **Missing manifests (need reinstall):**
  - `tizen-10.0-emulator-image-x86-64`
  - `tizen-10.0-rs-device.core`
  - `cross-arm-gcc-14.2`
  - `cross-x86-64-gcc-14.2`
  - `8.0-vs-tools-add-ons`, `9.0-vs-tools-add-ons`, `10.0-vs-tools-add-ons`
  - (installer had also reached 109/120; a few trailing optional packages may
    still be unprocessed)
- Four `-rs-*` packages failed earlier (remote-scripting, optional).
- Emulator image is needed for UI tests later. Most `vs-tools-add-ons` and
  `-rs-*` packages are optional for a Web TV build.
- Main cause of failures: slow/stalling downloads from `download.tizen.org`
  and `/tmp` tmpfs full (3.8 GB) during big extracts. Partial temp dir left at
  `/tmp/tmp.WYNCS082nN` (314 MB, will vanish on reboot).
- Resume note: the script's parallel `curl` has `--max-time 1800` and no stall
  detection. Earlier I killed stalled curls manually (a watchdog killed any
  download whose size did not change in 24 s). Expect to do this again.

## Files changed / created

- `docs/PROVIDERS.md` (gitignored by existing `docs/` rule)
- `PHASE0-PROGRESS.md` (this file)
- `.tools/tizen-agent-skills/` (Samsung skills + built CLI; untracked)
- Outside project (user-level tools, no root used):
  - `~/.local/opt/node-v22.12.0-linux-x64`, `~/.local/bin/{node,npm,npx}`
  - `~/.local/opt/jdk-17.0.21.1+2`
  - `~/tizen-sdk` (partial SDK, 7.0 GB)
- No git commits, no pushes, no `.env`.

## Resume tomorrow

1. Set up shell:
   ```bash
   export PATH="$HOME/.local/bin:$HOME/.local/opt/jdk-17.0.21.1+2/bin:$PATH"
   export JAVA_HOME="$HOME/.local/opt/jdk-17.0.21.1+2"
   ```
2. Use a disk-backed temp dir for the installer (avoids the `/tmp` tmpfs):
   ```bash
   mkdir -p ~/.cache/tizen-tmp && export TMPDIR=~/.cache/tizen-tmp
   ```
   (Check whether the installer honors `TMPDIR`; it used `/tmp/tmp.*` from
   `mktemp -d`. If not, free `/tmp` by deleting installed zips during the run,
   or edit/skip optional packages.)
3. Re-run the SDK installer (it skips installed manifests):
   ```bash
   bash .tools/tizen-agent-skills/tizen-sdk-skills/tizen-cli/dist/scripts/tizen-sdk-install/tizen-sdk-install.sh --path /home/samuel/tizen-sdk --download-jobs 4
   ```
   Watch progress in the process log. Kill stuck curls only if a download file
   stops growing for ~25 s. Delete large already-extracted `.zip` files in the
   temp dir if `df -h /tmp` fills.
4. Verify: `/home/samuel/tizen-sdk/sdk.info` exists; then
   `node .tools/tizen-agent-skills/tizen-sdk-skills/tizen-cli/bin/tizen-sdk.js sdk-install`
   should report success, and `--doctor` should show SDK ok.
5. Install the TV SDK extension (TV-SAMSUNG-Public):
   ```bash
   node .tools/tizen-agent-skills/tizen-sdk-skills/tizen-cli/bin/tizen-sdk.js tv-sdk-install
   ```
   (Run the suggested script command; same stall risk.)
6. List TV templates, create Hello World (`--type tv`, name ≥10 ASCII chars,
   e.g. `CinemaHelloTV`), build/sign:
   ```bash
   node .../bin/tizen-sdk.js list-templates --type tv
   node .../bin/tizen-sdk.js create-project --type tv --template <T> --parent-path /home/samuel/CinemaOS-TV-App-Tizen/tizen --name CinemaHelloTV
   node .../bin/tizen-sdk.js build-project --project /home/samuel/CinemaOS-TV-App-Tizen/tizen/CinemaHelloTV
   ```
7. Set up a Samsung certificate profile with your account + TV DUID (needs
   your Samsung login and the TV on the same network), rebuild so the `.wgt`
   is signed for your TV, then write install steps.
8. Then answer the questions in "Info needed from you" and close Phase 0.

## Info needed from the user (asked Phase 0)

1. TV model and year.
2. Tizen version (TV: Support/About or Settings → About).
3. TV IP address and whether TV and PC are on the same LAN.
4. Samsung account available for certificate sign-in? (yes/no)
5. TMDB API key (v3).
6. Supabase URL + anon key for CinemaOS account/watchlist/history sync.
7. Decision on OS risk: Arch Linux is not officially supported by Tizen
   Studio. Options: (a) continue on Arch with CLI only (no Ubuntu host libs /
   emulator may fail), (b) use an Ubuntu 22.04 container/VM for the SDK.
