# Harvest Index — 2026-12-23 14:58:55 

## TL;DR

- **State:** ❗0 failed · 🔍0 suspicious · ⚠0 warnings · ✅0 clean · 🚫10 not-built
- **Action needed:** none — no actionable cross-build warnings
- **Since last run (`2026-12-23T11-35-13`):** ✅0 resolved · 🆕0 new · 🔀10 status changes

## 📊 Changes since 2026-12-23T11-35-13

### ✅ Resolved signatures (0)

_None._

### 🆕 New signatures (0)

_None._

### 🔀 Status changes (10)

- `470xx/normal/linux-next-nvidia-470xx`: ✅ clean → 🚫 not-built
- `470xx/normal/linux61-nvidia-470xx`: ✅ clean → 🚫 not-built
- `470xx/normal/linux612-nvidia-470xx`: ✅ clean → 🚫 not-built
- `470xx/normal/linux618-nvidia-470xx`: ✅ clean → 🚫 not-built
- `470xx/normal/linux66-nvidia-470xx`: ✅ clean → 🚫 not-built
- `470xx/normal/linux73-nvidia-470xx`: ✅ clean → 🚫 not-built
- `470xx/normal/linux74-nvidia-470xx`: ✅ clean → 🚫 not-built
- `470xx/rt/linux61-rt-nvidia-470xx`: ✅ clean → 🚫 not-built
- `470xx/rt/linux612-rt-nvidia-470xx`: ✅ clean → 🚫 not-built
- `470xx/rt/linux66-rt-nvidia-470xx`: ✅ clean → 🚫 not-built


## Overview

- **Diag root:** `/build/sources`
- **Harvest:**   `/build/harvest`
- **Branches:**  470xx
- **Builds:** 10 — ❗0 failed, 🔍0 suspicious, ⚠0 warn, ✅0 clean, 🚫10 not-built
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
| 1 | 470xx | normal | linux-next-nvidia-470xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 2 | 470xx | normal | linux61-nvidia-470xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 3 | 470xx | normal | linux612-nvidia-470xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 4 | 470xx | normal | linux618-nvidia-470xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 5 | 470xx | normal | linux66-nvidia-470xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 6 | 470xx | normal | linux73-nvidia-470xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 7 | 470xx | normal | linux74-nvidia-470xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 8 | 470xx | rt | linux61-rt-nvidia-470xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 9 | 470xx | rt | linux612-rt-nvidia-470xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |
| 10 | 470xx | rt | linux66-rt-nvidia-470xx | — | 🚫 not-built | 0 | 0 / 0 | 0 | 0 |  |

## 🔁 Cross-build warning signatures

Warnings appearing in **more than one build**. Fixing the top signature fixes the most builds at once.

### 🎯 Actionable (driver source)

_None._

### ⚙️ Informational (build system / Makefile)

_None._

## 🧩 Unique to one build

Warnings in exactly **one** build. Usually kernel- or config-specific.

_No unique-to-one-build warnings._

## 🚫 Not built (no make.log)

- `470xx / normal / linux-next-nvidia-470xx`
- `470xx / normal / linux61-nvidia-470xx`
- `470xx / normal / linux612-nvidia-470xx`
- `470xx / normal / linux618-nvidia-470xx`
- `470xx / normal / linux66-nvidia-470xx`
- `470xx / normal / linux73-nvidia-470xx`
- `470xx / normal / linux74-nvidia-470xx`
- `470xx / rt / linux61-rt-nvidia-470xx`
- `470xx / rt / linux612-rt-nvidia-470xx`
- `470xx / rt / linux66-rt-nvidia-470xx`

---
_End of index. Per-build detail files live in the harvest tree._
