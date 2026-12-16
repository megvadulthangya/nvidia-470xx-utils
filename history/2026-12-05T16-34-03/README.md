# Harvest Index — 2026-12-05 16:34:03 

## TL;DR

- **State:** ❗1 failed · 🔍0 suspicious · ⚠0 warnings · ✅9 clean · 🚫0 not-built
- **Action needed:** none — no actionable cross-build warnings
- **Since last run (`2026-12-05T15-11-16`):** ✅0 resolved · 🆕0 new · 🔀9 status changes

## 📊 Changes since 2026-12-05T15-11-16

### ✅ Resolved signatures (0)

_None._

### 🆕 New signatures (0)

_None._

### 🔀 Status changes (9)

- `470xx/normal/linux61-nvidia-470xx`: ❗ failed → ✅ clean
- `470xx/normal/linux612-nvidia-470xx`: ❗ failed → ✅ clean
- `470xx/normal/linux618-nvidia-470xx`: ❗ failed → ✅ clean
- `470xx/normal/linux66-nvidia-470xx`: ❗ failed → ✅ clean
- `470xx/normal/linux73-nvidia-470xx`: ❗ failed → ✅ clean
- `470xx/normal/linux74-nvidia-470xx`: ❗ failed → ✅ clean
- `470xx/rt/linux61-rt-nvidia-470xx`: ❗ failed → ✅ clean
- `470xx/rt/linux612-rt-nvidia-470xx`: ❗ failed → ✅ clean
- `470xx/rt/linux66-rt-nvidia-470xx`: ❗ failed → ✅ clean


## Overview

- **Diag root:** `/build/sources`
- **Harvest:**   `/build/harvest`
- **Branches:**  470xx
- **Builds:** 10 — ❗1 failed, 🔍0 suspicious, ⚠0 warn, ✅9 clean, 🚫0 not-built
- **Warning signatures:** 0 total — 0 actionable across multiple builds, 0 informational, 0 unique to one build
- **Suspicious signatures:** 0  ·  **integrity issues:** 0 builds  ·  **integrity notes:** 0 builds

## Legend

| Symbol | Status | Meaning |
|:------:|--------|---------|
| ❗ | failed     | make.log contains real errors — **blocker** |
| 🔍 | suspicious | no errors, but suspicious lines or integrity issues |
| ⚠  | warnings   | built, no errors, non-noise warnings to review |
| ✅ | clean      | built, no errors, only known noise |
| 🚫 | not-built  | no make.log at all |
| 🧪 | utils      | userspace utils failure, mpatch debug archived |

Per-build detail lives in the harvest tree, one directory per kernel: `00-header.txt`, `01-errors.txt`, `02-warnings.txt`, `03-noise.txt`, `04-suspicious.txt`, `summary.txt`.

The raw `make.log` is also archived in every build directory as `make.log.zst` (or `.gz` / plain).

## Status table

| # | Branch | Variant | Kernel | Driver | Status | Err | Clean (uniq/total) | Susp | Noise | Integ |
|---|--------|---------|--------|--------|:------:|----:|-------------------:|-----:|------:|:-----:|
| 1 | 470xx | normal | 6.1.193-1-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 157265 |  |
| 2 | 470xx | normal | 6.12.120-1-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 63696 |  |
| 3 | 470xx | normal | 6.18.66-1-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 63696 |  |
| 4 | 470xx | normal | 6.6.163-1-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 63696 |  |
| 5 | 470xx | normal | 7.3.7-1-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 63696 |  |
| 6 | 470xx | normal | 7.4.0-rc5-1-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 63696 |  |
| 7 | 470xx | normal | linux-next-nvidia-470xx | — | ❗ failed | 7 | 0 / 0 | 0 | 0 |  |
| 8 | 470xx | rt | 6.1.193-1-rt73-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 157265 |  |
| 9 | 470xx | rt | 6.12.119-1-rt25-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 63696 |  |
| 10 | 470xx | rt | 6.6.163-1-rt85-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 63696 |  |

## ❗ Failures — fix these first

Full error list in each build's `01-errors.txt`. Excerpt below.

### 470xx / normal / linux-next-nvidia-470xx — ?  (7 errors)

Path: `470xx/normal/linux-next-nvidia-470xx`

```
817: nvidia-drm/nvidia-drm-connector.c:224:6: error: ‘struct drm_connector_funcs’ has no member named ‘reset’
820: nvidia-drm/nvidia-drm-connector.c:224:31: error: ‘drm_atomic_helper_connector_reset’ undeclared here (not in a function); did you mean ‘drm_atomic_helper_connector_tv_check’?
824: make[4]: *** [/usr/lib/modules/7.4.0-rc4-next-20261124-1-MANJARO/build/scripts/Makefile.build:321: nvidia-drm/nvidia-drm-connector.o] Error 1
826: make[3]: *** [/usr/lib/modules/7.4.0-rc4-next-20261124-1-MANJARO/build/Makefile:2252: .] Error 2
827: make[2]: *** [/usr/lib/modules/7.4.0-rc4-next-20261124-1-MANJARO/build/Makefile:248: __sub-make] Error 2
829: make[1]: *** [Makefile:248: __sub-make] Error 2
831: make: *** [Makefile:90: modules] Error 2
```

## 🔁 Cross-build warning signatures

Warnings appearing in **more than one build**. Fixing the top signature fixes the most builds at once.

### 🎯 Actionable (driver source)

_None._

### ⚙️ Informational (build system / Makefile)

_None._

## 🧩 Unique to one build

Warnings in exactly **one** build. Usually kernel- or config-specific.

_No unique-to-one-build warnings._

---
_End of index. Per-build detail files live in the harvest tree._
