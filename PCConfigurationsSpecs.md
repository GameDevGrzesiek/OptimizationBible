# Steam Hardware Survey — PC Tier Configurations & Game Dev Targets

**Source:** [Steam Hardware & Software Survey November 2026](https://store.steampowered.com/hwsurvey/Steam-Hardware-Software-Survey-Welcome-to-Steam)

---

## Table of Contents

- [1. Survey Data Summary](#1-survey-data-summary)
  - [1.1 GPU Distribution (Top Models, November 2026)](#11-gpu-distribution-top-models-november-2026)
  - [1.2 System RAM](#12-system-ram)
  - [1.3 CPU](#13-cpu)
  - [1.4 Primary Display Resolution](#14-primary-display-resolution)
  - [1.5 Operating System](#15-operating-system)
  - [1.6 Storage](#16-storage)
- [2. Three-Tier PC Configuration Model](#2-three-tier-pc-configuration-model)
  - [Tier Definitions at a Glance](#tier-definitions-at-a-glance)
  - [2.1 Low Tier — Bottom ~25% of Steam Users](#21-low-tier--bottom-25-of-steam-users)
  - [2.2 Mid Tier — Median ~40–50% of Steam Users](#22-mid-tier--median-4050-of-steam-users)
  - [2.3 High Tier — Top ~10–15% of Steam Users](#23-high-tier--top-1015-of-steam-users)
- [3. Tier × Game Type Performance Matrix](#3-tier--game-type-performance-matrix)
  - [3.1 Indie Game (Stylized, Low-Poly or 2D/3D Hybrid)](#31-indie-game-stylized-low-poly-or-2d3d-hybrid)
  - [3.2 AA Game (Moderate Scope, Lumen Software RT Optional)](#32-aa-game-moderate-scope-lumen-software-rt-optional)
  - [3.3 Demanding AAA Game (Full Nanite + Hardware Lumen + VSM + VFX)](#33-demanding-aaa-game-full-nanite--hardware-lumen--vsm--vfx)
- [4. Minimum / Recommended / High Spec System Requirements](#4-minimum--recommended--high-spec-system-requirements)
  - [4.1 Indie / Small Scope Game](#41-indie--small-scope-game)
  - [4.2 AA Game (Software Lumen + Partial Nanite)](#42-aa-game-software-lumen--partial-nanite)
  - [4.3 Demanding AAA (Full Nanite + HW Lumen + VSM)](#43-demanding-aaa-full-nanite--hw-lumen--vsm)
- [5. UE5-Specific Notes for Developers](#5-ue5-specific-notes-for-developers)
  - [5.1 Nanite Requirements](#51-nanite-requirements)
  - [5.2 Hardware Lumen Requirements](#52-hardware-lumen-requirements)
  - [5.3 Virtual Shadow Maps (VSM) and VRAM](#53-virtual-shadow-maps-vsm-and-vram)
  - [5.4 DirectX 12 and Shader Model Summary](#54-directx-12-and-shader-model-summary)
  - [5.5 TSR (Temporal Super Resolution) Recommendations](#55-tsr-temporal-super-resolution-recommendations)
- [6. Summary Table: What to Write in Steam Store Requirements](#6-summary-table-what-to-write-in-steam-store-requirements)
  - [Indie / Small Scope](#indie--small-scope)
  - [AA (Lumen Software + Partial Nanite)](#aa-lumen-software--partial-nanite)
  - [Demanding AAA (HW Lumen + Nanite + VSM)](#demanding-aaa-hw-lumen--nanite--vsm)
- [7. Key Takeaways](#7-key-takeaways)

---

## 1. Survey Data Summary

### 1.1 GPU Distribution (Top Models, November 2026)

The following table lists the top GPU models by share, integrated ones included. The survey does not aggregate by GPU family tier — each SKU is listed individually. Percentages are of all surveyed Steam users (Windows, macOS, Linux combined).

| Rank | GPU | Share | Notes |
|------|-----|-------|-------|
| 1 | NVIDIA GeForce RTX 5070 | 3.68% | Blackwell flagship mid; #1 in November 2026 |
| 2 | NVIDIA GeForce RTX 3060 | 3.57% | #1 for most of 2025–2026 |
| 3 | NVIDIA GeForce RTX 4060 Laptop GPU | 3.41% | Mobile variant |
| 4 | NVIDIA GeForce RTX 4060 | 3.25% | Desktop Ada mid-range |
| 5 | NVIDIA GeForce RTX 3050 | 3.07% | Budget Ampere |
| 6 | NVIDIA GeForce RTX 5060 | 3.01% | Blackwell entry-mid |
| 7 | NVIDIA GeForce RTX 5060 Ti | 2.58% | Blackwell upper-entry |
| 8 | NVIDIA GeForce RTX 5060 Laptop GPU | 2.53% | Mobile Blackwell entry |
| 9 | NVIDIA GeForce GTX 1650 | 2.29% | Legacy budget |
| 10 | NVIDIA GeForce RTX 4060 Ti | 2.09% | Ada upper-mid |
| 11 | Apple M2 | 2.05% | macOS; looks like a catch-all for Apple GPUs |
| 12 | NVIDIA GeForce RTX 3060 Ti | 2.00% | Ampere mid |
| 13 | NVIDIA GeForce RTX 3070 | 1.88% | Ampere upper-mid |
| 14 | NVIDIA GeForce RTX 5070 Ti | 1.85% | Blackwell upper |
| 15 | NVIDIA GeForce RTX 5080 | 1.74% | Blackwell high |
| 16 | Intel Iris Xe Graphics | 1.72% | Integrated |
| 17 | NVIDIA GeForce RTX 4050 Laptop GPU | 1.71% | Ada mobile entry |
| 18 | NVIDIA GeForce RTX 3060 Laptop GPU | 1.66% | Mobile Ampere |
| 19 | NVIDIA GeForce RTX 4070 | 1.60% | Ada high-mid |
| 20 | AMD Radeon Graphics (iGPU catch-all) | 1.59% | The two "Radeon (TM) Graphics" spellings add 1.43% |
| -- | AMD Radeon RX 9070 XT | 1.57% | RDNA 4, most common RX 9000 card |
| -- | NVIDIA GeForce RTX 2060 | 1.52% | Turing budget |
| -- | NVIDIA GeForce GTX 1060 | 1.37% | Legacy DX11-era |
| -- | NVIDIA GeForce RTX 4070 SUPER | 1.34% | Ada high |
| -- | NVIDIA GeForce RTX 3080 | 1.32% | Ampere high |
| -- | NVIDIA GeForce GTX 1660 SUPER | 1.29% | Turing budget |
| -- | NVIDIA GeForce RTX 4090 | 0.68% | Flagship |
| -- | AMD Radeon RX 7800 XT | 0.59% | RDNA 3 high-mid |
| -- | NVIDIA GeForce RTX 5090 | 0.41% | Blackwell flagship |
| -- | AMD Radeon RX 9070 | 0.22% | RDNA 4 |

**VRAM distribution:**

| VRAM | Share | Change |
|------|-------|--------|
| 4 GB or less | ~12.8% | -2.09% |
| 6 GB | 7.11% | +1.91% |
| 8 GB | 35.01% | +8.09% |
| 12 GB | 20.81% | +7.90% |
| 16 GB | 17.07% | -9.28% |
| 20 GB | 0.50% | -0.78% |
| 24 GB | 2.32% | -3.08% |
| Other (10/11 GB, unlisted) | ~4.4% | +0.23% |

8 GB is the single most common VRAM tier at 35.01%, followed by 12 GB (RTX 3060/4070 class) at 20.81% and 16 GB at 17.07%. **Treat the November 2026 VRAM split with caution:** 8 GB and 12 GB gained ~8 points each and 16 GB lost 9.28 points in one month, while popular 16 GB cards (RTX 5070 Ti, RTX 5080, RX 9070 XT) gained share in the GPU list. This looks like a change in how VRAM is reported, not a market shift, so do not compare it with earlier months (in July 2026, 16 GB led 8 GB by 25.90% to 25.32%). See [The FPS Review's November 2026 analysis](https://www.thefpsreview.com/2026/12/02/november-steam-survey-the-rtx-5070-breaks-the-tie-and-this-time-simplified-chinese-cant-take-the-credit/).

### 1.2 System RAM

| Amount | Share |
|--------|-------|
| 8 GB | 7.26% |
| 12 GB | 2.40% |
| 16 GB | 41.39% (most common) |
| 24 GB | 2.35% |
| 32 GB | 37.38% |
| 48 GB | 1.18% |
| 64 GB | 3.98% |

16 GB is the single most common configuration at 41.39%, having retaken the lead in October 2026 (32 GB led the September survey). 32 GB is at 37.38%. The two together cover ~79% of the Steam user base.

### 1.3 CPU

**Manufacturer split (Windows):**

| Vendor | Share |
|--------|-------|
| Intel | ~53% |
| AMD | ~47% |

AMD gained about 4 percentage points in the last 12 months (42.61% in November 2025 to 46.89% in November 2026), continuing the trend described in [TweakTown's September 2025 coverage](https://www.tweaktown.com/news/108073/steam-data-shows-pc-gamers-are-choosing-amd-cpus-over-intel/index.html). Intel holds a slim majority but the gap continues to narrow.

**CPU core counts (Windows, most common):**

| Physical Cores | Share |
|---------------|-------|
| 8 cores | 28.98% (most common) |
| 6 cores | 27.93% |
| 4 cores | 11.53% |
| 10 cores | 6.99% |
| 16 cores | 6.07% |
| 14 cores | 4.93% |
| 12 cores | 4.91% |

6-core and 8-core CPUs together represent ~57% of Steam users. 4-core is at 11.5% and declining. The 10-core and 14-core entries reflect Intel's hybrid (P+E core) architecture (e.g., Core i5-13400F = 6P+4E = 10 cores / 16 threads, Core i7-13700 = 8P+8E = 16 cores / 24 threads). The survey counts physical cores, not threads.

**Intel CPU base clock distribution (Windows):**
Most common band is 2.3–2.69 GHz (20.56%), which maps to Intel's hybrid cores where P-core base clocks often sit at 2.5 GHz with boost to 4.6+ GHz (e.g., i5-13400F). The 3.3–3.69 GHz band (12.04%) covers older all-core desktop chips. AMD's most common band is 3.7 GHz and above (roughly 23%), consistent with Ryzen 5/7 desktop processors (e.g., Ryzen 5 5600X base 3.7 GHz, Ryzen 5 7600 base 3.8 GHz).

**Note:** The Steam survey does not identify specific CPU models — only vendor, base clock band, and core count. The CPU examples below are derived from cross-referencing core counts and clock bands with current market SKUs.

### 1.4 Primary Display Resolution

| Resolution | Share |
|------------|-------|
| 1920x1080 (1080p) | 49.92% |
| 2560x1440 (1440p) | 22.25% |
| 2560x1600 | 5.37% |
| 3840x2160 (4K) | 5.11% |
| 3440x1440 (ultrawide) | 3.27% |
| 1920x1200 | 3.05% |
| 1366x768 | 2.15% |

1080p remains the dominant resolution at 49.92%. 1440p is the second most common at 22.25% and growing (+0.43% month-over-month). 4K sits at 5.11% (+0.06% MoM). The 2560x1600 bucket at 5.37% is mostly 16:10 Windows laptop panels (it is absent from the macOS-only survey view), so include it in your UI and performance testing.

### 1.5 Operating System

| OS | Share |
|----|-------|
| Windows 11 64-bit | 73.17% |
| Windows 10 64-bit | 20.28% |
| All Windows | 93.57% |
| macOS | 2.25% |
| Linux | 4.18% |

Windows 11 is now the clear majority OS. DirectX 12 GPUs account for 90.53% of the Steam user base per [the November 2026 video card detail page](https://store.steampowered.com/hwsurvey/videocard/).

### 1.6 Storage

The Steam survey does not track storage type (SSD vs HDD) or capacity by speed class directly — only total and free space buckets are surveyed. Storage notes below are based on market trends and developer assumptions, not survey data.

---

## 2. Three-Tier PC Configuration Model

The tiers below are derived from cumulative survey share. "Low tier" approximates the bottom ~25% of the performance distribution, "mid tier" approximates the median ~40–50%, and "high tier" the top ~10–15%.

### Tier Definitions at a Glance

| | Low Tier | Mid Tier | High Tier |
|---|---|---|---|
| Approx. Steam population | Bottom ~25% | Middle ~45% | Top ~15% |
| GPU (NVIDIA example) | RTX 3050 / GTX 1650 | RTX 3060 / RTX 4060 | RTX 4070 Super / 4080 / 5070 |
| GPU (AMD example) | RX 6600 | RX 6700 XT / RX 7600 XT | RX 7800 XT / RX 7900 XTX |
| VRAM | 4–8 GB | 8–12 GB | 12–16 GB+ |
| RAM | 8–16 GB | 16 GB | 32 GB |
| CPU (Intel) | Core i5-10400F / i5-12400F | Core i5-13400F | Core i7-13700K / i7-14700F |
| CPU (AMD) | Ryzen 5 3600 / 5500 | Ryzen 5 5600X / 7600 | Ryzen 7 7700X / 7800X3D |
| CPU cores | 6-core (some 4-core) | 6–10 core | 8–20 core |
| Primary resolution | 1080p | 1080p–1440p | 1440p–4K |
| Target refresh | 60 FPS | 60–120 FPS | 60–144 FPS |
| OS | Windows 10/11 | Windows 11 | Windows 11 |
| Storage | HDD likely present; SSD common | SSD standard (SATA or NVMe) | NVMe SSD assumed |
| DX12 support | Yes (SM6; no HW RT on GTX) | Yes (SM6) | Yes (SM6 + HW RT) |

---

### 2.1 Low Tier — Bottom ~25% of Steam Users

This tier captures users with GPUs in the GTX 1650 / RTX 3050 range, or integrated graphics. GPU share contributors: GTX 1650 (2.29%), RTX 3050 (3.07%), GTX 1060 (1.37%), GTX 1660 SUPER (1.29%), integrated Intel/AMD iGPUs (~10% combined). Combined with older Pascal/Turing budget cards, this segment represents roughly the bottom quarter of discrete GPU performance.

**Representative Configuration:**

| Component | Spec | Notes |
|-----------|------|-------|
| CPU (Intel) | Core i5-10400F or Core i5-12400F | 6C/12T, 2.5–2.9 GHz base / 4.3–4.4 GHz boost; very common 10th/12th gen pairing |
| CPU (AMD) | Ryzen 5 3600 or Ryzen 5 5500 | 6C/12T, 3.6 GHz base / 4.2 GHz boost |
| GPU (NVIDIA) | RTX 3050 (8 GB) or GTX 1650 (4 GB) | 3050 = 8 GB VRAM, SM6, DX12; 1650 = 4 GB, SM6, DX12 |
| GPU (AMD) | RX 6600 (8 GB) | RDNA 2, 8 GB, DX12 SM6, HW RT capable |
| VRAM | 4–8 GB | 4 GB on GTX 1650; 8 GB on RTX 3050 and RX 6600 |
| System RAM | 8–16 GB | ~7% of Steam users at 8 GB; 16 GB target |
| Storage | SATA SSD (250–500 GB) or HDD | Survey does not report storage type; HDD still present at this tier |
| Resolution | 1920x1080 | 1080p exclusively |
| Refresh target | 60 FPS | High refresh rate uncommon at this tier |
| OS | Windows 10 or 11 | Windows 10 (20% of Steam) still significant at lower tiers |
| DirectX | DX12 SM6 | GTX 1650 supports SM6.6 but lacks HW RT |

**Tier Notes:**
- GTX 1650 has no hardware ray tracing. Nanite and VSM require DX12 with SM6.6 and 64-bit integer atomics; the GTX 1650 meets that, so both run on it, but its low throughput and 4 GB VRAM make them a poor fit. Disable them in the Low preset if you support this GPU. UE5's DX11/SM5 path is only needed for GPUs without SM6.6 atomics, such as Intel iGPUs before Arc.
- RTX 3050 (8 GB) and RX 6600 support Nanite + VSM (DX12 SM6) but are slow in compute-heavy passes.
- Hardware Lumen requires hardware ray tracing: RTX 20xx or later, RX 6000 or later. GTX 1650 cannot run Hardware Lumen. Software Lumen (screen-space + SDF) runs on SM5 hardware in **[UE5.0–5.4]** and needs DX12 SM6 in **[UE5.5+]**.

---

### 2.2 Mid Tier — Median ~40–50% of Steam Users

The RTX 3060 at 3.57% was the most popular discrete GPU on Steam for most of 2025–2026; in November 2026 it is second behind the high-tier RTX 5070 (3.68%). The RTX 4060 desktop is at 3.25%. Combined with 4060 Ti, 3060 Ti, 3070, RTX 5060, and AMD's RX 7600 XT / RX 6700 XT, this band represents the performance median. Most mid-tier users have 16 GB RAM and run at 1080p or 1440p.

**Representative Configuration:**

| Component | Spec | Notes |
|-----------|------|-------|
| CPU (Intel) | Core i5-13400F | 6P+4E = 10 cores / 16 threads, 2.5 GHz base / 4.6 GHz boost; dominant in prebuilts |
| CPU (AMD) | Ryzen 5 5600X or Ryzen 5 7600 | 6C/12T; 5600X at 3.7 GHz base, 7600 at 3.8 GHz base |
| GPU (NVIDIA) | RTX 3060 (12 GB) or RTX 4060 (8 GB) | Both DX12 SM6 + HW RT. 3060 has more VRAM; 4060 has better perf/W |
| GPU (AMD) | RX 7600 XT (16 GB) or RX 6700 XT (12 GB) | RDNA 2/3; HW RT capable; strong rasterization |
| VRAM | 8–12 GB | RTX 3060 = 12 GB; RTX 4060 = 8 GB; RX 7600 XT = 16 GB |
| System RAM | 16 GB | 41.39% of Steam users — single largest RAM configuration |
| Storage | NVMe SSD (500 GB–1 TB) | Expected at this price point; no survey confirmation |
| Resolution | 1920x1080 or 2560x1440 | Most at 1080p; growing 1440p adoption |
| Refresh target | 60–120 FPS at 1080p | Depends on game type |
| OS | Windows 11 | Dominant at this tier |
| DirectX | DX12 SM6 + Hardware RT | All RTX 2x+ and RX 6000+ support HW RT |

**Tier Notes:**
- RTX 3060 12 GB is notable for its VRAM headroom — more than the RTX 4060 8 GB despite being an older card. For VRAM-heavy workloads (high-res textures), the RTX 3060 may outperform the RTX 4060 in practice.
- RX 7600 XT 16 GB is an outlier for VRAM capacity at this price tier. It is part of a growing 16 GB trend: that bucket overtook 8 GB in the July 2026 survey (see 1.1 for why the November 2026 value is not comparable).
- Hardware Lumen and Nanite are fully supported at this tier on all listed GPUs.
- DLSS 3 (Frame Generation) available on RTX 4060; FSR 3 Frame Generation on RX 7600 XT.

---

### 2.3 High Tier — Top ~10–15% of Steam Users

This tier aggregates users with RTX 4070 (1.60%), RTX 4070 Super (1.34%), RTX 4070 Ti / Ti Super (1.54% combined), RTX 4080/4080S (1.23%), RTX 4090 (0.68%), RTX 5070 (3.68%), RTX 5070 Ti (1.85%), RTX 5080 (1.74%), RTX 5090 (0.41%), AMD RX 9070 XT (1.57%), RX 7800 XT (0.59%), and RX 7900 XTX (0.45%). Combined this represents roughly 17% of the surveyed Steam population, slightly more than the top ~15% this tier models. Most of these users are at 1440p or 4K, with 32 GB RAM.

**Representative Configuration:**

| Component | Spec | Notes |
|-----------|------|-------|
| CPU (Intel) | Core i7-13700K or Core i7-14700F | 8P+8E = 16 cores / 24 threads (13700K), 8P+12E = 20 cores / 28 threads (14700F); strong IPC for game workloads |
| CPU (AMD) | Ryzen 7 7700X or Ryzen 7 7800X3D | 8C/16T; 7800X3D is the faster gaming CPU of the two due to 3D V-Cache; its Zen 5 successor, the 9800X3D, is faster still |
| GPU (NVIDIA) | RTX 4070 Super (12 GB) or RTX 5070 (12 GB) | Ada/Blackwell; DLSS 4.5 with Frame Generation (Multi Frame Generation only on RTX 5070); full HW RT support; near-identical native performance |
| GPU (NVIDIA high-end) | RTX 4080 (16 GB) / RTX 5080 (16 GB) | 4K capable; 16 GB VRAM |
| GPU (AMD) | RX 7800 XT (16 GB) or RX 7900 XTX (24 GB) | RDNA 3; FSR 4.1 upscaling, FSR 3 Frame Generation; strong rasterization; HW RT decent |
| VRAM | 12–16 GB (24 GB at very high end) | 16 GB is the new standard at this tier |
| System RAM | 32 GB | 37.38% of Steam users; expected at this tier |
| Storage | NVMe Gen4 SSD (1–2 TB) | Expected; no survey confirmation |
| Resolution | 2560x1440 or 3840x2160 | 1440p at 22.25%; 4K at 5.11% of all Steam users |
| Refresh target | 60–144 FPS | 144 Hz common at 1440p; 60 FPS with quality settings at 4K |
| OS | Windows 11 | Universal at this tier |
| DirectX | DX12 SM6 + Hardware RT | All listed GPUs fully support |

**Tier Notes:**
- RTX 5070 (12 GB) uses Blackwell architecture with improved shader performance and DLSS 4 with Multi Frame Generation (up to 4x frames, up to 6x with DLSS 4.5 since March 2026). It has the same 12 GB VRAM as the RTX 4070 Super, and native performance is practically the same.
- RTX 4090 (24 GB) at 0.68% and RTX 5090 (32 GB) at 0.41% together represent the top ~1% performance tier. Included in calculations but not modeled separately.
- Ryzen 7 X3D CPUs (7800X3D, and by 2026 sales mainly its successor, the 9800X3D) are the dominant gaming CPU choice among performance users due to their L3 cache advantage in CPU-bound scenarios, per general market evidence.

---

## 3. Tier × Game Type Performance Matrix

Three game categories are modeled:

- **Indie** — stylized visuals, traditional rendering (no Nanite/Lumen required), tight CPU draw call budgets, target 60+ FPS native
- **AA** — moderate scope, optional Lumen Software RT, partial Nanite, target 60 FPS native or with TSR upscaling
- **Demanding AAA** — full Nanite + Hardware Lumen + Virtual Shadow Maps (VSM) + advanced VFX, DLSS/FSR upscaling expected, target 30–60 FPS

### 3.1 Indie Game (Stylized, Low-Poly or 2D/3D Hybrid)

*Examples: Hollow Knight Silksong, Celeste, A Short Hike, Stardew Valley genre, or low-budget UE5 games using deferred + baked lighting only.*

| Tier | Settings | Resolution | FPS Target | Experience | Notes |
|------|----------|------------|-----------|------------|-------|
| Low | Medium–High | 1080p native | 60–120 FPS | Excellent | CPU/GPU load is low; even iGPU can run most titles. No Nanite/Lumen needed. GTX 1650 fully capable. |
| Mid | Ultra | 1080p–1440p native | 120+ FPS | Excellent | Effectively unconstrained. The bottleneck is game quality, not hardware. |
| High | Ultra + high refresh | 1440p–4K native | 144+ FPS | Excellent | Overkill hardware for the game type. CPU frame pacing is the only concern. |

**Scalability for Indie:**
- No DLSS/FSR needed; all tiers can run native
- If UE5: disable Nanite and Lumen (both on by default in new UE5 projects) and use static lighting (baked)
  - **[UE5.5+]** New projects start with *Allow Static Lighting* off (`r.AllowStaticLighting=0`; some templates, such as VR and Handheld AR, keep it on). Turn it on in Project Settings and restart, otherwise lightmaps are neither built nor used
  - World Partition maps always force baked lighting off in **[UE5.0–5.4]**. **[UE5.5+]** can allow it with the read-only `r.AllowStaticLightingInWorldPartitionMaps=1` (default 0)
- Target GTX 1060 / RX 580 as your floor (these GPUs still appear at ~1.9% combined share)

---

### 3.2 AA Game (Moderate Scope, Lumen Software RT Optional)

*Examples: Lies of P and Hi-Fi Rush (both UE4, so without Lumen/Nanite), The Outer Worlds 2, medium-budget UE5 games with Lumen Software RT + partial Nanite on hero assets.*

| Tier | Settings | Resolution | FPS Target | Experience | Notes |
|------|----------|------------|-----------|------------|-------|
| Low | Low–Medium, Lumen off | 1080p native | 30–60 FPS | Acceptable | GTX 1650 needs Lumen disabled, and Nanite is best disabled too (it runs, but the card is slow and has 4 GB VRAM). RTX 3050 / RX 6600 can run Software Lumen at Medium (up to UE 5.7 you must enable it there, see below). Expect 40–55 FPS at 1080p on quality-balanced presets. |
| Mid | Medium–High, Software Lumen on | 1080p (native) or 1440p (TSR 67%) | 60 FPS | Good | RTX 3060 at 1080p High = ~65–75 FPS with Software Lumen. RTX 4060 gains ~15% on top via better shader throughput. TSR at 66% quality enables 1440p output. |
| High | High–Ultra, Lumen (HW or SW) | 1440p native or 4K TSR | 60–100 FPS | Excellent | RTX 4070 Super at 1440p ultra = ~90–110 FPS with Hardware Lumen. RX 7800 XT strong here. DLSS Quality or FSR Quality for 4K. |

**Scalability recommendations:**
- Ship with three presets: Low (no Lumen, baked GI fallback), Medium (Software Lumen, VSM medium), High (full path)
  - The baked fallback works only with *Allow Static Lighting* on (off in new **[UE5.5+]** projects, see 3.1) and lightmaps built. Lumen GI hides lightmaps while it runs and also drops the direct light of Static lights, so use Stationary or Movable lights if Medium and High run Lumen
  - **[UE5.0–5.7]** Stock scalability turns Lumen off at Low and Medium (`r.Lumen.DiffuseIndirect.Allow=0`, `r.Lumen.Reflections.Allow=0`), so override Medium in `DefaultScalability.ini`. **[UE5.8+]** Medium already runs Lumen GI with a cheaper final gather (`r.Lumen.FinalGatherMethod=0`); only Lumen reflections stay off
- TSR is strongly recommended over TAAU — TSR at "Quality" (~67% of native) is near-indistinguishable from native at 1440p
- DLSS Quality mode should be enabled as default for RTX 20xx and above users

---

### 3.3 Demanding AAA Game (Full Nanite + Hardware Lumen + VSM + VFX)

*Examples: Black Myth: Wukong, Senua's Saga: Hellblade II, Avowed, or your AAA UE5 production with no rendering shortcuts.*

| Tier | Settings | Resolution | FPS Target | Experience | Notes |
|------|----------|------------|-----------|------------|-------|
| Low | Low–Medium, HW Lumen off, VSM medium, upscaling | 1080p + FSR/DLSS Performance | 30–45 FPS | Marginal | RTX 3050 / RX 6600 can technically run Nanite (DX12 SM6), but VSM is compute-heavy and VRAM pressure at 8 GB is real. Expect frequent hitching on 4 GB GPUs. GTX 1650 is effectively excluded from this game type (no HW RT, 4 GB VRAM). Need FSR Performance (2x upscale) to reach playable FPS. 30 FPS floor may require further cuts. |
| Mid | Medium, HW Lumen on (RTX), SW Lumen on (AMD), DLSS/FSR Quality | 1080p native or 1440p + DLSS Balanced | 45–60 FPS | Good | RTX 3060 12 GB: strong VRAM headroom; DLSS at Quality renders ~720p internally → 1080p output. Hardware Lumen + Nanite at Medium. Target 60 FPS achieved at 1080p with DLSS Quality on most scenes. RTX 4060 8 GB: faster shader execution but 8 GB VRAM can become a constraint with 4K textures; keep texture pool low. |
| High | High–Ultra, HW Lumen, VSM high, DLSS/FSR Quality | 1440p (native or DLSS Quality from 960p) or 4K + DLSS Balanced | 60–90 FPS | Excellent | RTX 4070 Super at 1440p with DLSS Quality = 75–90 FPS typical. RTX 5070 performs about the same natively and adds Multi Frame Generation. RX 7800 XT 16 GB: excellent VRAM headroom, FSR 3 Frame Gen. RTX 4090 at 4K Ultra DLSS Quality = 80–120 FPS on demanding titles. |

**Scalability recommendations:**
- Must ship FSR 3 (free, no NVIDIA license needed) as baseline upscaling for all GPUs
- DLSS 4.5 Super Resolution for NVIDIA users (all RTX GPUs; Frame Generation needs RTX 40+, Multi Frame Generation RTX 50) — reduces GPU compute burden significantly
- Low preset must disable Hardware Lumen (fall back to Software Lumen or baked GI), lower VSM resolution by raising `r.Shadow.Virtual.ResolutionLodBiasDirectional` (stock Low uses 0.0; +1.0 halves resolution; stock Low also sets `r.ShadowQuality=0`, which turns dynamic shadows off, so raise that if Low should keep them), and coarsen Nanite by raising `r.Nanite.MaxPixelsPerEdge` (default 1.0; it is not a scalability CVar, so set it from code or a device profile)
- For VSM: check `r.Shadow.Virtual.MaxPhysicalPages` per preset (stock Low/Medium already drop to 512); it is the single biggest VRAM drain in VSM, but a pool that is too small loses shadows
- Frame Generation (DLSS 3 / FSR 3) should be offered as opt-in — it delays real frames, so it improves smoothness, not responsiveness. AMD advises at least 60 FPS before generation; Intel asks for 40 and recommends 60. Pair it with the vendor latency reduction (Reflex, Anti-Lag 2, XeLL); it is not a substitute for base framerate optimization
- Frame generation support (December 2026): DLSS FG needs RTX 40+, Multi Frame Generation RTX 50. FSR's ML frame generation needs RX 9000; the older FSR 3.1 version covers other GPUs. XeSS-FG runs on any SM 6.4 GPU with one generated frame, and up to 4x on Intel Arc

---

## 4. Minimum / Recommended / High Spec System Requirements

These targets represent what you should publish on your Steam store page system requirements section.

### 4.1 Indie / Small Scope Game

| | Min Spec | Recommended Spec |
|-|----------|-----------------|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Intel Core i5-8400 / AMD Ryzen 5 2600 (6-core, 2.8+ GHz) | Intel Core i5-12400F / AMD Ryzen 5 5600 |
| RAM | 8 GB | 16 GB |
| GPU | NVIDIA GeForce GTX 1060 6 GB / AMD RX 580 8 GB | NVIDIA GeForce RTX 3060 / AMD RX 6600 8 GB |
| VRAM | 4 GB | 8 GB |
| Storage | 10–20 GB HDD or SSD | SSD recommended |
| DirectX | DirectX 11 | DirectX 12 |
| Target FPS | 60 FPS @ 1080p Low | 60 FPS @ 1080p High / 1440p Medium |

**Notes:** If your game uses no Nanite/Lumen/VSM, GTX 1060 and RX 580 are safe minimum targets. These GPUs account for roughly 2% of Steam users combined but define the long tail. Do not use UE5 defaults (Nanite on, Lumen on, VSM on) in your packaged build without explicit quality tier gating.

---

### 4.2 AA Game (Software Lumen + Partial Nanite)

| | Min Spec | Recommended Spec | High Spec |
|-|----------|-----------------|-----------|
| OS | Windows 10 64-bit (1909+) | Windows 11 64-bit | Windows 11 64-bit |
| CPU | Intel Core i5-10600 / AMD Ryzen 5 3600 (6-core, 3.3+ GHz) | Intel Core i5-13400F / AMD Ryzen 5 5600X | Intel Core i7-13700K / AMD Ryzen 7 7700X |
| RAM | 12 GB | 16 GB | 32 GB |
| GPU | NVIDIA GeForce RTX 2060 / AMD RX 6600 | NVIDIA GeForce RTX 3060 12 GB / AMD RX 6700 XT | NVIDIA GeForce RTX 4070 Super / AMD RX 7800 XT |
| VRAM | 6 GB | 8–12 GB | 12–16 GB |
| Storage | 30–50 GB SSD | SSD (NVMe preferred) | NVMe SSD |
| DirectX | DirectX 12 (SM6) | DirectX 12 (SM6) | DirectX 12 (SM6) |
| Upscaling | FSR 2 recommended | DLSS Quality / FSR 3 | DLSS Quality / native |
| Target FPS | 30 FPS @ 1080p Low | 60 FPS @ 1080p High or 1440p TSR | 60–90 FPS @ 1440p Ultra |

**Notes:** Minimum spec requires DX12 with SM6.6 and 64-bit integer atomics if Nanite and VSM are enabled. Intel Iris Xe is excluded because it lacks those atomics. GTX 1650 passes that check but is too slow and has only 4 GB VRAM. If you want to support GTX 1650, disable Nanite and VSM on the Low preset; a DX11 SM5 fallback is only needed for GPUs without SM6.6.

---

### 4.3 Demanding AAA (Full Nanite + HW Lumen + VSM)

| | Min Spec | Recommended Spec | High Spec |
|-|----------|-----------------|-----------|
| OS | Windows 10 64-bit (1909+) | Windows 11 64-bit | Windows 11 64-bit |
| CPU | Intel Core i5-10600K / AMD Ryzen 5 5600X (6-core, 3.5+ GHz) | Intel Core i5-13400F / AMD Ryzen 5 7600 | Intel Core i7-14700K / AMD Ryzen 7 7800X3D |
| RAM | 16 GB | 16 GB | 32 GB |
| GPU | NVIDIA GeForce RTX 2060 Super / AMD RX 6700 | NVIDIA GeForce RTX 3060 Ti / AMD RX 6700 XT | NVIDIA GeForce RTX 4070 Super / AMD RX 7900 XT |
| VRAM | 8 GB | 8–12 GB | 12 GB+ |
| Storage | 50–100 GB NVMe SSD | NVMe SSD | NVMe Gen4 SSD |
| DirectX | DirectX 12 (SM6.6) | DirectX 12 (SM6) | DirectX 12 (SM6) |
| Upscaling | Required: FSR 3 Performance or DLSS Performance | DLSS Quality / FSR 3 Quality | DLSS Quality or native 1440p |
| Target FPS | 30 FPS @ 1080p Low (upscaled) | 60 FPS @ 1080p High (DLSS/FSR Quality) | 60 FPS @ 1440p Ultra / 4K DLSS Balanced |

**Notes:** Min spec explicitly excludes GTX 10xx and GTX 16xx series (no HW RT, insufficient compute for VSM). RTX 20xx is the practical floor for Hardware Lumen. If you wish to support RTX 2060 at minimum, you must limit VSM resolution (`r.Shadow.Virtual.ResolutionLodBiasDirectional`), VSM page pool size, and Lumen probe density.

---

## 5. UE5-Specific Notes for Developers

### 5.1 Nanite Requirements

Nanite requires DirectX 12 with Shader Model 6.6 and 64-bit integer atomics. Feature Level 12_1 is not the gate: **[UE5.1+]** checks for Feature Level 12_0, SM 6.6, wave ops and 64-bit atomics on typed resources. What this means per GPU family:

- GTX 10xx / 16xx: supported (Epic lists Maxwell or newer), but no HW RT and low throughput
- AMD RX 400/500: supported (Epic lists GCN or newer), but no HW RT
- Intel Iris Xe Graphics: not supported, so UE falls back to SM5 if your build includes it (per [Steam community UE5 thread](https://steamcommunity.com/app/3041230/discussions/0/757304900494414150/))
- Intel HD / UHD Graphics (pre-Arc): not supported

GPUs with Nanite support in the November 2026 survey: GTX 10xx/16xx, RTX 20xx–50xx, RX 400/500, RX 5000–9000, Intel Arc. The listed models sum to ~77% of the surveyed Steam userbase (AMD iGPUs not counted); those with hardware ray tracing (RTX, RX 6000+, Arc) sum to ~65%.

**Nanite fallback path:** When Nanite is unsupported or disabled, UE5 renders the auto-generated fallback mesh of each Nanite asset through the traditional raster path. That path is shippable, but quality and cost depend on the per-mesh fallback settings (`FallbackPercentTriangles` / `FallbackRelativeError`), so tune them. If you want GTX 1650-class support, plan your fallback meshes and LODs explicitly and disable Nanite in that hardware tier (`r.Nanite 0`). **[UE5.6+]** Keep `bGenerateNaniteFallbackMeshes` on (the default) in that case, or the fallbacks are not cooked.

### 5.2 Hardware Lumen Requirements

Hardware Lumen uses hardware ray tracing (BVH traversal on RT cores). It requires:

- NVIDIA RTX 20xx or newer (Turing+)
- AMD RX 6000 or newer (RDNA 2+)
- Intel Arc (Xe-HPG)

**[UE5.9+]** Hardware ray tracing also requires inline ray tracing (DXR 1.1), which the GPUs above support.

**Software Lumen** (screen-space + signed distance field tracing) runs on DX11/DX12 with SM5 in **[UE5.0–5.4]** and needs DX12 with SM6 in **[UE5.5+]**; Epic lists GTX 1070 or newer. It is available as fallback for GTX 10xx / GTX 16xx and non-RT AMD cards. Software Lumen quality is lower (no skinned meshes or World Position Offset in the traced scene, no sharp mirror reflections, shorter trace distances, more temporal noise) but provides a usable GI approximation at medium settings. **[UE5.6–5.7]** `r.Lumen.Supported.SM5=1` (read-only, deprecated) still opts in to the old SM5 path; it is gone in 5.8.

**Performance cost:** Hardware Lumen on an RTX 3060 at 1080p Medium adds approximately 8–15 ms GPU time over a baked lighting scene. Software Lumen at Medium adds approximately 4–8 ms. Both costs rise significantly at higher resolutions and with more dynamic light sources. **[UE5.8+]** The Medium GI level uses Lumen Lite, a cheaper final gather that Epic aims at low-end PCs and Switch 2 at 60 FPS.

### 5.3 Virtual Shadow Maps (VSM) and VRAM

VSM is the default shadow technology in UE5 for DX12 targets. It provides high-quality, stable shadows for Nanite geometry. It is compute-intensive and needs its own VRAM pool:

- VSM requires a physical page pool stored in VRAM. A page is 128x128 at 32 bits (64 KB). Counting the second layer for static caching, the stock **[UE5.1+]** pool takes ~64 MB on Low/Medium (512 pages), ~256 MB on High (2048), ~512 MB on Epic (4096) and ~1 GB on Cinematic (8192).
- On 8 GB VRAM cards (RTX 4060; the desktop RTX 3060 has 12 GB), that is ~3% of VRAM on High and ~6% on Epic. A pool that is too small overflows and shadows go missing.
- On 4–6 GB VRAM cards (GTX 1650, GTX 1060), the pool fits; the limit is GPU time.

**Developer action required:** Use the scalability system to size `r.Shadow.Virtual.MaxPhysicalPages` per hardware tier (stock values above), and lower VSM resolution with it so the pool does not overflow. Low-end preset should use Traditional Shadow Maps (TSM) instead of VSM, or heavily limit VSM page count. VSM can be disabled entirely with `r.Shadow.Virtual.Enable 0`.

### 5.4 DirectX 12 and Shader Model Summary

| Feature | Min GPU DX Requirement | Share of Steam users with this capability |
|---------|----------------------|------------------------------------------|
| DX12 (any) | GTX 600 / Radeon HD 7700 / Intel HD 5500 or newer | ~90.5% (DX12 GPU share, November 2026) |
| DX12 SM6.6 + 64-bit atomics (Nanite + VSM) | GTX 10xx / RX 400+ / Intel Arc | ~77% (sum of listed models, without AMD iGPUs) |
| Hardware Ray Tracing | RTX 20xx / RX 6000+ / Intel Arc | ~65% (sum of listed models) |
| DLSS (any version) | RTX 20xx+ only | ~57% (sum of listed models) |
| FSR 3 (GPU-agnostic) | Any DX12 / Vulkan GPU | ~90.5% |

The survey reports DirectX 12 GPUs at 90.53%, DirectX 11 at 0.37%, DirectX 10 at 0.19%, and legacy DX8 and below at 8.90%. The 8.90% "DX8 and below" bucket is mostly current GPUs that Valve has not classified, not old hardware: the RTX 5070 Laptop GPU (0.71%), RTX 5050 Laptop GPU (0.49%), Intel(R) UHD Graphics (1.17%) and Apple M2 (2.05%) are missing from its DX9–DX12 lists. The real DX12 share is therefore higher.

### 5.5 TSR (Temporal Super Resolution) Recommendations

UE5's built-in TSR is the recommended upscaler for cross-platform compatibility (no vendor license required, works on all GPUs). Key usage notes:

- TSR at "Quality" mode (67% of native): minimal visual difference from native at 1440p. Recommended as default for mid-tier users.
- TSR at "Balanced" (59% native): good for high-tier users at 4K where native is too expensive on non-flagship hardware.
- TSR at "Performance" (50% native): noticeable softness; acceptable only as a low-tier fallback for demanding AAA games.
- DLSS 4.5 Super Resolution (SDK 310.5+, all RTX GPUs) outperforms TSR at equivalent sample rates on NVIDIA hardware. Offer both. It defaults to Preset M in Performance and Preset L in Ultra Performance mode, both tuned for RTX 40/50. On an RTX 3060 at 1440p output in Performance mode, Preset M costs 5.05 ms and Preset K 2.39 ms, so consider setting Preset K on RTX 20/30 ([DLSS guide](https://github.com/NVIDIA/DLSS/blob/main/doc/DLSS_Programming_Guide_Release.pdf)).
- FSR 4.1 uses ML upscaling and runs on RX 9000, RX 7000 (Adrenalin 26.6.2, June 2026), RX 6000 (Adrenalin 26.10.1, October 2026) and recent Ryzen APUs ([FSR SDK releases](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK/releases)). In Performance mode AMD measures ~2.2 ms on an RX 6600 at 1080p output and ~1.3 ms on an RX 9070 XT at 4K. It is AMD-only, so keep FSR 3.1 as the universal path.

---

## 6. Summary Table: What to Write in Steam Store Requirements

### Indie / Small Scope

| Requirement Level | CPU | GPU | RAM | VRAM | OS |
|-------------------|-----|-----|-----|------|----|
| Minimum | i5-8400 / Ryzen 5 2600 | GTX 1060 6 GB / RX 580 | 8 GB | 4 GB | Windows 10 |
| Recommended | i5-12400F / Ryzen 5 5600 | RTX 3060 / RX 6600 | 16 GB | 8 GB | Windows 11 |

### AA (Lumen Software + Partial Nanite)

| Requirement Level | CPU | GPU | RAM | VRAM | OS |
|-------------------|-----|-----|-----|------|----|
| Minimum | i5-10600 / Ryzen 5 3600 | RTX 2060 / RX 6600 | 12 GB | 6 GB | Windows 10 (DX12) |
| Recommended | i5-13400F / Ryzen 5 5600X | RTX 3060 12 GB / RX 6700 XT | 16 GB | 8–12 GB | Windows 11 |
| High (optional) | i7-13700K / Ryzen 7 7700X | RTX 4070 Super / RX 7800 XT | 32 GB | 12–16 GB | Windows 11 |

### Demanding AAA (HW Lumen + Nanite + VSM)

| Requirement Level | CPU | GPU | RAM | VRAM | OS |
|-------------------|-----|-----|-----|------|----|
| Minimum | i5-10600K / Ryzen 5 5600X | RTX 2060 Super / RX 6700 | 16 GB | 8 GB | Windows 10 (DX12 SM6) |
| Recommended | i5-13400F / Ryzen 5 7600 | RTX 3060 Ti / RX 6700 XT | 16 GB | 8–12 GB | Windows 11 |
| High | i7-14700K / Ryzen 7 7800X3D | RTX 4070 Super / RX 7900 XT | 32 GB | 12 GB+ | Windows 11 |

---

## 7. Key Takeaways

1. **The median Steam user in November 2026 has an RTX 3060 or RTX 4060, 16 GB RAM, a 1080p display, a 6–8 core CPU, and Windows 11.** This is your "Recommended" spec baseline for most genres.

2. **8 GB VRAM is the current median VRAM tier** (35.01%, though the November 2026 VRAM split is probably affected by a reporting change, see 1.1). Targeting 8 GB as minimum VRAM is appropriate; do not assume 12+ GB is available for your baseline recommended spec.

3. **GTX 10xx / 16xx users still represent ~10% of Steam** via GTX 1650 (2.29%), GTX 1060 (1.37%), GTX 1660 SUPER (1.29%), and others. These GPUs cannot run Hardware Lumen, and Nanite/VSM run but are expensive on them. If you want to support them, plan a Low preset that disables these features.

4. **AMD discrete GPUs are underrepresented on Steam relative to AMD's market share.** A significant portion appears in the generic "AMD Radeon(TM) Graphics" and "AMD Radeon Graphics" catch-all buckets (~3% combined). Per [The FPS Review's April 2026 analysis](https://www.thefpsreview.com/2026/05/02/trends-from-the-april-2026-steam-hardware-survey/), AMD's discrete presence is historically weak on Steam. Test AMD paths carefully despite lower survey representation.

5. **RTX 50 series (Blackwell) is accumulating share.** RTX 5070 (3.68%), RTX 5060 (3.01%), RTX 5060 Ti (2.58%), RTX 5070 Ti (1.85%), RTX 5080 (1.74%). All desktop RTX 50 models combined are at ~13.5% (~17.7% with laptop GPUs) and growing. DLSS 4 Multi Frame Generation is available to these users. Plan for it as an optional enhancement, not a baseline.

6. **1440p is the next battleground.** 22.25% of Steam users are already at 1440p, up 0.43% month-over-month. TSR at Quality mode (67% native) or DLSS Quality render at ~960p → 1440p output is the sweet spot for mid-tier cards at this resolution.

7. **Windows 11 is dominant at 73.17%** and DX12 GPUs at 90.53%. You can safely default to DX12 in your build. A DX11 fallback gains little: only ~0.6% of users report a DX10/DX11-class GPU, and the other 8.90% are in the "DX8 and below" bucket, which is mostly unclassified current GPUs (see 5.4). Keep an SM5 path if you want Intel iGPUs before Arc (~5% of users): they are DX12 GPUs without the SM6.6 atomics that Nanite and VSM need.

---

*Sources: [Steam Hardware & Software Survey November 2026](https://store.steampowered.com/hwsurvey/Steam-Hardware-Software-Survey-Welcome-to-Steam) | [The FPS Review November 2026 Analysis](https://www.thefpsreview.com/2026/12/02/november-steam-survey-the-rtx-5070-breaks-the-tie-and-this-time-simplified-chinese-cant-take-the-credit/) | [The FPS Review April 2026 Analysis](https://www.thefpsreview.com/2026/05/02/trends-from-the-april-2026-steam-hardware-survey/) | [The FPS Review March 2026 Analysis](https://www.thefpsreview.com/2026/04/03/trends-from-the-march-2026-steam-hardware-survey/) | [Wccftech March 2026 Survey Coverage](https://wccftech.com/steam-hardware-survey-march-2026/) | [Windows Forum January 2026 Survey](https://windowsforum.com/threads/january-2026-steam-survey-more-vram-more-ram-1440p-on-the-rise.400066/) | [TweakTown AMD CPU Gain Sept 2025](https://www.tweaktown.com/news/108073/steam-data-shows-pc-gamers-are-choosing-amd-cpus-over-intel/index.html) | [Epic — Hardware and Software Specifications for Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/hardware-and-software-specifications-for-unreal-engine) | [Steam community thread on UE5 SM6 support](https://steamcommunity.com/app/3041230/discussions/0/757304900494414150/) | [Reddit r/unrealengine UE5 hardware thread](https://www.reddit.com/r/unrealengine/comments/16iaovc/minimum_system_requirements_for_running_games_on/)*
