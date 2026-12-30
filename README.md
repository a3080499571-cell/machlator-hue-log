# Hue on Machlator 0.6.62 (563) — full run log

Game: **Hue** (Steam appid 383270), `Hue.app` — binary is `i386 + x86_64` (universal,
no arm64 slice), so it runs through the translator.
Phone: vivo V2408A — Snapdragon 8 Elite (SM8750), Adreno 830, Android 17 (SDK 37), 8 cores
(0–5 @ 3.53 GHz, 6–7 @ 4.32 GHz), 11121 MiB RAM.
Machlator: **0.6.62 (563)**, Intel games switch on.
Run: 2026-12-30 20:42:44 → 20:46:26 (3 m 42 s), ended with `ExitToShell: the program ends itself`.

The full log is `machlator_20261230_204244.log` (659 KB, 2914 lines), the same file
Machlator writes into `Games/Hue/logs/`.

## Summary

- Runs: 60 fps at first, then **105–114 fps** at 1080p (Present frames show 92–121).
- **GPU 12–32 % busy; GPU gaps 70–89 % of the time.** No `waitUntilCompleted` stalls
  (0 × 0.0 ms). Frame timer: frames begin late, on average ~10 ms.
  So the remaining limit is on the CPU (translated) side, not the GPU.
- **Mouse input not wired**: `[W/MLR_OBJC] Unimplemented ObjC selector:
  -[PlayerWindowView mouseMoved:]`, `mouseDown:`, `mouseUp:` (10 warnings).
- 27 weak GL imports unresolved (`glBufferStorage`, `glDispatchCompute`,
  `glMemoryBarrier`, `glTexStorage2DMultisample`, `glObjectLabel`, ...).
- Driver self-test: `OpBitcast u64 -> uvec2 is WRONG on this driver` (Adreno).
- One audio warning: `AudioObjectGetPropertyData 'fsz#' ... property not implemented`.
- No `[E/` lines.
