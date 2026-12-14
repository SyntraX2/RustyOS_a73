# RustyOS — Custom LineageOS ROM for Samsung Galaxy A73 5G (SM-A736B / a73xq)

**Status:** Plan (not yet implemented)
**Target device:** SM-A736B, codename `a73xq`, board `lahaina` (SM7325 / Snapdragon 778G), 1080×2400, 450 dpi
**Decisions locked in:** Rust for custom components only · base pinned to current device tree · overlays + forked SystemUI/Settings for UI · Linux/WSL2 build with signed OTA releases · **NO Google (vanilla only, no GApps variant)** · F-Droid + Firefox + terminal preinstalled · dual-PIN ephemeral "clean" profile, custom AI assistant, theme creator, and sensors-off mode are **must-have features** (§5)

---

## 1. The one reality check first

> **You cannot rewrite LineageOS/Android in Rust.** The kernel (Samsung/QCOM vendor kernel, C), HALs, SurfaceFlinger, framework, and most apps are C++/Java/Kotlin, and closed vendor blobs are prebuilt binaries. Any "Rust ROM" marketing that implies otherwise is not achievable.

What *is* achievable — and what this plan does — is a **custom LineageOS fork where everything new is written in Rust**:

- New Rust system services / daemons exposed to Android via Binder (AIDL Rust backend) or JNI
- Rust libraries used by forked Settings/SystemUI code
- Rust host-side build/release tooling
- Optionally, later: porting small device C++ helpers (e.g. the sensors sub-HAL in this tree) to Rust

AOSP/LineageOS remains the base. RustyOS is a product/ branding/ feature layer on top. This is also how upstream Android itself is moving (new components increasingly allowed in Rust via Soong).

### Explicit non-goals for v1

- No Rust kernel, no Rust SurfaceFlinger/framework rewrite
- No replacing closed blobs (camera CamX, Dolby, fingerprint `libbauth*`, NFC, WiFi firmware) — they stay as-is from `proprietary-files.txt`
- No SELinux `permissive` shortcuts to make things "just work"
- No fingerprint spoofing tricks beyond what the pinned tree already does (see §6)

---

## 2. Current state (verified from this repo)

This directory is **only the device tree** (`device/samsung/a73xq`), not a full Android source checkout:

| Item | Fact |
|---|---|
| Branch / remote | `rustyos-0.1` ← `github.com/SyntraX2/RustyOS_a73`, HEAD `5c85633` (2026-11-01) |
| Product | `lineage_a73xq.mk`: `PRODUCT_NAME=lineage_a73xq`, `PRODUCT_MODEL=SM-A736B`, `PRODUCT_SHIPPING_API_LEVEL=31`, inherits `vendor/lineage/config/common_full_phone.mk` |
| Common tree | Depends on `device/samsung/sm7325-common` (`lineage.dependencies`); `BoardConfig.mk` includes its `BoardConfigCommon.mk` |
| Kernel | `TARGET_KERNEL_CONFIG := vendor/lineage-a73xq_defconfig` — lives in the kernel repo, **not here** |
| Blobs | `proprietary-files.txt` from stock `A736BXXSCGZH1`; camera (CamX/Samsung nodes), Dolby (`dax_param.bin`, SoundBooster), CS35L40 speaker firmware, NFC (NXP SN100U), fingerprint (egis/gf/syna test libs), touchscreen firmware for **BOE/CSOT/SDC/SDC-4th panels**, WiFi firmware **revisions 2–10** |
| Device-specific code | `sensors/` C++ sub-HAL (`SensorsSubHal.cpp`, 200 ms enable delay), `init/` rc files, `configs/audio`, `configs/display` (displayconfig + QDCM panel calibration), RROs in `resource-overlay/{Frameworks,SystemUI,Settings,SettingsProvider,Wifi}` |
| Device quirks already handled | UDFPS (`udfps_optical`, sensor at `540\|2170\|114`, gralloc bits, `surfaceflinger udfps_lib`), 1020 px power-button Y for haptics, status-bar/QS alignment, `VENDOR_SECURITY_PATCH := 2026-08-05` |

**Unknowns that must be resolved in Phase 0** (not guessed here): which LineageOS branch (Android version) this tree was cut from, and the matching branches/commits of `sm7325-common`, the kernel, and `vendor/samsung/{a73xq,sm7325-common}`. The `2026-08-05` vendor patch date and an Android 11 stock fingerprint in `lineage_a73xq.mk` suggest a recent Lineage branch with a deliberately old shipping fingerprint — verify, don't assume.

---

## 3. Target architecture

```
┌──────────────────────────────────────────────────────────────┐
│  RustyOS product layer (this plan's work)                     │
│  vendor/rustyos/ · packages/apps/RustySettings · RRO themes  │
│  bootanimation · wallpapers · QS tiles · Rust services       │
│  F-Droid · Firefox · Terminal (preinstalled, no Google)       │
│  RustyAssistant (API-key AI) · Theme Creator                  │
├──────────────────────────────────────────────────────────────┤
│  Forked apps (minimal, cherry-pick-friendly patches)          │
│  SystemUI · Settings · Trebuchet (Launcher)                   │
│  LockSettings/Keyguard (dual-PIN) · SensorService (sensors    │
│  off) · UserManager (ephemeral user)                          │
├──────────────────────────────────────────────────────────────┤
│  Rust components (Soong rust_library/rust_binary, AIDL/JNI)   │
│  rustyos_service · telemetry · ephemeral-snapshot applier ·   │
│  assistant backend (streaming/STT/TTS) · theme generator ·    │
│  host release tools                                           │
├──────────────────────────────────────────────────────────────┤
│  LineageOS base — PINNED branch (C++/Java/Kotlin)             │
│  frameworks · services · SystemUI/Settings upstream           │
├──────────────────────────────────────────────────────────────┤
│  device/samsung/a73xq (THIS repo) + sm7325-common + kernel    │
│  vendor blobs (unchanged, from A736BXXSCGZH1)                 │
└──────────────────────────────────────────────────────────────┘
```

Rules to keep the fork maintainable:

1. **Prefer overlays/RRO and `vendor.prop`/`device.mk` hooks** over editing upstream files.
2. **Fork patches stay small and isolated** (one feature per commit, prefixed `RustyOS:`) so rebasing onto newer pinned LineageOS is a `cherry-pick` exercise, not a rewrite.
3. **Rust code is additive**: if a Rust component breaks, the ROM still boots (service is restartable / optional, never on the critical boot path in v1).

---

## 4. Rust strategy (the "in Rust" part)

Built with Soong (`rust_library`, `rust_binary` / `rust_android_binary` in `Android.bp`), formatted with `rustfmt`, no crates.io at runtime — vendored/`cargo`-equivalent deps only as supported by the AOSP tree pinned in Phase 0.

### 4.1 Phase MVP — safe, high-value Rust

| Component | What it does | Interface to Android |
|---|---|---|
| **`rustyos-host-tools`** (host) | Blob-list sanity checker, OTA JSON manifest generator, release changelog/asset naming | Run on build host; zero device risk, immediate payoff |
| **`rustyos_telemetry` library** | Reads battery/thermal stats (sysfs via the service, never directly from apps), exposes aggregated history for a Settings "Battery & Thermals" page | JNI into Settings fork, or Binder |
| **`rustyos_service`** (device daemon) | Single restartable Rust daemon owning: thermal/battery profile application, charging info, device info (panel revision, WiFi fw rev, bootloader rev) for support/debug page | AIDL service (Rust backend), `init` rc with `disabled` + on-demand start |
| **`rustyos_ephemeral`** (part of the service) | On ephemeral-profile unlock: applies the user's persistent allowlist snapshot (§5.1); on exit/reboot/user-removal: verifies the ephemeral user is gone | Called by forked `UserManagerService`/`LockSettingsService` hooks; state in device-protected storage |
| **`rusty_assistant`** backend | OpenAI-compatible streaming chat (any base URL + key), tool/intent dispatch with confirmation; offline STT/TTS glue (Whisper/Piper via sherpa-onnx or Vosk/RHVoice) | Rust lib used via JNI by the assistant app; HTTP via rustls-based client (spike in Phase 2 — see §8 risk) |
| **theme generator** (part of `librustyos_settings`) | Validates theme parameters and generates the RRO/config the Theme Creator installs (§5.4) — invalid/safety-checked input only | JNI from Theme Creator app; install itself via privileged OverlayManager call |

Keep the daemon **out of boot-critical path** in v1: SystemUI/Settings talk to it if present, degrade gracefully if not.

### 4.2 Phase 2 — Rust inside the UI apps

- Shared Rust **settings backend library** (`librustyos_settings`) called from the Settings fork via JNI: profile storage, defaults migration, validation. Business logic in Rust, pixels in Kotlin/XML.
- Rust **QS tile backends** where the tile logic is non-UI (e.g. performance profile tile → service call).

### 4.3 Phase 3 (optional, only after OTA is stable)

- Port `sensors/` sub-HAL from C++ to Rust (it's small, self-contained, and already decommonized in this tree — the best port candidate). Requires sensor HAL AIDL/HIDL bridging care; **do not attempt before v0.1 ships.**
- Port small `init` helpers if any are added.

### 4.4 What stays non-Rust, deliberately

Kernel + modules (`modules.load`, `modules.load.recovery`), camera/audio/display HALs, vendor blobs, SurfaceFlinger UDFPS extension (`//hardware/samsung/fingerprint:libudfps_extension.samsung`, referenced in `device.mk`).

---

## 5. Must-have features (owner requirements — block public release until all 7 pass §9)

Alpha builds may lag behind; a public release does not ship until every item below is implemented and tested on real hardware.

### 5.1 Dual-PIN unlock + ephemeral "clean" profile (Tails-like) ⭐ hardest feature

**Behaviour:** two credentials set in Settings → RustyOS → Profiles:
- **Main PIN** (e.g. `1234`) → normal profile: all apps/data as usual, fingerprint (UDFPS) allowed.
- **Ephemeral PIN** (e.g. `4321`) → a **complete clean profile**: fresh apps data, no files, downloads, messages, or history. On switch-back, logout, reboot, shutdown, or optional idle timeout, the profile is **destroyed** (Android user removal deletes its credential-encrypted storage). Next entry starts clean again.

**Implementation (spike first in Phase 2 — see risk in §8):**
- Android-native route: **main user (id 0) + ephemeral secondary/guest user** (`user type …EPHEMERAL`, removed on switch-away). Fork `LockSettingsService`/`UserManagerService`/Keyguard so credential verification maps main-PIN → user 0, ephemeral-PIN → create/switch to the ephemeral user. Separate Gatekeeper attempt counters + lockouts per credential.
- Known hard sub-problem: at first boot the boot user (0) must be unlocked device-encrypted before Android allows switching users. The fork must unlock user 0 **internally and invisibly** when the ephemeral PIN is correct, switch immediately, and never start user-0 apps/UI. If the spike shows this is untenable on the pinned branch, fallback = an Android "Private Space"-style managed profile with its own lock (persists encrypted though — weaker wipe story, must be documented). **Decision gate at end of the Phase 2 spike.**
- **Persistent allowlist** ("things I set that it won't wipe"): user picks items in Settings (e.g. theme choice, wallpaper, sensors-off state, AI provider *type* — **not** API keys by default, F-Droid repos, a WiFi network, default browser). Stored as an encrypted snapshot in device-protected storage, applied by `rustyos_ephemeral` right after ephemeral unlock. App data/files are **never** carried over.
- **Security/truth notes (must be in the user docs):** anyone with the ephemeral PIN can read the persistent snapshot — never store secrets in it unless the user explicitly opts in with a warning. Fingerprint is **main-profile only** (biometric unlock is bound to a specific user's credential; ephemeral is PIN/password-only). The main profile's data still exists on flash, encrypted — this is **not** plausible deniability and **not** secure-erase (UFS trim/filesystem remnants); the existence of a second PIN is obvious in code. Don't oversell it as Tails.
- SIM/radio/telephony is shared hardware — the ephemeral profile can still make calls/SMS. State this in docs.

### 5.2 F-Droid preinstalled
Prebuilt upstream `org.fdroid.fdroid` (+ F-Droid Privileged Extension if the pinned branch's priv-app rules allow) via `PRODUCT_PACKAGES` in `vendor/rustyos/prebuilt/`. Signature must stay stable across OTAs; updates only via F-Droid itself (never sideload mismatched-signed copies). This is the app source for §5.3/§5.5/§5.6 models and voices.

### 5.3 Terminal emulator
Include the pinned branch's built-in Terminal app if present (LineageOS ships one on most branches); otherwise prebuilt Termux (F-Droid build) as a user app. Runs as the shell app UID — **no root by default**. Toggleable in Settings → Developer options. Fresh per-user data in the ephemeral profile (§5.1).

### 5.4 Full customization — themes + theme creator
- **Base:** existing RRO engine + `resource-overlay/` in this tree; curated theme packs (accent/Monet palette, shapes, QS style, icon packs, fonts, lockscreen clock, boot animation, wallpapers). Built on open libraries only (AOSP Material/AndroidX — Apache-2.0, no Google Play services dependency).
- **Theme Creator app:** pick/generate palette, shape, icon set, QS density, clock style → Rust `theme generator` (§4.1) validates parameters → installs as a runtime RRO (privileged app + `OverlayManagerService`, exclusive categories). One-click **Reset to stock** and a bootloop-safe fallback (invalid theme can never be installed; last-good theme restored on failure).
- Theme choice is a §5.1 persistent-allowlist item (carries into the ephemeral profile; everything else about it resets).

### 5.5 NO Google — privacy-first defaults
- **Vanilla build only. No GApps variant, ever** (supersedes the earlier §6.4 recommendation). No Play Store, Gmail, YouTube, Chrome, Google Search, Google TTS, or GMS of any kind preinstalled. microG is **not** bundled (users may sideload at their own risk — document that some banking/streaming apps will not work).
- **Default browser: Firefox** (upstream `org.mozilla.firefox` from F-Droid), telemetry opted out via distribution policy; user can pick another F-Droid browser. Cromite/Mull listed as documented alternatives, Firefox is the shipped default.
- No-Google plumbing: replace Google captive-portal/connectivity checks with a non-Google endpoint (e.g. Quad9/Mozilla), Private DNS pre-set option (Quad9/Mullvad), location default = GPS-only (+ Mozilla MLS only if a no-GMS provider is present on the pinned branch), offline TTS (§5.6) instead of Google TTS.
- Honest docs: some apps simply won't run without Play services. That's the point of this ROM; say so on the download page.

### 5.6 Custom AI assistant (user's own API key, can be turned fully off)
- **RustyAssistant app** + assist invocation (long-press home / QS tile). **Off by default, opt-in setup.**
- **Providers:** user enters base URL + API key for any OpenAI-compatible API — OpenAI, OpenRouter, Groq/Together/local LM Studio, etc. (§5.1: keys live in per-user Android Keystore; in the ephemeral profile they are wiped with it, and are **not** in the persistent allowlist unless the user explicitly opts in with a warning). Generic OpenAI-compatible protocol first; provider-specific quirks only if needed.
- **Voice in (free/offline):** on-device STT — Whisper (tiny/base) via sherpa-onnx, or Vosk small model, downloaded by the user on demand (model size shown before download; stored per user, wiped in ephemeral profile). No cloud STT.
- **Voice out:** offline TTS — Piper voices via sherpa-onnx (preferred, one engine with STT) or RHVoice/eSpeak-NG as system TTS engine. Cloud TTS (e.g. OpenAI endpoint) only if the user configures a provider. Default = offline.
- **Tools/actions:** assistant may *propose* Android actions (toggle WiFi/sensors-off/flashlight, open Settings page) — executed only via an allowlisted privileged intent bridge, each confirmed by the user in UI. No silent privileged actions.
- **OFF means OFF:** kill switch (Settings + QS tile) disables all components, stops the Rust backend, revokes mic permission, removes the assist role. **No always-listening wake word in v1** — activation is manual (button/tile/intent). Privacy indicator while mic is live.
- Docs: prompts go to the user's chosen provider over the network — costs, privacy, and hallucination caveats stated in the setup wizard.

### 5.7 Sensors-off mode (like OneUI)
- QS tile + Settings toggle: blocks motion/environment sensors (accelerometer, gyroscope, magnetometer/compass, proximity, ambient light, step/barometer…) device-wide — apps receive no events.
- **Implementation:** fork `SensorService` (system/core, generic, works for both profiles' apps) gated by a RustyOS setting; device sub-HAL in this tree (`sensors/SensorsSubHal.cpp`) honours the same flag for the grip/SSC sensors. Setting is device-global (survives profile switch); document that choice. State persists across reboot (user can also set "auto-on at boot" in the toggle's long-press options — later phase).
- **Scope honesty:** v1 = motion/environment sensors only. Microphone/camera/UDFPS are **not** blocked by this toggle (separate future toggles if wanted, clearly labelled — blocking them silently would break calls and fingerprint unlock). Test with a sensor-tester app from F-Droid (§9).

### 5.8 Other planned features (after the must-haves)

**v0.1 polish:**
- RustyOS boot animation, wallpapers, accent palette (RROs); QS/status-bar tuning (clock, battery %); extra QS tiles (performance/charging — Rust service-backed, §4.1)
- "RustyOS" About page + device info (panel/bootloader/WiFi-fw revision); Dolby/SoundBooster presets in Settings; UDFPS animation variants via overlays (keep `540|2170|114` correct)

**v0.2:**
- Battery & thermal history/charts (Rust telemetry); charging limit/thermal profiles (conservative, respecting `mercury.json`); lockscreen clock styles; per-app battery improvements if upstream gaps exist

**v0.3 / stretch:**
- Sensors sub-HAL Rust port (§4.3); Trebuchet fork if overlays prove insufficient; rebase onto newer LineageOS (decision gate, §8)

Each feature ships behind its own commit and a §9 checklist entry. No feature merges without booting on real hardware.

---

## 6. Build plan

### 6.1 Environment — Linux is mandatory

Android does not build on native Windows. Options in order of recommendation:

1. **WSL2 (Ubuntu) — start here.** Clone **inside the WSL ext4 filesystem**, never under `/mnt/c/...` (the current OneDrive path would be catastrophically slow and can corrupt checkouts). Needs ~200 GB+ free disk, 16 GB+ RAM (32 GB recommended), swap raised.
2. Dedicated Linux box / mini-PC — best long-term build speed.
3. Cloud CI (self-hosted runners) — only once the build is reproducible locally; costs add up fast for Android trees.

### 6.2 Source layout (Phase 0 gate)

```bash
repo init -u https://github.com/LineageOS/android.git -b <PINNED_BRANCH_FROM_PHASE_0>
# local manifest (.repo/local_manifests/rustyos.xml):
#   device/samsung/a73xq        -> this repo, branch rustyos-0.1
#   device/samsung/sm7325-common -> matching branch
#   kernel/samsung/sm7325          -> matching branch
#   vendor/samsung/a73xq + sm7325-common -> extracted, NOT committed
repo sync
device/samsung/a73xq/extract-files.py   # from stock A736BXXSCGZH1 dump
./setup-makefiles.py (sm7325-common equivalent)
breakfast lineage_a73xq   # becomes: brunch rustyos_a73xq after product rename decision
```

Blob extraction rules: extract from a stock dump of `A736BXXSCGZH1` (or newer stock matching the pinned branch), **never commit extracted blobs to git** — `proprietary-files.txt` is the source of truth, vendor tree is generated.

### 6.3 Product rename decision (must happen before first public OTA)

Rename `lineage_a73xq` → `rustyos_a73xq` (new `rustyos_a73xq.mk`, keep `PRODUCT_DEVICE=a73xq`, `PRODUCT_MODEL=SM-A736B`, `PRODUCT_BRAND=samsung`). Consequences to handle in the same change: `AndroidProducts.mk`, OTA assert (`TARGET_OTA_ASSERT_DEVICE := a73xq` already correct), Updater app expectations. (No GApps compatibility to preserve — §5.5/§6.4.) Do it **before** v0.1 so OTA continuity is never broken later. Keep the stock build fingerprint initially (app-compat reasons — there are no Play services to please, §5.5); revisit only with eyes open (§8).

### 6.4 Flavour decision — DECIDED: vanilla only, NO Google

Per owner requirement (§5.5): **one vanilla build, no GApps variant ever.** No Google apps/services in the image; F-Droid (§5.2), Firefox (§5.5), and Terminal (§5.3) are preinstalled instead. This also removes the earlier GApps-compatibility concern in §6.3 — app-compat limits are documented to users instead.

---

## 7. Signing, OTA, and releases

1. **Generate own keys once, back up offline, never commit:** `releasekey`, `platform`, `shared`, `media`, `networkstack` (+ `bluetooth` if required by the pinned branch). Losing `releasekey` = users can never OTA again. This is the single most irreversible step — treat it as such.
2. **Build signed:** `brunch` produces signed targets when keys are in `vendor/lineage-priv/keys` (or the pinned branch's equivalent path).
3. **OTA:** LineageOS Updater app + a static JSON manifest on GitHub Releases (or cheap static hosting): `datetime`, `filename`, `id` (SHA-256 of zip), `romtype`, `size`, `url`, `version`. Build the manifest with the Rust host tool (§4.1).
4. **Versioning:** `RustyOS 0.1` for first public build; bump per release. Tag the device tree, the manifest, and the Rust crates together (`rustyos-0.1` branch already exists for the DT).

---

## 8. Risks & open questions

| Risk / question | Mitigation in this plan |
|---|---|
| **Pinned branch ages** (security patches, upstream APIs) | Accept for v0.1; define rebase as an explicit v0.3 decision gate with a cost estimate once the fork's patch count is known |
| **Panel/assistant variants**: 4 touchscreen firmwares, multiple QDCM displays, WiFi fw revs 2–10 | Device-info page (§4.1) shows detected variant; test matrix (§9) covers majors; never hardcode one panel |
| **Play Integrity / SafetyNet** with custom signing + stock fingerprint | Expect failure on `release-keys` custom builds — document honestly, don't promise banking/GPay. No fingerprint-spoof escalation without a deliberate, separate decision |
| **Samsung specifics**: Knox warranty void on unlock, bootloader/Knox-trip irreversibility, `android-info-extra.txt` board requirements | Document in install guide; test flashing path (Odin→recovery) before any public release |
| **Fork maintenance burden** (SystemUI/Settings) | Small-patch rule (§3); overlays first, code only when overlays can't |
| **Rust in AOSP quirks**: Soong Rust support, SELinux labels for new service, `neverallow` rules | Rust host tools first (no SELinux), device daemon second, sensors port last |
| **Windows host**: OneDrive path, WSL2 performance | Clone inside WSL2 ext4 (§6.1); this repo stays the device-tree remote, edited via the Linux checkout |
| Owner: who maintains `sm7325-common`/kernel if upstream a73xq maintainer drops? | Phase 0 identifies upstream maintainer status; assume you may inherit fixes |
| **Dual-PIN ephemeral profile (§5.1) — highest technical risk**: boot-user (0) must be DE-unlocked before user switching is allowed on Android; credential→user mapping touches Gatekeeper-tied `LockSettingsService` | Dedicated **spike in Phase 2 with a go/no-go gate** before committing to the design; fallback = Private-Space-style managed profile (weaker wipe, documented). Ephemeral = PIN-only, no biometrics |
| **No plausible deniability**: main profile stays on flash (encrypted); two-PIN code is public; user deletion ≠ secure erase on UFS | Documented honestly in user docs (§5.1) — do not market as anti-forensic invisibility |
| **Rust HTTP/STT/TTS on Android**: AOSP-vendored crates for a TLS HTTP client + streaming are limited; sherpa-onnx/Whisper models are large (100 MBs) | Phase 2 spike for the Rust client (rustls-based); models are user-downloaded on demand, per-user storage, never in the ROM image; fallback = Kotlin networking calling Rust for parsing/streaming only |
| **AI API keys** (§5.6): prompts/keys leak to the chosen provider by design; key theft if stored carelessly | Per-user Android Keystore only; never in persistent allowlist by default; setup wizard states costs/privacy; kill switch stops everything |
| **No-Google app compat** (§5.5): many apps require Play services and will fail/crash | Intended trade-off, stated on the download page; Firefox/F-Droid/Terminal are the supported defaults; microG explicitly not bundled |

**Open questions for the owner (answer in Phase 0):**
1. Exact pinned LineageOS branch + matching `sm7325-common`/kernel/vendor commits?
2. ~~Vanilla vs GApps~~ — **decided: vanilla only, NO Google (§5.5/§6.4)**
3. Public release channel: GitHub Releases only, or also a small static OTA host?
4. OneDaily-driver device, or test device available for bricking-risk phases?
5. Dual-PIN spike result (§5.1/§8): ephemeral secondary user viable on the pinned branch, or Private-Space fallback?
6. Assistant defaults (§5.6): sherpa-onnx Whisper+Piper vs Vosk+RHVoice — decide after the Phase 2 size/quality test?

---

## 9. Testing checklist (per release, real SM-A736B)

- [ ] Clean flash + dirty OTA flash both boot; SetupWizard completes
- [ ] Display: brightness, all QDCM panels, auto-brightness, 120 Hz modes
- [ ] Touch: all panel firmwares present; touchscreen in recovery
- [ ] UDFPS enroll + unlock (screen on/off), FP haptics position (1020 px)
- [ ] Camera: rear modes incl. ultrawide/macro, selfie, video; CamX blobs untouched
- [ ] Audio: earpiece/speaker (CS35L40 + Dolby + SoundBooster), USB-C audio, calls
- [ ] WiFi (incl. hotspot SSID overlay), BT audio, NFC payments/read
- [ ] Sensors: grip (earpiece blanking), SSC hub sensors, rotation, ALS
- [ ] Telephony: SIM, data, VoLTE calls — on your carrier
- [ ] Thermal/charging profiles don't exceed `mercury.json` limits; sustained-load test
- [ ] Rust service: starts, restarts after kill, Settings page degrades gracefully without it
- [ ] SELinux enforcing; `dmesg`/logcat audit for `avc: denied` regressions
- [ ] **Dual-PIN (§5.1):** main PIN → normal profile + UDFPS works; ephemeral PIN → clean profile (no main apps' data/files visible); install an app + create files in ephemeral → switch back/reboot → profile gone, next ephemeral entry clean; persistent allowlist (theme/wallpaper) applied, API keys **not** carried unless opted in; wrong-PIN lockouts are per-credential; fingerprint does not unlock ephemeral
- [ ] **F-Droid (§5.2):** installed, repos browsable, install/update a test app, signature survives OTA
- [ ] **Terminal (§5.3):** launches, shell works, no default root, toggle hides it
- [ ] **Themes (§5.4):** apply each pack + a Theme-Creator theme; reset-to-stock works; deliberately broken theme parameters are rejected (no bootloop); theme survives reboot and carries into ephemeral profile
- [ ] **No Google (§5.5):** no Play Store/Gmail/Chrome/GMS anywhere in image or defaults; Firefox is default browser with telemetry off; captive-portal check contains no Google endpoint
- [ ] **Assistant (§5.6):** setup with a test OpenRouter/OpenAI-compatible key; streamed reply; offline STT transcript + offline TTS readback with airplane-mode network check for the voice path; tool action asks confirmation; **kill switch**: service stopped, mic revoked, tile/assist gone, no network calls afterwards; ephemeral profile wipes keys + chat + models
- [ ] **Sensors off (§5.7):** QS toggle on → sensor-tester app (F-Droid) shows no accel/gyro/light/magnetometer events, screen doesn't auto-rotate; toggle off → events resume; state persists across reboot; calls/camera/fingerprint still work with it on

---

## 10. Phased roadmap

| Phase | Deliverable | Gate to next phase |
|---|---|---|
| **0 — Verify & boot stock** | Identify pinned branch; full Linux/WSL2 sync; extract blobs from `A736BXXSCGZH1`; build **unmodified** LineageOS for a73xq; boot on device; run §9 checklist | Device boots stock LineageOS from this tree |
| **1 — Vanilla RustyOS skin (0.1-alpha)** | Product rename to `rustyos_a73xq`; bootanimation/wallpapers/accent RROs; QS/status-bar tuning; About/device-info page; **preinstall F-Droid + Firefox + Terminal (§5.2/§5.3/§5.5)**; **sensors-off QS tile + SensorService gate (§5.7)**; curated theme packs (§5.4 base) | Clean boot, §9 green incl. no-Google + sensors-off items |
| **2 — Rust core + spikes (0.1-alpha)** | `rustyos-host-tools`; `rustyos_service` v1; **dual-PIN ephemeral spike (§5.1) with go/no-go gate** + persistent-allowlist applier; **assistant backend spike** (Rust HTTP streaming + sherpa-onnx STT/TTS feasibility/size) | Service kill/restart + SELinux clean; spike outcomes recorded in §8 (design chosen for §5.1/§5.6) |
| **3 — Signed OTA (alpha testers)** | Own keys generated + backed up; signed builds; Updater + OTA JSON live; install/upgrade guide incl. Knox warning | Dirty OTA from alpha works on a second clean device/wipe |
| **4 — Must-have completion (0.2 → public 1.0 candidate)** | Dual-PIN ephemeral profile shipped; **RustyAssistant app** (providers, offline voice, kill switch); **Theme Creator app** (Rust generator, runtime RRO, safe reset); battery/thermal history + charging profiles (Rust telemetry); Dolby presets UI; lockscreen/QS polish | **All 7 must-haves (§5) pass their §9 checklist items** |
| **5 — Optional hardening** | Sensors sub-HAL Rust port **or** launcher fork **or** rebase decision — pick ONE based on patch-count cost | Explicit go/no-go review |

**Definition of done for public release:** signed build, working OTA upgrade from the previous build, **all §5 must-haves implemented**, full §9 checklist green on a real SM-A736B, keys backed up offline, install guide published with the Knox/bootloader warnings and the honest §5.1/§5.5/§5.6 limitations.

---

## 11. Suggested repo additions (when implementation starts, switch to Build agent)

```
device/samsung/a73xq/            # this repo — DT changes only
  rustyos_a73xq.mk               # renamed product (Phase 1)
  resource-overlay/…             # extended RROs (RustyOS theme)
vendor/rustyos/
  rustyos_service/               # Rust daemon (device info, profiles, ephemeral applier) + init rc + SELinux
  rustyos_telemetry/             # Rust lib (JNI/Binder)
  prebuilt/                      # F-Droid (+priv ext), Firefox, Terminal fallback APKs — pinned signatures (§5.2/§5.3/§5.5)
tools/rustyos-host-tools/        # Rust CLI: blob check, OTA manifest, release notes
packages/apps/RustySettings/     # settings fragments (Kotlin UI, Rust backend): profiles/PINs, sensors-off, assistant setup
packages/apps/RustyAssistant/    # AI assistant UI (Kotlin) over the Rust backend (§5.6)
packages/apps/ThemeCreator/      # theme creator (Kotlin UI, Rust generator) (§5.4)
# forked-system patches live in their own repos (small, RustyOS:-prefixed commits):
#   frameworks/base  LockSettingsService/Keyguard dual-PIN, UserManager ephemeral user
#   system/core      SensorService sensors-off gate
#   packages/SystemUI, packages/apps/Settings  QS tiles, profile/assistant/theme pages
```

*End of plan. Implementation begins only after switching out of Plan mode — Phase 0 first.*
