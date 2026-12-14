# RustyOS — Chat Handoff Summary

**Purpose:** paste/context for continuing this project from a new chat (e.g. inside WSL).
**Written:** 2026-12-14, from the Windows-side session. **Full plan:** `PLAN.md` in this repo (read it first).

## 1. Project in one paragraph

Build **RustyOS**: a custom, **no-Google** fork of LineageOS for the Samsung Galaxy A73 5G
(**SM-A736B**, codename `a73xq`, board `lahaina`/SM7325), where everything *new* is written in
**Rust** (services, settings backend, assistant backend, host tools) on top of the pinned
LineageOS/AOSP base (which stays C++/Java/Kotlin — a full Rust rewrite of Android/kernel is not
feasible). UI = RRO overlays first, then minimal forks of SystemUI/Settings. Builds happen on
Linux; releases are signed with own keys + OTA. This repo is **only the device tree**, not a
full Android source checkout.

## 2. Repo & verified device facts

- Repo: `github.com/SyntraX2/RustyOS_a73`, branch **`rustyos-0.1`** (local path on Windows:
  `C:\Users\tamir\OneDrive\מסמכים\RustyOS_a73`, visible in WSL under `/mnt/c/Users/tamir/OneDrive/...`).
- Latest commits: `4771830` (PLAN: must-have features), `df10cc0` (PLAN added), `5c85633` (upstream DT).
- Product: `lineage_a73xq` (`PRODUCT_MODEL=SM-A736B`, shipping API 31, 1080×2400 @450dpi),
  inherits `sm7325-common` (`lineage.dependencies`), kernel config `vendor/lineage-a73xq_defconfig`
  (lives in kernel repo, not here).
- Blobs (`proprietary-files.txt`): stock `A736BXXSCGZH1` — CamX/Samsung camera, Dolby/SoundBooster,
  CS35L40 speakers, NXP SN100U NFC, fingerprint libs, touchscreen fw for BOE/CSOT/SDC/SDC-4th panels,
  WiFi fw revisions 2–10. **Never commit extracted blobs; `proprietary-files.txt` is the source of truth.**
- Device code here: C++ sensors sub-HAL (`sensors/`), `init/` rc, audio/display configs
  (QDCM panels, displayconfig), RROs in `resource-overlay/{Frameworks,SystemUI,Settings,SettingsProvider,Wifi}`,
  UDFPS (`540|2170|114`), `VENDOR_SECURITY_PATCH := 2026-08-05`.

## 3. Locked decisions (details in PLAN.md)

1. **Rust scope:** new components only (Rust daemon via AIDL/JNI, telemetry/settings lib, host tools;
   sensors sub-HAL port is optional Phase 5). Kernel/HALs/blobs stay untouched.
2. **Base:** pinned to current device tree as-is. **Exact LineageOS branch still unconfirmed (Phase 0 task)** —
   wiki emulator examples use `lineage-24.0`, but the DT-matched branch must be verified against
   `sm7325-common`/kernel/vendor commits before syncing.
3. **Flavour: vanilla only, NO Google ever** (no GApps variant, no microG bundled).
4. **Build/release:** Linux (WSL2 here), own signing keys (back up offline — irreversible), OTA JSON.
5. **UI:** overlays/RRO first, then small `RustyOS:`-prefixed fork patches to SystemUI/Settings.

## 4. Must-have features (PLAN.md §5 — block public release until all pass testing)

1. **Dual-PIN ephemeral profile:** main PIN → normal profile + fingerprint; second PIN → clean
   ephemeral user, wiped on switch-back/reboot/timeout; user-chosen persistent allowlist (theme,
   wallpaper…) survives, app data never does. ⚠️ Hardest/riskest item: Android requires boot user 0
   DE-unlocked before user switching — needs a Phase‑2 spike with go/no-go gate (fallback: Private-
   Space-style profile). PIN-only for ephemeral (no biometrics); honest docs: not plausible
   deniability, not secure-erase.
2. **F-Droid preinstalled** (+ privileged ext if branch allows), signature-stable across OTAs.
3. **Terminal emulator** (branch's built-in Terminal, else Termux from F-Droid; shell UID, no root).
4. **Full theming + Theme Creator:** curated RRO packs now; creator app later — Rust generator
   validates params, installs runtime RRO, safe reset, no bootloop risk. Theme choice is a §5.1
   persistent-allowlist item.
5. **NO Google:** Firefox default browser (telemetry off), no Play/Gmail/Chrome/GMS/Google TTS;
   non-Google captive-portal/DNS defaults; docs must state some apps won't work.
6. **AI assistant (opt-in, off by default):** user's own API key + any OpenAI-compatible base URL
   (OpenAI/OpenRouter/…), keys in per-user Keystore (wiped with ephemeral profile); offline STT
   (Whisper/Vosk) + offline TTS (Piper/RHVoice); tool actions only via allowlist + user confirmation;
   **kill switch stops service, revokes mic, removes assist — no wake-word listening in v1**.
7. **Sensors-off mode (OneUI-like):** QS tile + Settings, gates `SensorService` + this tree's sensors
   sub-HAL; motion/environment sensors only in v1 (mic/camera/UDFPS unaffected, documented).

Rust components planned: `rustyos_service` daemon, `rustyos_telemetry`, `rustyos_ephemeral`
snapshot applier, `rusty_assistant` backend, theme generator, `rustyos-host-tools` (blob checker,
OTA manifest). Structure/roadmap/checklists: PLAN.md §4, §9, §10, §11.

## 5. Windows-side state (verified 2026-12-14)

- Host: Windows 11 Home, Ryzen 7 5800H (8c/16t, virtualization enabled), **only C: drive, ~81 GB free** (⚠️ blocker, see §7).
- Android Studio installed; SDK at `%LOCALAPPDATA%\Android\Sdk`; **emulator 36.6.11** installed
  (37.3.10 available as update); **WHPX usable** (`emulator -accel-check` passed).
- Platforms installed: `android-35`, `android-36.1`, `android-37.0`. System images installed:
  **only** `android-37.0/google_apis_playstore_ps16k/x86_64` (Google image — pre-existing).
  Existing AVD: `Medium_Phone` (launch: `& "$env:LOCALAPPDATA\Android\Sdk\emulator\emulator.exe" -avd Medium_Phone`).
- Java: system Java 25 (`C:\Program Files\Common Files\Oracle\Java\javapath\java.exe`); for SDK tools use
  Studio's JDK 21: `$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"`.
- Command-line tools **downloaded and installed during this chat**: zip
  `%TEMP%\opencode\commandlinetools-win_latest.zip` (141.5 MB, `commandlinetools-win-17093898_latest.zip`
  from `dl.google.com/android/repository/`) → unpacked to `Sdk\cmdline-tools\latest\`.
  ⚠️ New tools deprecate `sdkmanager`: `sdkmanager.bat` is a shim to **Android CLI** (`android.exe`, v1.1.17205650).
  Use: `& "$sdk\cmdline-tools\latest\bin\android.exe" --sdk=$sdk sdk list|install ...` (package paths
  display with `/` but install accepts `;` style). Licenses dir already exists in SDK.
- **Interrupted:** installing the no-Google image was stopped by the user mid-download and did **not**
  complete (verified: no `default` image in `system-images\`). Available & intended:
  `system-images;android-37.0;default;x86_64` (v6.0.0, no Google APIs). Resume with:
  ```powershell
  $env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"; $sdk = "$env:LOCALAPPDATA\Android\Sdk"
  & "$sdk\cmdline-tools\latest\bin\android.exe" --sdk=$sdk sdk install 'system-images;android-37.0;default;x86_64'
  ```
  Then create AVD `RustyOS_Test` on it (Android Studio Device Manager, or `avdmanager.bat` from `cmdline-tools\latest\bin`).

## 6. WSL state (verified 2026-12-14)

- Distro: `Ubuntu-24.04`, WSL2, **created today ~16:38 — essentially empty**: home has only dotfiles;
  **no source tree, no SDK/emulator, no build output in WSL**.
- Present: `git` only (no `java`/`repo`/`gcc`/`make` yet). `/dev/kvm` **exists** (nested virt OK),
  WSLg active (`DISPLAY=:0`, `WAYLAND_DISPLAY=wayland-0` — GUI windows appear on Windows desktop).
- Limits: WSL sees **7.5 GiB RAM, 16 threads**; **no `.wslconfig` exists** (`%USERPROFILE%\.wslconfig` absent).
- The DT is *visible* from WSL at `/mnt/c/Users/tamir/OneDrive/מסמכים/RustyOS_a73` — **editing there is fine,
  building there is not** (NTFS/OneDrive: slow, symlinks/permissions/case break builds; Hebrew path breaks some tools).

## 7. How compiling works (the agreed approach)

Pure-Windows compilation is **not supported** (AOSP/Lineage builds are Linux-only; MSYS2/Cygwin obsolete).
Agreed approach: **drive the WSL compile from Windows PowerShell** (all commands typed on Windows, in this
repo dir), build inside WSL's ext4 at `~/android/lineage`. Disk/RAM blockers must be fixed first —
wiki recommends ~400 GB storage + 64 GB RAM for lineage‑21+ (less works, slower/riskier); you have
~81 GB free and a 16 GB host. **Free disk space before `repo sync`.**

```ini
# %USERPROFILE%\.wslconfig (create, then: wsl --shutdown)
[wsl2]
memory=12GB
swap=32GB
processors=16
```

```powershell
# build packages (in WSL; Java is bundled in-source for lineage-18.1+)
wsl -d Ubuntu-24.04 -- bash -lc "sudo apt update && sudo apt install -y bc bison build-essential ccache curl erofs-utils flex g++-multilib gcc-multilib git git-lfs gnupg gperf imagemagick kmod protobuf-compiler python3-protobuf python-is-python3 lib32readline-dev lib32z1-dev libdw-dev libelf-dev libgnutls28-dev lz4 libsdl1.2-dev libssl-dev libxml2 libxml2-utils lzop pngcrush rsync schedtool squashfs-tools xsltproc xxd zip zlib1g-dev"
wsl -d Ubuntu-24.04 -- bash -lc "sudo usermod -aG kvm $USER"   # then reopen WSL
```

```powershell
# one-time sync into WSL ext4 (branch must match DT — see §3.2)
wsl -d Ubuntu-24.04 -- bash -lc "mkdir -p ~/bin ~/android/lineage && curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo && chmod a+x ~/bin/repo && git config --global user.email you@email.com && git config --global user.name YOU && git lfs install"
wsl -d Ubuntu-24.04 -- bash -lc "cd ~/android/lineage && PATH=$HOME/bin:$PATH repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs --no-clone-bundle && repo sync"
```

**Real phone (SM-A736B):** clone DT from GitHub into the tree, `breakfast lineage_a73xq` (auto-pulls
`sm7325-common` + kernel via `lineage.dependencies`), extract blobs with
`device/samsung/a73xq/extract-files.py <stock A736BXXSCGZH1 dump>` (+ sm7325-common equivalents,
then `./setup-makefiles.py`), then `brunch lineage_a73xq userdebug` → zip in
`out/target/product/a73xq/` under `\\wsl.localhost\Ubuntu-24.04\home\tamir\android\lineage\...`.
Flash on real hardware only. Edit loop: edit DT under `/mnt/c`, commit/push, `git pull` in
`~/android/lineage/device/samsung/a73xq`, rebuild. Don't bare-`repo sync` over uncommitted work.

**Emulator:** the a73xq build cannot run in any emulator (no lahaina/Samsung emulation). Emulator
testing uses the generic target (LineageOS 19+): `breakfast sdk_phone_x86_64 eng && mka -j8`, then:
- run in-place: `emulator` in the same WSL terminal (WSLg window; slower), or
- export: `mka emu_img_zip` (lineage‑21+) → `out/target/product/sdk_phone_x86_64/sdk-repo-linux-system-images.zip`
  → copy extracted `x86_64` folder to Windows `%LOCALAPPDATA%\Android\Sdk\system-images\android-<SDK>\lineage\x86_64\`
  → create/launch AVD there (fast WHPX path, recommended).
For quick app/UI testing *today*, the prebuilt Windows `default;x86_64` image (§5) serves the same purpose.

## 8. Immediate next steps (in order)

1. **Free disk on C:** to ≳200 GB (hard blocker for any `repo sync`).
2. **Phase 0 (PLAN.md):** confirm the exact pinned LineageOS branch + matching `sm7325-common`/kernel/vendor commits.
3. Create `.wslconfig` (§7), install WSL build packages + `kvm` group.
4. `repo init/sync` into `~/android/lineage`; clone DT `rustyos-0.1`; extract blobs from `A736BXXSCGZH1` dump.
5. First compile **unmodified** LineageOS for a73xq; boot on real SM‑A736B; run PLAN.md §9 checklist.
6. (Parallel/quick win) Resume the interrupted Windows `default;x86_64` image install (§5) → AVD `RustyOS_Test` for UI/app development.
7. Then PLAN.md phases 1–5: skin/preinstalls/sensors-off → Rust service + dual-PIN spike (**go/no-go gate**) →
   signed OTA → assistant + Theme Creator → optional hardening.
