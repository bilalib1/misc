# Android Virtual Camera — RTSP/FFmpeg feed into Zoom (SM-P620)

Make a Samsung Galaxy Tab S6 Lite (2024, SM-P620) present a **custom video feed** (RTSP streams / arbitrary FFmpeg sources) to any app — especially **Zoom** — as if it were the real camera, adding **<50 ms** over the stream's own latency. Approach: root the tablet, inject frames at the Android framework level via a patched LSPosed vcam module fed by a low-latency FFmpeg pipeline. This plan is the cold-resume contract for that work.

---

## 1. How To Use This Template

**Repo layout:** `~/code` holds all repos, one directory per repo (this template lives in `~/code/misc`). Plans reference paths relative to their own repo root.

Fork into `plans/YYYY-MM-DD-<slug>.md`, one per task. All section headers stay in every fork. **Copy §1–§3 verbatim — they are project-independent working agreements; rewrite the title, intro paragraph, and §4 onward for the specific project**, replacing each italic meta-description with real content.

1. How To Use This Template
2. Maintain This Plan
3. Preferences
4. Context & Problem Statement
5. Execution Steps
6. Out of Scope / Non-Goals
7. Architecture
8. Database Schema — *optional*
9. Implementation Details
10. Data Snippets — *if relevant*
11. Open Questions / Decisions Needed
12. Test Plan / Acceptance Criteria
13. References / Links
14. File List
15. Long Jobs / Backfill — *optional*
16. Rollback Plan — *optional*
17. Postmortems — *default `not applicable`*
18. Project History — **last**

**500 lines max.** Cut prose first when tight.

---

## 2. Maintain This Plan

- **This is a living document — maintain it constantly.** The moment anything changes, update this file: new info, a decision, a course change, an experiment result, a postmortem, a new constraint, a status change. It is a living human↔agent contract — curate context here so we can clear the conversation and resume cold from this file alone.
- **Own the plan.** Update + commit + push *in the same turn* at checkpoints.
- Keep: decisions + *why*, paths, commands, thresholds, acceptance, rollback, next steps.
- Drop: diary text, dead alternatives, "we tried X" narration, excessive reasoning.
- One status table (Execution Steps). Move rows `not started` -> `started (status)` -> `completed`.
- Project History is append-only. Keep the File List current.

---

## 3. Preferences / Best Practices

- **Be autonomous.** Decide and execute; ask when blocked, genuinely ambiguous, or before destructive/irreversible actions.
- **Think before coding.** State assumptions explicitly. Push back against the human when warranted. If multiple interpretations exist, present them — don't pick silently. Surface simpler approaches and tradeoffs.
- **Simplicity first.** Minimum code that solves the problem, nothing speculative — no unrequested features, no abstractions for single-use code, no configurability or error handling for impossible scenarios. If 200 lines could be 50, rewrite. (Boundaries live in §6.)
- **Surgical changes.** Every changed line traces to the request. Refactor when it unblocks the task (duplicated/convoluted code in your path, or to isolate code for a test) — never speculative cleanup of code you're just passing through.
- **Goal-driven execution.** Turn each task into a verifiable goal ("add validation" → "write tests for invalid inputs, then make them pass"). State a brief plan with a *verify* check per step and loop until verified.
- **Read before write.** Verify with data before mutating shared state.
- **Evidence first:** problem, observations, decision, implementation.
- **TDD by default:** cheapest failing test, minimum fix, refactor.
- Plain words. Small steps. Reversible beats clever.
- **Be succinct always.** Both in this doc and in conversation, prefer bullets, numbered lists, and diagrams over paragraphs. Avoid jargon/vocab words.
- **Use git cleverly, especially for debugging.**
  - Commit often, by filename (never `git add .`); keep commits atomic — one logical change each — with grep-searchable titles and descriptions.
  - *Develop with history:* `git log`/`blame` to recover intent, `git diff/show` to ground edits, `bisect` to find the breaking commit, `reflog` to recover lost state.
  - *As useful:* branch/tag a known-good state before risky work; worktrees to explore approaches in parallel.
- **Guard your context.** It degrades as it fills, so spend it deliberately. Reach for `grep -C`/`find`/`sed/tail/head` to pull only the lines you need instead of reading large files or docs whole; delegate big searches to subagents.
- Write python scripts to do tasks we may want to repeat rather than running strings of adhoc commands.
- Delegate all long-running tasks to subagents so as to keep main chat unblocked.

---

> **▲ Copy §1–§3 above verbatim on fork. ▼ Write everything below fresh for this project.**

## 4. Context & Problem Statement

**Goal.** All camera-consuming apps on the tablet — priority **Zoom** — should receive a custom video feed (one or more **RTSP** streams, or any FFmpeg source) instead of the physical sensor, with **≤50 ms added latency** over the stream's inherent network+decode delay.

**Device.** Samsung Galaxy Tab S6 Lite 2024, **SM-P620**, `gta4xlswifi`, Wi-Fi only, Canada (CSC **XAC**). SoC **Exynos 1280** (`s5e8825`/`universal8825`), Mali GPU. Serial `R52Y7030CZE`. Shipped Android 15; **now on Android 16** (`P620XXUBCZE8`, One UI 8) after our flash. HW video decoders present: `c2.exynos.h264.decoder`, `c2.exynos.hevc.decoder` (needed for low-latency RTSP decode).

**Prior attempt.** User ran stock LSPosed vcam before — worked in WhatsApp, **failed in Zoom**, and latency was too high. Root cause of both is understood (see §9) and fixable.

**"Done" =** Zoom (and other apps) show the RTSP feed as the camera, correctly formatted (no green/skew/black), stable, ≤50 ms added latency.

**Hard constraints.**
- ≤50 ms added by the spoof layer (injection is a memcpy; real latency is RTSP+decode, tuned in FFmpeg).
- Must satisfy Zoom's Camera2 capture path (format/stride/resolution/rotation), not just Camera1.

**Key facts / decisions.**
- Bootloader **unlockable** (Exynos + Wi-Fi + non-US-carrier). Unlock **trips Knox permanently + wipes**; user approved — tablet is dedicated/disposable.
- Root path chosen over custom-HAL/LineageOS/AOSP/virtualization (see §6).
- Firmware auth (FUS) changed in 2025/26: `samfirm.js` and python `samloader` both broken. **`samloader-rs` (topjohnwu)** works for download **and** flash.

---

## 5. Execution Steps

| # | Task | Status |
| - | ---- | ------ |
| 1 | Get ADB access (USB + wireless `10.0.0.29:5555`) | completed |
| 2 | Confirm bootloader unlockable (`sys.oem_unlock_allowed=1`) | completed |
| 3 | Download+decrypt firmware `P620XXUBCZE8` (samloader-rs) | completed |
| 4 | Unlock bootloader (Knox tripped, wiped, `verifiedbootstate=orange`) | completed |
| 5 | Magisk-patch stock `boot.img` → `new-boot.img` (Magisk v30.7 CLI) | completed |
| 6 | Flash full stock Android 16 (BL+AP+HOME_CSC) — boots clean | completed |
| 7 | **Commit patched boot → get root** | started — flashing `AP_patched_full.tar` (BL + patched AP + HOME_CSC); see §11 for the samloader single-partition finalization bug |
| 8 | Install LSPosed (needs Zygisk/Magisk) + fork vcam module | not started |
| 9 | Low-latency FFmpeg→shared-memory frame pipeline | not started |
| 10 | Patch vcam for Zoom Camera2/ImageReader path | not started |
| 11 | E2E: RTSP → Zoom, verify ≤50 ms added latency | not started |

---

## 6. Out of Scope / Non-Goals

- **v4l2loopback** — Android apps use Camera2→cameraserver→HAL, never `/dev/video*`. Dead end.
- **Custom camera HAL + LineageOS / AOSP build** — must replicate Exynos vendor blobs; fragile, huge, poor Samsung-tablet ROM support. Only if the LSPosed path is truly blocked.
- **Android-in-Android virtualization (VMOS/VirtualApp)** — Zoom detects sandboxes; nested render blows the latency budget.
- **USB-UVC hardware bridge (Pi as webcam)** — kept only as no-root fallback; Zoom's external-camera support on Android is device-flaky.
- **Preserving Knox / warranty** — already tripped by design.

---

## 7. Architecture

```
   RTSP source(s)
        │  ffmpeg: -rtsp_transport tcp
        │  -fflags nobuffer -flags low_delay
        │  HW decode (MediaCodec/exynos)
        ▼
   ┌──────────────────────┐
   │ FFmpeg pipeline      │  outputs pre-formatted
   │ (native, HW)         │  NV21/YUV420 @ negotiated WxH
   └──────────┬───────────┘
              │ latest-frame-wins
              │ (ashmem/memfd or local socket)
              ▼
   ┌──────────────────────┐   hooks inside Zoom's
   │ LSPosed vcam module  │   own process (Zygisk)
   │ (patched)            │   memcpy → app buffer
   └──────────┬───────────┘   honor stride/rotation/ts
              │
              ▼
        ┌───────────┐
        │   Zoom    │  sees a normal camera
        └───────────┘

  Root/flash chain (one-time, host = macOS):
  samloader-rs download → Magisk boot_patch (on device)
    → samloader-rs flash (BL+AP[patched]+HOME_CSC)
```

Injection cost ≈ one memcpy + ≤1 frame age. All real latency lives in FFmpeg RTSP+decode, which we control. HW Exynos H.264/HEVC decoders keep decode cheap.

---

## 8. Databases and Schemas

Not applicable — no persistent DB. State is the shared-memory frame buffer (latest-frame-wins, triple-buffered) between FFmpeg and the hook.

---

## 9. Implementation Details

**Rooting the SM-P620 (host = macOS, tool = `samloader-rs` at `tabspoof/tools/samloader`)**
1. Enable Dev Options → OEM Unlocking → `sys.oem_unlock_allowed=1`.
2. `adb reboot download`; hardware button-combo (Power off → Vol-Up+Vol-Down + USB) reaches the **warning screen** where **long-press Vol-Up** triggers the bootloader-unlock prompt (`adb reboot download` alone skips it). Confirm → wipe + Knox + `orange`.
3. Extract stock `boot.img.lz4` from AP, `lz4 -d` → `boot.img`.
4. On device: `adb install Magisk-v30.7.apk`; unzip its `lib/arm64-v8a/*.so` + `assets/boot_patch.sh`; rename `libmagiskboot.so`→`magiskboot` etc.; `KEEPVERITY=true KEEPFORCEENCRYPT=true PATCHVBMETAFLAG=false sh boot_patch.sh /data/local/tmp/boot.img` → `new-boot.img`. (The "Failed to patch" line is normal — not all kernel patterns apply.)
5. Recompress patched boot: `lz4 -f --content-size new-boot.img boot.img.lz4` (Samsung uses standard lz4 **frame** `04 22 4D 18`).
6. **Flash (the working recipe):** device on a **fresh** download session from `adb reboot download`, then `samloader flash --no-reboot --skip-md5 -b BL... -a AP_patched_full.tar -s HOME_CSC...`. `AP_patched_full.tar` = the stock AP with only `boot.img.lz4` swapped for the patched one (built by `repack_ap.py`, streaming). Then force-reboot (Power+Vol-Down).

**vcam latency fix (source `tabspoof/src/android_virtual_cam`)**
1. Stock module's frame source = `MediaExtractor` reading `virtual.mp4` from disk in a loop, decoded via `MediaCodec` to the preview surface (`VideoToFrames.java`). This disk-loop + Java colorspace conversion is the latency/jank, **not** the hook.
2. Replace the source: FFmpeg pulls RTSP, emits Annex-B H.264 over `tcp://127.0.0.1:<port>`; the module's `MediaCodec` decodes from that socket instead of the file. Keep HW decode, delete the disk loop.
3. Lower-latency option: FFmpeg emits raw NV21/YUV420 at the exact negotiated resolution to shared memory; hook does a pure memcpy into the output buffer. Latest-frame-wins triple buffer so the hook never blocks.

**vcam Zoom fix**
1. Stock module has `ImageReader.newInstance` hook + correct `YUV_420_888` plane handling (`rowStride`/`pixelStride` in `getDataFromImage`) but tuned for **still capture**, not Zoom's **repeating video-stream ImageReader**.
2. Diagnose at runtime: logcat + a logging hook to capture the exact format/resolution/stride/surface Zoom's Camera2 session requests.
3. Fill that path honoring `rowStride`/`pixelStride`, the negotiated resolution from `StreamConfigurationMap`, correct rotation metadata, and honest frame timestamps.

---

## 10. Data Snippets

Device fingerprint (post-flash):
```
samsung/gta4xlswifixx/gta4xlswifi:16/BP4A.251205.006/P620XXUBCZE8:user/release-keys
```
Firmware version string (samloader `checkupdate`):
```
P620XXUBCZE8/P620OXMBCZE8/P620XXUBCZE8/P620XXUBCZE8
```
AP boot image (target of Magisk patch): single `boot.img` (HEADER_VER 4, RAMDISK lz4_legacy) — **no** separate `init_boot`; boot partition = `/dev/block/sda14` (non-A/B).

---

## 11. Open Questions / Decisions Needed

- **[BLOCKER, in progress] samloader-rs finalization bug.** Single-partition boot flash fails `end session packet`; multi-partition subset deterministically fails `end file transfer sequence` on **VENDOR_BOOT** (BOOT+DTBO always succeed). Errored sessions **roll back all writes** (Samsung commits on clean session-end) → patched boot never stuck → still stock boot, no root. **Fix underway:** flash the *full* `BL+AP(patched)+HOME_CSC` combo (the shape that once ended cleanly). Needs a fresh `adb reboot download` session each attempt.
- **Does Magisk activate on first patched boot?** Not yet verifiable — we've never successfully committed the patched boot. Check `su`, `/data/adb/magisk`, magiskd after a clean flash.
- **Zoom's exact Camera2 capture path** — determine empirically via logcat once rooted + LSPosed installed.
- Fresh flash session only comes from `adb reboot download` (cold entry). `samloader reboot-download` re-entry is **not** handshake-able for a full flash.

---

## 12. Test Plan / Acceptance Criteria / Repro Steps

### A. E2E / Human Test Plan
```bash
# 1. Root confirmed
adb shell 'su -c id'            # -> uid=0(root)
adb shell 'ls /data/adb/magisk' # -> magisk files present
# 2. (later) RTSP into Zoom: start ffmpeg pipeline, open Zoom camera preview,
#    confirm the stream shows, upright, no green/skew.
# 3. Latency: timestamp overlay in source vs on-screen in Zoom; added delay <50ms.
```

### B. Acceptance Criteria
- `su` returns root; Magisk app shows "Installed", core active.
- Zoom camera preview shows the RTSP feed, correct orientation/format, no black/green.
- Added latency (spoof layer over raw stream) < 50 ms.
- Survives reboot; works for ≥1 additional app (e.g. WhatsApp) to confirm generality.

### C. Automated Tests
- Not applicable yet (device bring-up). Later: a host-side script that diffs source vs captured frame checksums and measures frame-age.

---

## 13. References / Links

- samloader-rs (download + flash, current FUS auth): https://github.com/topjohnwu/samloader-rs — release `2.0.0`, macos-universal.
- Magisk v30.7: https://github.com/topjohnwu/Magisk
- vcam source: https://github.com/w2016561536/android_virtual_cam ; module repo https://github.com/Xposed-Modules-Repo/com.example.vcam ; fork https://github.com/Cross2pro/android_VCAM-Revise
- XDA unlock/root Tab S6 Lite: https://xdaforums.com/t/howto-unlock-and-root-the-galaxy-tab-s6-lite.4132289/
- LSPosed / Zygisk: requires Magisk v24+.

---

## 14. File List

- `~/code/tabspoof/tools/samloader` — samloader-rs binary (download+flash+detect+reboot-download).
- `~/code/tabspoof/firmware/` — `SM-P620_..._fac.zip` (encrypted-then-decrypted stock), `extracted/` (BL/AP/HOME_CSC/CSC tar.md5).
- `~/code/tabspoof/firmware/extracted/boot.img` — stock boot; `new-boot.img` — Magisk-patched; `boot_patched.img.lz4` — recompressed patched.
- `~/code/tabspoof/firmware/extracted/AP_patched_full.tar` — stock AP with patched boot swapped in (flash target for step 7).
- `/tmp/repack_ap.py` — streaming AP repack (swap `boot.img.lz4`).
- `~/code/tabspoof/apks/Magisk-v30.7.apk` — root manager + boot_patch source.
- `~/code/tabspoof/src/android_virtual_cam` — stock vcam source (to fork/patch).
- `~/code/tabspoof/src/android_VCAM-Revise` — updated vcam fork.
- `~/code/tabspoof/flash-*.log` — flash session logs.

---

## 15. Long Jobs / Backfill

- Firmware download ~6.7 GB (done). Full flash ~8 GB over USB, ~15–20 min — keep USB connected; a mid-flash disconnect is the one hard-brick risk.

---

## 16. Rollback Plan

- Device is disposable, but recoverable: re-flash full stock `BL+AP+CP?+CSC` (CSC = full wipe) with samloader-rs to return to clean stock Android 16. No CP (Wi-Fi only). A bad boot/vendor_boot is fixed by re-flashing; download mode is always reachable via the button combo.

---

## 17. Postmortems

Candidate: the samloader-rs single-partition finalization bug cost many failed flash attempts + repeated device wipes/setups (high churn). Write up in `postmortems/` once step 7 lands, with the working recipe as the guardrail.

---

## 18. Project History

- **2026-07-02** — Bring-up: ADB + wireless; bootloader unlocked (Knox tripped); firmware `P620XXUBCZE8` pulled via samloader-rs; Magisk-patched boot built; full stock Android 16 flashed and booting. Root not yet committed — blocked on samloader single-partition finalization bug; fix (full patched-AP flash) in progress.
