# Harvest Index — 2026-12-23 15:37:01 

## TL;DR

- **State:** ❗0 failed · 🔍0 suspicious · ⚠0 warnings · ✅10 clean · 🚫0 not-built
- **Action needed:** none — no actionable cross-build warnings
- **Since last run (`2026-12-23T14-58-55`):** ✅0 resolved · 🆕0 new · 🔀10 status changes

## 📊 Changes since 2026-12-23T14-58-55

### ✅ Resolved signatures (0)

_None._

### 🆕 New signatures (0)

_None._

### 🔀 Status changes (10)

- `470xx/normal/linux-next-nvidia-470xx`: 🚫 not-built → ✅ clean
- `470xx/normal/linux61-nvidia-470xx`: 🚫 not-built → ✅ clean
- `470xx/normal/linux612-nvidia-470xx`: 🚫 not-built → ✅ clean
- `470xx/normal/linux618-nvidia-470xx`: 🚫 not-built → ✅ clean
- `470xx/normal/linux66-nvidia-470xx`: 🚫 not-built → ✅ clean
- `470xx/normal/linux73-nvidia-470xx`: 🚫 not-built → ✅ clean
- `470xx/normal/linux74-nvidia-470xx`: 🚫 not-built → ✅ clean
- `470xx/rt/linux61-rt-nvidia-470xx`: 🚫 not-built → ✅ clean
- `470xx/rt/linux612-rt-nvidia-470xx`: 🚫 not-built → ✅ clean
- `470xx/rt/linux66-rt-nvidia-470xx`: 🚫 not-built → ✅ clean


## Overview

- **Diag root:** `/build/sources`
- **Harvest:**   `/build/harvest`
- **Branches:**  470xx
- **Builds:** 10 — ❗0 failed, 🔍0 suspicious, ⚠0 warn, ✅10 clean, 🚫0 not-built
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
| 1 | 470xx | normal | 6.1.195-1-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 157265 |  |
| 2 | 470xx | normal | 6.12.122-1-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 63696 |  |
| 3 | 470xx | normal | 6.18.68-1-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 63696 |  |
| 4 | 470xx | normal | 6.6.165-1-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 63696 |  |
| 5 | 470xx | normal | 7.3.9-1-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 63696 |  |
| 6 | 470xx | normal | 7.4.0-rc7-1-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 63696 |  |
| 7 | 470xx | normal | 7.4.0-rc7-next-20261218-1-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 63696 |  |
| 8 | 470xx | rt | 6.1.194-1-rt74-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 157265 |  |
| 9 | 470xx | rt | 6.12.121-1-rt26-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 63696 |  |
| 10 | 470xx | rt | 6.6.164-1-rt86-MANJARO | 470.256.02 | ✅ clean | 0 | 0 / 0 | 0 | 63696 |  |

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

## ⚠ EOL / Out-of-sync packages

| Package | Repo version | Manjaro version | Status |
|---------|--------------|-----------------|--------|
| `nvidia-470xx-utils-debian-based` | 470.256.02-4 | — | not-in-manjaro |
| `nvidia-470xx-dkms-debian-based` | — | — | not-in-manjaro |

