# 04 — Cache, Saved-Data, and Driver-State Tests

> 中文：[中文版](../zh/case-study/04-cache-and-saved-tests.md)

## 1. NVIDIA shader cache (`.nvph`)

### Procedure

- Closed the application.
- Backed up the NVIDIA shader cache.
- Moved **32 of 41** `.nvph` files out of the cache directory (approximately 600 MB).
- Relaunched with the same Aftermath capture flags.
- Monitored GPU memory, utilization, temperature, clocks, power, and Windows display-driver reset events.

### Result

The application crashed again at **167 seconds** with the same signature:

- `CrashType=GPUCrash`
- same `PCallStackHash`
- `compute_01`
- `Shader hash=N/A`
- `Device state=Hung`
- `Engine reset=true`
- no `.nvdbg`

### Monitoring

| Metric | Peak / value |
|---|---|
| VRAM | 2,958 MiB / 6,144 MiB (~48%) |
| Temperature | 54.2 °C |
| Core clock | 1,995 MHz |
| Memory clock | 7,200 MHz (constant) |
| Power | 115.3 W |
| GPU utilization before reset | 89%, then 0% |

**Conclusion:** the NVIDIA shader cache is not the root cause. VRAM exhaustion and overheating are also unsupported: the card was at roughly half of its VRAM and well below a thermal limit when the device hung.

## 2. Application saved data / PSO cache

### Procedure

- Backed up the entire saved-data directory: **220 files, approximately 133 MB**.
- Reset it to a clean state.
- Launched with default settings, No AA, 1920×1080, same capture flags.

### Result

The application crashed at **134 seconds** with the same signature. The only visible difference was the breadcrumb count:

- 490 markers;
- 93 completed, 397 unfinished;
- last completed marker: `Dispatch`.

### Monitoring

| Metric | Peak / value |
|---|---|
| VRAM | 3,234 MiB / 6,144 MiB (~53%) |
| Temperature | 51.7 °C |
| Core clock | 2,010 MHz |
| Power | 135.2 W |

**Conclusion:** user configuration, PSO cache, and saved data are not the root cause.

## 3. Clean driver install — temporary change, not a fix

After a clean install of the same driver version and a reboot, the application ran without a crash for:

- **30.3 minutes** in session 1;
- **32.3 minutes** in session 2.

NVIDIA App was not running at the start of session 1. It was started during session 2, with five NVIDIA App processes and five overlay processes present but the overlay window closed. The session remained stable for about 19 minutes after NVIDIA App started.

This initially looked like a fix. It was not. Later sessions returned to the same crash at:

```text
104 s, 109 s, 100–132 s
```

with the identical `compute_01` / `[NVIDIA Internal]` signature.

**Conclusion:** a clean driver install changes the timing or probability of the crash, but does not remove the underlying path. It cannot be reported as a permanent fix.

## 4. NVIDIA App / overlay / debugger isolation

One run was performed with:

- NVIDIA App processes: **0**
- NVIDIA overlay processes: **0**
- Nsight processes: **0**

The application still crashed at **109 seconds**, again with `compute_01`, `[NVIDIA Internal]`, `Device state=Hung`, and no page fault.

**Conclusion:** NVIDIA App, the overlay host, and Nsight are not necessary conditions. They may affect timing, but they do not create the crash.

## 5. Power and display settings

Two low-risk driver/display variables were checked:

- NVIDIA power management mode set to "prefer maximum performance": **18.6 minutes** without a crash, no display-driver reset event.
- Display mode 1680×1050@60: stable.
- Display mode 1920×1080@120: stable.

These results do not prove a fix. They only show that neither setting alone is sufficient to reproduce the hang.

## Summary of exclusions

The following are not sufficient, by themselves, to explain the crash:

- NVIDIA `.nvph` shader cache;
- application saved data and PSO cache;
- VRAM exhaustion;
- GPU overheating;
- DLSS / FSR / TSR / TAA / FXAA / XeSS 2 / No AA selection;
- NVIDIA App background processes;
- overlay window state;
- power management mode;
- display mode, GPU scaling, and custom resolution.

The remaining high-value directions are the internal compute shader, the synchronization pattern inside it, and any NVIDIA library that remains active across all of the above configurations.
