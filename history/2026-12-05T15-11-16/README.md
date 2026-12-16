# Harvest Index — 2026-12-05 15:11:16 

## TL;DR

- **State:** ❗10 failed · 🔍0 suspicious · ⚠0 warnings · ✅0 clean · 🚫0 not-built
- **Action needed:** none — no actionable cross-build warnings
- **Since last run (`2026-12-04T00-24-23`):** ✅0 resolved · 🆕0 new · 🔀9 status changes

## 📊 Changes since 2026-12-04T00-24-23

### ✅ Resolved signatures (0)

_None._

### 🆕 New signatures (0)

_None._

### 🔀 Status changes (9)

- `470xx/normal/linux61-nvidia-470xx`: ✅ clean → ❗ failed
- `470xx/normal/linux612-nvidia-470xx`: ✅ clean → ❗ failed
- `470xx/normal/linux618-nvidia-470xx`: ✅ clean → ❗ failed
- `470xx/normal/linux66-nvidia-470xx`: ✅ clean → ❗ failed
- `470xx/normal/linux73-nvidia-470xx`: ✅ clean → ❗ failed
- `470xx/normal/linux74-nvidia-470xx`: ✅ clean → ❗ failed
- `470xx/rt/linux61-rt-nvidia-470xx`: ✅ clean → ❗ failed
- `470xx/rt/linux612-rt-nvidia-470xx`: ✅ clean → ❗ failed
- `470xx/rt/linux66-rt-nvidia-470xx`: ✅ clean → ❗ failed


## Overview

- **Diag root:** `/build/sources`
- **Harvest:**   `/build/harvest`
- **Branches:**  470xx
- **Builds:** 10 — ❗10 failed, 🔍0 suspicious, ⚠0 warn, ✅0 clean, 🚫0 not-built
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
| 1 | 470xx | normal | linux-next-nvidia-470xx | — | ❗ failed | 8 | 0 / 0 | 0 | 0 |  |
| 2 | 470xx | normal | linux61-nvidia-470xx | — | ❗ failed | 7 | 0 / 0 | 0 | 0 |  |
| 3 | 470xx | normal | linux612-nvidia-470xx | — | ❗ failed | 8 | 0 / 0 | 0 | 0 |  |
| 4 | 470xx | normal | linux618-nvidia-470xx | — | ❗ failed | 7 | 0 / 0 | 0 | 0 |  |
| 5 | 470xx | normal | linux66-nvidia-470xx | — | ❗ failed | 8 | 0 / 0 | 0 | 0 |  |
| 6 | 470xx | normal | linux73-nvidia-470xx | — | ❗ failed | 7 | 0 / 0 | 0 | 0 |  |
| 7 | 470xx | normal | linux74-nvidia-470xx | — | ❗ failed | 7 | 0 / 0 | 0 | 0 |  |
| 8 | 470xx | rt | linux61-rt-nvidia-470xx | — | ❗ failed | 7 | 0 / 0 | 0 | 0 |  |
| 9 | 470xx | rt | linux612-rt-nvidia-470xx | — | ❗ failed | 8 | 0 / 0 | 0 | 0 |  |
| 10 | 470xx | rt | linux66-rt-nvidia-470xx | — | ❗ failed | 8 | 0 / 0 | 0 | 0 |  |

## ❗ Failures — fix these first

Full error list in each build's `01-errors.txt`. Excerpt below.

### 470xx / normal / linux-next-nvidia-470xx — ?  (8 errors)

Path: `470xx/normal/linux-next-nvidia-470xx`

```
816: nvidia-drm/nvidia-dma-fence-helper.h:116:5: error: too few arguments to function ‘dma_fence_init’; expected 6, have 5
826: make[4]: *** [/usr/lib/modules/7.4.0-rc4-next-20261124-1-MANJARO/build/scripts/Makefile.build:321: nvidia-drm/nvidia-drm-drv.o] Error 1
833: nvidia-drm/nvidia-dma-fence-helper.h:116:5: error: too few arguments to function ‘dma_fence_init’; expected 6, have 5
843: make[4]: *** [/usr/lib/modules/7.4.0-rc4-next-20261124-1-MANJARO/build/scripts/Makefile.build:321: nvidia-drm/nvidia-drm-crtc.o] Error 1
844: make[3]: *** [/usr/lib/modules/7.4.0-rc4-next-20261124-1-MANJARO/build/Makefile:2252: .] Error 2
845: make[2]: *** [/usr/lib/modules/7.4.0-rc4-next-20261124-1-MANJARO/build/Makefile:248: __sub-make] Error 2
847: make[1]: *** [Makefile:248: __sub-make] Error 2
849: make: *** [Makefile:90: modules] Error 2
```

### 470xx / normal / linux61-nvidia-470xx — ?  (7 errors)

Path: `470xx/normal/linux61-nvidia-470xx`

```
670: /build/sources/nvidia-470xx/normal-kernels/linux61-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-pat.c:50:9: error: implicit declaration of function ‘rdmsrq’; did you mean ‘rdmsr’? [-Wimplicit-function-declaration]
676: make[2]: *** [scripts/Makefile.build:250: /build/sources/nvidia-470xx/normal-kernels/linux61-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-pat.o] Error 1
678: /build/sources/nvidia-470xx/normal-kernels/linux61-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.c:621:5: error: request for member ‘proc_read’ in something not a structure or union
681: /build/sources/nvidia-470xx/normal-kernels/linux61-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.c:711:5: error: request for member ‘proc_read’ in something not a structure or union
684: make[2]: *** [scripts/Makefile.build:250: /build/sources/nvidia-470xx/normal-kernels/linux61-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.o] Error 1
685: make[1]: *** [Makefile:2043: /build/sources/nvidia-470xx/normal-kernels/linux61-nvidia-470xx/src/nvidia/470.256.02/build] Error 2
686: make: *** [Makefile:90: modules] Error 2
```

### 470xx / normal / linux612-nvidia-470xx — ?  (8 errors)

Path: `470xx/normal/linux612-nvidia-470xx`

```
672: /build/sources/nvidia-470xx/normal-kernels/linux612-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-pat.c:50:9: error: implicit declaration of function ‘rdmsrq’; did you mean ‘rdmsrl’? [-Wimplicit-function-declaration]
678: make[3]: *** [scripts/Makefile.build:229: /build/sources/nvidia-470xx/normal-kernels/linux612-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-pat.o] Error 1
680: /build/sources/nvidia-470xx/normal-kernels/linux612-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.c:621:5: error: request for member ‘proc_read’ in something not a structure or union
683: /build/sources/nvidia-470xx/normal-kernels/linux612-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.c:711:5: error: request for member ‘proc_read’ in something not a structure or union
686: make[3]: *** [scripts/Makefile.build:229: /build/sources/nvidia-470xx/normal-kernels/linux612-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.o] Error 1
687: make[2]: *** [/usr/lib/modules/6.12.120-1-MANJARO/build/Makefile:1983: /build/sources/nvidia-470xx/normal-kernels/linux612-nvidia-470xx/src/nvidia/470.256.02/build] Error 2
688: make[1]: *** [Makefile:224: __sub-make] Error 2
690: make: *** [Makefile:90: modules] Error 2
```

### 470xx / normal / linux618-nvidia-470xx — ?  (7 errors)

Path: `470xx/normal/linux618-nvidia-470xx`

```
672: nvidia/nv-procfs.c:621:5: error: request for member ‘proc_read’ in something not a structure or union
675: nvidia/nv-procfs.c:711:5: error: request for member ‘proc_read’ in something not a structure or union
679: make[4]: *** [/usr/lib/modules/6.18.66-1-MANJARO/build/scripts/Makefile.build:287: nvidia/nv-procfs.o] Error 1
681: make[3]: *** [/usr/lib/modules/6.18.66-1-MANJARO/build/Makefile:2051: .] Error 2
682: make[2]: *** [/usr/lib/modules/6.18.66-1-MANJARO/build/Makefile:248: __sub-make] Error 2
684: make[1]: *** [Makefile:248: __sub-make] Error 2
686: make: *** [Makefile:90: modules] Error 2
```

### 470xx / normal / linux66-nvidia-470xx — ?  (8 errors)

Path: `470xx/normal/linux66-nvidia-470xx`

```
672: /build/sources/nvidia-470xx/normal-kernels/linux66-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-pat.c:50:9: error: implicit declaration of function ‘rdmsrq’; did you mean ‘rdmsr’? [-Wimplicit-function-declaration]
678: make[3]: *** [scripts/Makefile.build:243: /build/sources/nvidia-470xx/normal-kernels/linux66-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-pat.o] Error 1
680: /build/sources/nvidia-470xx/normal-kernels/linux66-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.c:621:5: error: request for member ‘proc_read’ in something not a structure or union
683: /build/sources/nvidia-470xx/normal-kernels/linux66-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.c:711:5: error: request for member ‘proc_read’ in something not a structure or union
686: make[3]: *** [scripts/Makefile.build:243: /build/sources/nvidia-470xx/normal-kernels/linux66-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.o] Error 1
687: make[2]: *** [/usr/lib/modules/6.6.163-1-MANJARO/build/Makefile:1948: /build/sources/nvidia-470xx/normal-kernels/linux66-nvidia-470xx/src/nvidia/470.256.02/build] Error 2
688: make[1]: *** [Makefile:234: __sub-make] Error 2
690: make: *** [Makefile:90: modules] Error 2
```

### 470xx / normal / linux73-nvidia-470xx — ?  (7 errors)

Path: `470xx/normal/linux73-nvidia-470xx`

```
673: nvidia/nv-procfs.c:621:5: error: request for member ‘proc_read’ in something not a structure or union
676: nvidia/nv-procfs.c:711:5: error: request for member ‘proc_read’ in something not a structure or union
679: make[4]: *** [/usr/lib/modules/7.3.7-1-MANJARO/build/scripts/Makefile.build:290: nvidia/nv-procfs.o] Error 1
681: make[3]: *** [/usr/lib/modules/7.3.7-1-MANJARO/build/Makefile:2230: .] Error 2
682: make[2]: *** [/usr/lib/modules/7.3.7-1-MANJARO/build/Makefile:248: __sub-make] Error 2
684: make[1]: *** [Makefile:248: __sub-make] Error 2
686: make: *** [Makefile:90: modules] Error 2
```

### 470xx / normal / linux74-nvidia-470xx — ?  (7 errors)

Path: `470xx/normal/linux74-nvidia-470xx`

```
673: nvidia/nv-procfs.c:621:5: error: request for member ‘proc_read’ in something not a structure or union
676: nvidia/nv-procfs.c:711:5: error: request for member ‘proc_read’ in something not a structure or union
679: make[4]: *** [/usr/lib/modules/7.4.0-rc5-1-MANJARO/build/scripts/Makefile.build:290: nvidia/nv-procfs.o] Error 1
681: make[3]: *** [/usr/lib/modules/7.4.0-rc5-1-MANJARO/build/Makefile:2244: .] Error 2
682: make[2]: *** [/usr/lib/modules/7.4.0-rc5-1-MANJARO/build/Makefile:248: __sub-make] Error 2
684: make[1]: *** [Makefile:248: __sub-make] Error 2
686: make: *** [Makefile:90: modules] Error 2
```

### 470xx / rt / linux61-rt-nvidia-470xx — ?  (7 errors)

Path: `470xx/rt/linux61-rt-nvidia-470xx`

```
670: /build/sources/nvidia-470xx/rt-kernels/linux61-rt-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-pat.c:50:9: error: implicit declaration of function ‘rdmsrq’; did you mean ‘rdmsrl’? [-Wimplicit-function-declaration]
676: make[2]: *** [scripts/Makefile.build:250: /build/sources/nvidia-470xx/rt-kernels/linux61-rt-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-pat.o] Error 1
679: /build/sources/nvidia-470xx/rt-kernels/linux61-rt-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.c:621:5: error: request for member ‘proc_read’ in something not a structure or union
682: /build/sources/nvidia-470xx/rt-kernels/linux61-rt-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.c:711:5: error: request for member ‘proc_read’ in something not a structure or union
685: make[2]: *** [scripts/Makefile.build:250: /build/sources/nvidia-470xx/rt-kernels/linux61-rt-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.o] Error 1
686: make[1]: *** [Makefile:2043: /build/sources/nvidia-470xx/rt-kernels/linux61-rt-nvidia-470xx/src/nvidia/470.256.02/build] Error 2
687: make: *** [Makefile:90: modules] Error 2
```

### 470xx / rt / linux612-rt-nvidia-470xx — ?  (8 errors)

Path: `470xx/rt/linux612-rt-nvidia-470xx`

```
671: /build/sources/nvidia-470xx/rt-kernels/linux612-rt-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-pat.c:50:9: error: implicit declaration of function ‘rdmsrq’; did you mean ‘rdmsrl’? [-Wimplicit-function-declaration]
677: make[3]: *** [scripts/Makefile.build:229: /build/sources/nvidia-470xx/rt-kernels/linux612-rt-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-pat.o] Error 1
679: /build/sources/nvidia-470xx/rt-kernels/linux612-rt-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.c:621:5: error: request for member ‘proc_read’ in something not a structure or union
682: /build/sources/nvidia-470xx/rt-kernels/linux612-rt-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.c:711:5: error: request for member ‘proc_read’ in something not a structure or union
685: make[3]: *** [scripts/Makefile.build:229: /build/sources/nvidia-470xx/rt-kernels/linux612-rt-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.o] Error 1
686: make[2]: *** [/usr/lib/modules/6.12.119-1-rt25-MANJARO/build/Makefile:1983: /build/sources/nvidia-470xx/rt-kernels/linux612-rt-nvidia-470xx/src/nvidia/470.256.02/build] Error 2
687: make[1]: *** [Makefile:224: __sub-make] Error 2
689: make: *** [Makefile:90: modules] Error 2
```

### 470xx / rt / linux66-rt-nvidia-470xx — ?  (8 errors)

Path: `470xx/rt/linux66-rt-nvidia-470xx`

```
671: /build/sources/nvidia-470xx/rt-kernels/linux66-rt-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-pat.c:50:9: error: implicit declaration of function ‘rdmsrq’; did you mean ‘rdmsr’? [-Wimplicit-function-declaration]
677: make[3]: *** [scripts/Makefile.build:243: /build/sources/nvidia-470xx/rt-kernels/linux66-rt-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-pat.o] Error 1
679: /build/sources/nvidia-470xx/rt-kernels/linux66-rt-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.c:621:5: error: request for member ‘proc_read’ in something not a structure or union
682: /build/sources/nvidia-470xx/rt-kernels/linux66-rt-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.c:711:5: error: request for member ‘proc_read’ in something not a structure or union
685: make[3]: *** [scripts/Makefile.build:243: /build/sources/nvidia-470xx/rt-kernels/linux66-rt-nvidia-470xx/src/nvidia/470.256.02/build/nvidia/nv-procfs.o] Error 1
686: make[2]: *** [/usr/lib/modules/6.6.163-1-rt85-MANJARO/build/Makefile:1948: /build/sources/nvidia-470xx/rt-kernels/linux66-rt-nvidia-470xx/src/nvidia/470.256.02/build] Error 2
687: make[1]: *** [Makefile:234: __sub-make] Error 2
689: make: *** [Makefile:90: modules] Error 2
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
