# RustyOS — Custom LineageOS ROM for Samsung Galaxy A73 5G (SM-A736B / a73xq)

**Status:** Plan (not yet implemented)
**Target device:** SM-A736B, codename `a73xq`, board `lahaina` (SM7325 / Snapdragon 778G), 1080×2400, 450 dpi
**Decisions locked in:** Rust for custom components only · base pinned to current device tree · overlays + forked SystemUI/Settings for UI · Linux/WSL2 build with signed OTA releases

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
├──────────────────────────────────────────────────────────────┤
│  Forked apps (minimal, cherry-pick-friendly patches)          │
│  SystemUI · Settings · Trebuchet (Launcher)                   │
├──────────────────────────────────────────────────────────────┤
│  Rust components (Soong rust_library/rust_binary, AIDL/JNI)   │
│  rustyos_service · telemetry lib · host release tools         │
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

## 5. Custom features catalog (gated by phase)

**v0.1 MVP** — branding + polish, low risk:
- RustyOS boot animation, wallpapers, accent palette, icon shapes (RRO themes, on top of existing `resource-overlay/`)
- QS panel / status bar tuning beyond current alignment (clock, battery %, traffic indicator if cheap)
- Extra QS tiles: performance profile, charging info (Rust service-backed)
- "RustyOS" About page + device info (panel/bootloader/WiFi-fw revision — genuinely useful for a73xq variant support)
- Dolby / SoundBooster presets exposed in Settings (blobs already present)
- UDFPS animation variants via overlay dims (sensor location `540|2170|114` must stay correct)

**v0.2** — Settings/SystemUI fork features:
- Battery & thermal history/charts (Rust telemetry)
- Charging limit / thermal profile controls (with conservative defaults; respecting `mercury.json` thermal config)
- Lockscreen clock styles, QS row customization
- Per-app battery usage improvements if upstream gaps exist

**v0.3 / stretch:**
- Custom launcher identity (Trebuchet fork) — only if overlays+SystemUI fork prove insufficient
- Sensors sub-HAL Rust port (§4.3)
- Rebase onto newer LineageOS branch (decision gate, §8)

Each feature ships behind its own commit and a device test checklist entry (§7). No feature merges without booting on real hardware.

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

Rename `lineage_a73xq` → `rustyos_a73xq` (new `rustyos_a73xq.mk`, keep `PRODUCT_DEVICE=a73xq`, `PRODUCT_MODEL=SM-A736B`, `PRODUCT_BRAND=samsung`). Consequences to handle in the same change: `AndroidProducts.mk`, OTA assert (`TARGET_OTA_ASSERT_DEVICE := a73xq` already correct), Updater app expectations, and any GApps package compatibility. Do it **before** v0.1 so OTA continuity is never broken later. Keep the stock build fingerprint initially (play-service/compat reasons); revisit only with eyes open (§8).

### 6.4 Flavour decision (Phase 0, recommendation)

Ship **vanilla first** (no bundled GApps; smallest image, cleanest signing story), add a GApps-included build variant only after v0.1 boots and OTAs work. Record the decision; don't build both until one is proven.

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

**Open questions for the owner (answer in Phase 0):**
1. Exact pinned LineageOS branch + matching `sm7325-common`/kernel/vendor commits?
2. Vanilla-only v0.1, or GApps variant from day one? (recommendation: vanilla)
3. Public release channel: GitHub Releases only, or also a small static OTA host?
4. OneDaily-driver device, or test device available for bricking-risk phases?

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

---

## 10. Phased roadmap

| Phase | Deliverable | Gate to next phase |
|---|---|---|
| **0 — Verify & boot stock** | Identify pinned branch; full Linux/WSL2 sync; extract blobs from `A736BXXSCGZH1`; build **unmodified** LineageOS for a73xq; boot on device; run §9 checklist | Device boots stock LineageOS from this tree |
| **1 — RustyOS skin (0.1-alpha)** | Product rename to `rustyos_a73xq`; bootanimation/wallpapers/accent RROs; QS/status-bar overlay tuning; About/device-info page (Kotlin first) | Clean boot, §9 green |
| **2 — First Rust (0.1)** | `rustyos-host-tools` (blob checker + OTA manifest gen); `rustyos_service` v1 (device info + profile backend); Settings page wired via JNI/Binder with graceful degradation | Service kill/restart test passes; SELinux clean |
| **3 — Signed OTA (0.1 public)** | Own keys generated + backed up; signed builds; Updater + OTA JSON live; install/upgrade guide incl. Knox warning | Dirty OTA from alpha works on a second clean device/wipe |
| **4 — Fork features (0.2)** | Battery/thermal history (Rust telemetry); charging/thermal profiles; Dolby presets UI; lockscreeen/QS polish | Each feature behind own commit + checklist entry |
| **5 — Optional hardening** | Sensors sub-HAL Rust port **or** launcher fork **or** rebase decision — pick ONE based on patch-count cost | Explicit go/no-go review |

**Definition of done for v0.1 public:** signed build, working OTA upgrade from the previous build, §9 checklist green on a real SM-A736B, keys backed up offline, install guide published with the Knox/bootloader warnings.

---

## 11. Suggested repo additions (when implementation starts, switch to Build agent)

```
device/samsung/a73xq/            # this repo — DT changes only
  rustyos_a73xq.mk               # renamed product (Phase 1)
  resource-overlay/…             # extended RROs (RustyOS theme)
vendor/rustyos/
  rustyos_service/               # Rust daemon + init rc + SELinux
  rustyos_telemetry/             # Rust lib (JNI/Binder)
tools/rustyos-host-tools/        # Rust CLI: blob check, OTA manifest, release notes
packages/apps/RustySettings/     # settings fragments (Kotlin UI, Rust backend)
```

*End of plan. Implementation begins only after switching out of Plan mode — Phase 0 first.*
