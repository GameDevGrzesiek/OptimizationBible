# UE4 / UE5 Optimization Tools Guide

---

## How to Read This Guide

This guide covers Unreal Engine 4 (4.22–4.27) and Unreal Engine 5 (5.0–5.9; 5.9 was released in December 2026, so advice tagged for it has little production mileage yet). Every tip that differs meaningfully between engine generations is tagged:

- **[UE4 + UE5]** — applies to both engines without significant changes
- **[UE4 only]** — UE4-specific feature or workflow removed or replaced in UE5
- **[UE5 only]** — UE5-exclusive feature not present or experimental in UE4
- **[Deprecated in UE5]** — was standard in UE4, removed or superseded in UE5
- **[UE5.x+]** / **[UE5.x–5.y]** — applies from that version on, or only in that version range; *Beta* / *Experimental* is Epic's own status for the feature

**Profile first.** Every section assumes you have profiling data pointing at the bottleneck. Optimizing without data produces regressions as often as gains.

---

## Table of Contents

- [How to Read This Guide](#how-to-read-this-guide)
- [Tools](#tools)
  - [Console / stat Commands (UE4 + UE5)](#console--stat-commands-ue4--ue5)
  - [View Modes (UE4 + UE5)](#view-modes-ue4--ue5)
  - [Unreal Engine Profiler (Session Frontend) (UE4 + UE5 — Legacy)](#unreal-engine-profiler-session-frontend-ue4--ue5--legacy)
  - [GPU Visualizer (UE4 + UE5)](#gpu-visualizer-ue4--ue5)
  - [Unreal Insights (UE4.23+, primary tool in UE5)](#unreal-insights-ue423-primary-tool-in-ue5)
    - [Setting Up: Server, Client, Trace Files](#setting-up-server-client-trace-files)
      - [UnrealTraceServer, Ports, and Network Captures](#unrealtraceserver-ports-and-network-captures)
      - [File Location, Retention, and On-Disk Size](#file-location-retention-and-on-disk-size)
      - [Late-Attach with Trace.Send and -tracehost=](#late-attach-with-tracesend-and--tracehost)
    - [Trace Channels — The Channel Cheat Sheet](#trace-channels--the-channel-cheat-sheet)
      - [Default Channels](#default-channels)
      - [Memory Channels: Costs and Tradeoffs](#memory-channels-costs-and-tradeoffs)
      - [GPU Channel Limitations](#gpu-channel-limitations)
      - [Custom Channel Creation in C++](#custom-channel-creation-in-c)
      - [The Trace.Enable / Trace.Status / Trace.Stop Workflow](#the-traceenable--tracestatus--tracestop-workflow)
      - [-trace=... Command Line vs In-Editor Toggle](#-trace-command-line-vs-in-editor-toggle)
      - [Bookmark Channel and TRACE_BOOKMARK Macro](#bookmark-channel-and-trace_bookmark-macro)
    - [Capturing Data](#capturing-data)
      - [Editor vs Standalone vs Packaged Test Build Differences](#editor-vs-standalone-vs-packaged-test-build-differences)
      - [The "Always Profile in Test Build" Rule](#the-always-profile-in-test-build-rule)
      - [Targeted Captures with Trace.File / Trace.Stop](#targeted-captures-with-tracefile--tracestop)
      - [Capturing the First 60 Seconds vs Steady-State](#capturing-the-first-60-seconds-vs-steady-state)
      - [Network Captures (Multiple Clients)](#network-captures-multiple-clients)
      - [Late-Attach to Running Instances](#late-attach-to-running-instances)
      - [Trace.RegionBegin / Trace.RegionEnd (UE5.3+) — Tagging Multi-Frame Regions](#traceregionbegin--traceregionend-ue53--tagging-multi-frame-regions)
    - [CPU Insights (Timing Insights)](#cpu-insights-timing-insights)
      - [Reading Flame Graphs](#reading-flame-graphs)
      - [Aggregation Panel, Sorting, and Filters](#aggregation-panel-sorting-and-filters)
      - [Threads View: GameThread, RenderThread, RHIThread, TaskGraph Workers](#threads-view-gamethread-renderthread-rhithread-taskgraph-workers)
      - [Identifying GT-Bound vs RT-Bound vs RHIT-Bound vs GPU-Bound](#identifying-gt-bound-vs-rt-bound-vs-rhit-bound-vs-gpu-bound)
      - [The "Wait for GPU" Trap](#the-wait-for-gpu-trap)
      - [Filtering by Event Name, Regex](#filtering-by-event-name-regex)
      - [Comparing Two Captures Side by Side](#comparing-two-captures-side-by-side)
    - [Adding Your Own Scopes (Instrumentation)](#adding-your-own-scopes-instrumentation)
      - [SCOPE_CYCLE_COUNTER (Stats System)](#scope_cycle_counter-stats-system)
      - [TRACE_CPUPROFILER_EVENT_SCOPE / _SCOPE_STR](#trace_cpuprofiler_event_scope--_scope_str)
      - [SCOPED_NAMED_EVENT — Overhead Warning](#scoped_named_event--overhead-warning)
      - [LLM Tags for Memory: LLM_SCOPE / DECLARE_LLM_MEMORY_STAT](#llm-tags-for-memory-llm_scope--declare_llm_memory_stat)
      - [Custom Counters: TRACE_INT_VALUE / TRACE_FLOAT_VALUE](#custom-counters-trace_int_value--trace_float_value)
      - [Custom Trace Channels in C++ (UE_TRACE_CHANNEL)](#custom-trace-channels-in-c-ue_trace_channel)
    - [Memory Insights (LLM)](#memory-insights-llm)
      - [Enabling Memory Tracing](#enabling-memory-tracing)
      - [LLM Tags Overview](#llm-tags-overview)
      - [Snapshots: Trace.SnapshotFile vs Memreport](#snapshots-tracesnapshotfile-vs-memreport)
      - [Finding Leaks: Comparing Snapshots](#finding-leaks-comparing-snapshots)
      - [The "Asset Memory by Category" View](#the-asset-memory-by-category-view)
    - [Networking Insights](#networking-insights)
      - [Capturing Replication](#capturing-replication)
      - [Packet View, Bunches, RPCs](#packet-view-bunches-rpcs)
      - [Identifying Expensive Replicated Properties](#identifying-expensive-replicated-properties)
      - [Push Model Verification](#push-model-verification)
      - [Iris vs Generic Replication Captures](#iris-vs-generic-replication-captures)
    - [Animation Insights](#animation-insights)
      - [Enabling Animation Insights](#enabling-animation-insights)
      - [Skeletal Animation Cost Analysis](#skeletal-animation-cost-analysis)
      - [Anim Graph Performance](#anim-graph-performance)
    - [GPU Profiling](#gpu-profiling)
      - [Insights GPU Track Limitations](#insights-gpu-track-limitations)
      - [When to Use GPU Visualizer (ProfileGPU) Instead](#when-to-use-gpu-visualizer-profilegpu-instead)
      - [When to Use RenderDoc / PIX / Nsight](#when-to-use-renderdoc--pix--nsight)
      - [Combining Traces (CPU Insights + GPU Visualizer Dump)](#combining-traces-cpu-insights--gpu-visualizer-dump)
    - [Workflow Tricks (The Lesser-Known Stuff)](#workflow-tricks-the-lesser-known-stuff)
      - [Bookmarks for Level Streaming Events / GC Pass](#bookmarks-for-level-streaming-events--gc-pass)
      - [Auto-Trace on Startup with -trace=... and -statnamedevents](#auto-trace-on-startup-with--trace-and--statnamedevents)
      - [Headless Server Traces in CI/CD](#headless-server-traces-in-cicd)
      - [Symbol Resolution for Shipping Builds](#symbol-resolution-for-shipping-builds)
      - [The -statnamedevents Command Line Flag — Shipping-Friendly Named Events](#the--statnamedevents-command-line-flag--shipping-friendly-named-events)
      - [Trace Size Management](#trace-size-management)
      - [Filtering Noise: Hiding TaskGraph Workers and RHIThread](#filtering-noise-hiding-taskgraph-workers-and-rhithread)
      - [Insights "Live" Mode for Real-Time Monitoring](#insights-live-mode-for-real-time-monitoring)
      - [The Hidden CSV Export for Spreadsheet Analysis](#the-hidden-csv-export-for-spreadsheet-analysis)
    - [Common Pitfalls](#common-pitfalls)
      - [Profiling in Editor Instead of Test Build](#profiling-in-editor-instead-of-test-build)
      - [Forgetting to Enable Channels Before Trace Start](#forgetting-to-enable-channels-before-trace-start)
      - [GPU Track Empty — DX12 Driver / Vendor Mismatch Issues](#gpu-track-empty--dx12-driver--vendor-mismatch-issues)
      - [Symbol Resolution Failing in Shipping](#symbol-resolution-failing-in-shipping)
      - [Insights Crash on Huge Traces — Chunking Captures](#insights-crash-on-huge-traces--chunking-captures)
      - [Confusing GPU Duration with Frame Time](#confusing-gpu-duration-with-frame-time)
    - [Quick Reference: CVars and Command Lines](#quick-reference-cvars-and-command-lines)
      - [Essential Launch Arguments](#essential-launch-arguments)
      - [Key Console Commands](#key-console-commands)
      - [Instrumentation Macro Cheat Sheet](#instrumentation-macro-cheat-sheet)
      - [Build Configuration Profiling Capability](#build-configuration-profiling-capability)
  - [CSVtoSVG Tool (UE4 + UE5)](#csvtosvg-tool-ue4--ue5)
  - [RenderDoc / PIX / NSight (UE4 + UE5)](#renderdoc--pix--nsight-ue4--ue5)
  - [GPU Profiling & Debugging Field Tips (UE4 + UE5)](#gpu-profiling--debugging-field-tips-ue4--ue5)
  - [Build Configurations (UE4 + UE5)](#build-configurations-ue4--ue5)
  - [LLM (Low-Level Memory Tracker) (UE4.18+ expanded in UE5)](#llm-low-level-memory-tracker-ue418-expanded-in-ue5)
- [Prerequisites for Checkups](#prerequisites-for-checkups)
- [Basic Checkup List (UE4 + UE5)](#basic-checkup-list-ue4--ue5)
- [Advanced Checkup List (UE4 + UE5)](#advanced-checkup-list-ue4--ue5)

---

## Tools

### Console / `stat` Commands **(UE4 + UE5)**

Always run `stat unit` first. It tells you which thread is over budget.

| Command | What It Shows |
|---|---|
| `stat none` | Clears all active stat overlays |
| `stat fps` | Frame time and FPS counter |
| `stat unit` | Game / Draw / GPU / RHIT thread times — primary bottleneck identifier. **[UE5.6+]** also shows the current render resolution; **[UE5.8+]** adds VRAM used/budget on discrete GPUs |
| `stat unitgraph` | Rolling time-series graph of all thread times |
| `stat game` | Gameplay costs on the Game Thread: tick queueing, actor spawning, component moves, overlaps |
| `stat tickgroups` | Game Thread tick group breakdown |
| `stat scenerendering` | Draw call count, primitive count, mesh draw commands |
| `stat gpu` | GPU pass breakdown (no setup needed; `r.GPUStatsEnabled`, on by default, is **[removed in UE5.8]**) |
| `stat particles` | Cascade particle system CPU budget; for Niagara use `stat niagara` and `stat niagaraoverview` |
| `stat hitches` | Flags frames above hitch threshold (`t.HitchFrameTimeThreshold`, default 60 ms) |
| `stat namedevents` | Enables runtime named event instrumentation |
| `stat memory` | High-level memory category totals |
| `stat streaming` | Texture and mesh streaming status |
| `stat streamingdetails` | Detailed streaming pool breakdown |
| `viewmode shadercomplexity` | View mode, not a stat — see View Modes section |
| `NaniteStats` **[UE5 only]** | Nanite cluster/triangle/instance stats on screen (`NaniteStats list` for other raster passes, `NaniteStats off` to hide) |
| `stat nanite` **[UE5 only]** | Nanite raster/shading bin counts and culling contexts |
| `r.LumenScene.DumpStats 1` **[UE5 only]** | Writes surface cache usage and Lumen scene size to the log once (there is no `stat lumen`; pass costs are in `stat gpu`) |
| `r.Shadow.Virtual.ShowStats 1` **[UE5 only]** | VSM page statistics on screen (there is no `stat virtualshadowmaps`; the CVar is named `r.Shadow.Virtual.Stats.Visible` in **[UE5.7+]**) |
| `stat d3d12raytracing`; **[UE5.5+]** also `stat raytracinggeometry` | Ray tracing pipelines, acceleration structure counts and geometry (when RT enabled) |
| `stat initviews` | Visibility culling stats: frustum, occlusion, precomputed |
| `ProfileGPU` | One-frame GPU pass breakdown (or Ctrl+Shift+,): prints to the Output Log and opens the GPU Visualizer window (`r.ProfileGPU.ShowUI`, on by default; the window is missing only in UE5.6.0) |
| `Memreport -full` | Dumps `.memreport` to `Saved/Profiling/MemReports/` |
| `obj list` | Lists all loaded UObjects by class with memory |

**`ShowFlag` commands** — prefix with `show` to toggle individual rendering features:
```
show StaticMeshes
show SkeletalMeshes
show Particles
show Decals
show Translucency
show LOD
show Bounds
show Collision
show LightComplexity
show ShaderComplexity
```

---

### View Modes **(UE4 + UE5)**

Access via the Viewport dropdown (Lit → select mode) or the `viewmode` console command.

| View Mode | Purpose |
|---|---|
| Lit | Default final frame |
| Unlit | Removes lighting cost — shows pure material shading |
| Wireframe | Polygon density visualization |
| Shader Complexity | Shader instruction cost per pixel (green = cheap, red = expensive) |
| Quad Overdraw | Overdraw of shaded quads — high values = fill rate bottleneck |
| Light Complexity | Number of lights affecting each pixel |
| LOD Coloration | Visualize active LOD per mesh |
| Nanite Visualization → Overdraw **[UE5 only]** | Nanite overdraw (white/yellow = expensive layers) |
| Nanite Visualization → Triangles **[UE5 only]** | Triangle density per screen area |
| Nanite Visualization → Clusters **[UE5 only]** | Cluster allocation visualization |
| Lumen → Surface Cache **[UE5 only]** | Pink = no coverage; yellow = culled |
| `r.Lumen.Visualize.CardPlacement 1` (CVar, not a view mode) **[UE5 only]** | Lumen card placement debug |
| Virtual Shadow Map → Cached Page **[UE5 only]** | Green = cached, red = uncached, blue = only the static page is cached |
| Substrate Visualization **[UE5.3+ only]** | Substrate material layer breakdown |

---

### Unreal Engine Profiler (Session Frontend) **(UE4 + UE5 — Legacy)**

The Session Frontend (`Window > Developer Tools > Session Frontend`) includes a CPU profiler with flame graph, stat capture, and remote session support. In UE5 this tool is superseded by Unreal Insights: it is deprecated since UE5.0, compiled out by default in **[UE5.3–5.6]** (unless you build with `UE_DEPRECATED_PROFILER_ENABLED=1`) and **[removed in UE5.7]**. The Session Frontend profiler requires a networked editor session; it cannot profile standalone packaged builds. Use it only if Insights is unavailable or for quick in-editor investigations. For any serious performance work, use Unreal Insights.

---

### GPU Visualizer **(UE4 + UE5)**

Open with `ProfileGPU` console command or `Ctrl+Shift+,`. Displays GPU time per render pass in a hierarchical tree. Key passes to examine:

- `ShadowDepths` — shadow map rendering (most often the culprit in complex scenes)
- `BasePass` — G-buffer fill
- `Translucency` — translucent geometry rendering
- `PostProcessing` — post-process stack
- `Nanite` **[UE5 only]** — Nanite rasterize, classify, shadow depth passes
- `Lumen` **[UE5 only]** — screen probe gather, reflections, surface cache updates

The Duration column can be shown in microseconds, milliseconds or seconds. UE5.6 unified the GPU Profiler — `stat gpu`, `ProfileGPU`, and Insights GPU track now share the same instrumentation stream. The GPU Visualizer window is missing in UE5.6.0; from UE5.6.1 it is back but shows only the graphics queue, while the Output Log also lists the compute queues. **[UE5.8+]** the log includes graphics-pipe wait times, and `r.ProfileGPU.TableFormatting 0` switches it to plain indentation.

**GPU pass → likely problem reference** *(contributed by [Radosław Paszkowski](https://www.linkedin.com/in/rpaszkowski/); see also his LinkedIn posts on [UE5 optimization findings](https://www.linkedin.com/posts/rpaszkowski_while-optimizing-several-ue5-games-i-saw-ugcPost-7457688771589799936-07ac/) and [a common Unreal mistake](https://www.linkedin.com/posts/rpaszkowski_theres-one-simple-mistake-in-unreal-that-ugcPost-7419831119929487360-rM_R/))*

The main `stat gpu` / `ProfileGPU` passes that most often cause problems during optimization (Nanite omitted — when optimizing, it is often disabled entirely):

| Pass | Potential problem |
|---|---|
| Prepass + Render Velocities | Too much geometry. Complex vertex shader (WPO). |
| Composition BeforeBasePass | Many complex Decals. |
| BasePass | Too much geometry. Complex pixel shader. |
| Postprocessing | Custom post-processes are the usual suspect; otherwise too many post-processes or bad settings. |
| LumenReflections | Too many objects with low roughness. Check `r.Lumen.Reflections.MaxRoughnessToTrace`. |
| LumenScreenProbeGather | Radiance cache settings too high. |
| Translucency | Too much translucency. Reduce the count or move translucency to a different point in the rendering pipeline (before the upscaler). |
| Niagara GPU Simulation | Too many particles or particles too complex. |
| Lights | Too many lights or reflection captures. |
| ShadowDepths + Shadows | Too many shadow-casting lights and too many shadow-casting objects. Attenuation too large on lights (better to uncheck `Use Inverse Squared Falloff`). VSM invalidations coming from WPO or Skeletal Meshes. |
| Composition PreLighting | If expensive, it's mostly Decals with AO and/or Emissive (**IMPORTANT!** Static Switches don't help here — decals still render in this pass as long as *anything* is connected to AO or Emissive). |
| SubsurfaceScattering | Expensive SSS — reduce the number of objects with SSS or lower the settings. |
| Translucent Lighting | Many lights with Translucent Lighting, or the Translucency Lighting Volume resolution setting. |
| Volumetric Fog | Fog grid too dense. Check `r.VolumetricFog.GridPixelSize` and `r.VolumetricFog.GridSizeZ`. |
| Reflections | High number of Reflection Capture actors. |
| Screen Space Reflections | SSR settings too high. |
| RayTracingDynamicGeometry + Scene | Too much geometry included in RT — exclude everything unnecessary from RT. Additionally, WPO+RT goes through a worse pass, so avoid it (SkinCache is better in that case). |
| TAA/TSR/Upscalers | Sometimes they are just expensive, but often the settings/presets can be tuned down — check the documentation. |
| InitViews + Occlusion Tests | Too many objects / too much geometry. |

For capture-level debugging, enable the **RenderDoc** plugin (restart required; from **[UE5.2+]** it is on by default, but loads only if you launch with `-AttachRenderDoc` or turn on `renderdoc.AutoAttach` in the plugin settings), then use the RenderDoc toolbar button to capture a frame. RenderDoc exposes per-draw-call shaders, resource states, and timing unavailable from the in-engine visualizer. With D3D12, set `r.ShowMaterialDrawEvents 0` before capturing to eliminate GPU marker overhead from skewing timing ([AMD GPUOpen — Unreal Engine Performance Guide](https://gpuopen.com/learn/unreal-engine-performance-guide/)).

**Alternatives [UE4 + UE5]:**
- PIX (Microsoft) — D3D12 captures, GPU timeline, shader debugging
- NSight (NVIDIA) — deep shader and warp-level profiling
- Radeon GPU Profiler (AMD) — pipeline stall visualization

---

### Unreal Insights **(UE4.23+, primary tool in UE5)**
Unreal Insights is not just a viewer for frame times. It is a post-mortem analysis system built on a streaming binary protocol called Trace, which records structured events into `.utrace` files that can be analyzed offline or in real time. Unlike the classic `stat` system — which paints numbers onto the viewport and is limited to Development builds — Insights is available in every configuration including Test, and up to UE5.4 can be enabled in Shipping with a single define (**[UE5.5+]** blocks full tracing in Shipping with a `static_assert`; only an experimental minimal trace is allowed there. **[UE5.7+]** You can bypass the check by defining `UE_TRACE_FULL_SHIPPING_ENABLED_UNSUPPORTED`, at your own risk). For an indie team shipping on Steam, that distinction matters enormously: your published build and your profiling build can be nearly identical.

The architecture separates concerns cleanly. A lightweight runtime component (TraceLog) emits binary events over a TCP connection or directly to disk with minimal overhead. A separate process, `UnrealTraceServer`, records and stores those events. The Insights frontend application reads stored sessions and renders the analysis UI. This means your game instance, your profiling data store, and your analysis tool can all run on different machines — critical for headless server profiling in CI/CD pipelines.

The core workflow is: identify which thread or category is over budget using `stat unit` in-game, then open Insights to understand *why*. Insights gives you a full flame graph, allocation stacks, replication packet contents, and animation graph state — none of which are visible from `stat unit` alone. The payoff of learning the tool well is that many "mysterious" frame spikes are diagnosed in minutes rather than hours.

A critical philosophical point that experienced developers emphasize: [Unreal Fest 2024 speaker Jake Simpson](https://www.youtube.com/watch?v=KxREK-DYu70) and the [Epic Technical Developer Relations team](https://www.youtube.com/watch?v=C-AjCqjKRSs) both stress that you should always profile in a Test build, never in the Editor. The Editor imposes a 3× to 4× overhead on the Game Thread compared to a standalone packaged binary. Any optimization decision made from Editor numbers is unreliable.

---

#### Setting Up: Server, Client, Trace Files

##### UnrealTraceServer, Ports, and Network Captures

The Unreal Trace Server (`UnrealTraceServer.exe`, located in `Engine/Binaries/Win64`) is a headless process with two components: the Trace Recorder, which listens on TCP port **1981** for incoming trace streams from game instances; and the Trace Store, which watches a folder on disk and exposes stored sessions to the Insights frontend via TCP port **1989**. The Insights frontend itself connects to port **1985** on the game instance when performing a live "late connect." These three ports serve entirely different roles, and confusing them is a common source of connection failures ([Epic DevCom — Connecting Unreal Insights to a remote trace server](https://forums.unrealengine.com/t/connecting-unreal-insights-to-a-remote-trace-server/2662205)).

To start the server manually:

```ini
Engine\Binaries\Win64\UnrealTraceServer.exe
```

The server stores its configuration and log files at `%LOCALAPPDATA%\UnrealEngine\Common\UnrealTrace` on Windows, and `~/UnrealEngine/UnrealTrace` on macOS/Linux. You can redirect where trace files land by opening Insights, clicking the "Manage store settings" dropdown, and using "Set Trace Store directory." The old directory is automatically added as a watch folder, so existing sessions remain accessible ([Epic Unreal Insights docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-insights-in-unreal-engine)).

For multi-machine setups — a common pattern when profiling a dedicated server — run `UnrealTraceServer.exe` on your analysis PC, then pass the address of that PC to the game instance (the port is always 1981 in UE5, 1980 in UE4; only **[UE5.6+]** also accepts `host:port`):

```ini
YourServer-Win64-Test.exe -tracehost=192.168.1.100
```

The server instance sends trace data to port 1981 on the analysis PC. The Insights frontend running on the analysis PC sees the session appear in the browser automatically. On Windows, when the game instance runs on the same machine, `-tracehost` is often omitted because auto-discovery handles it — but always specify it explicitly for Linux and Mac game clients.

##### File Location, Retention, and On-Disk Size

Trace files are written to the Trace Store directory by default. A typical CPU+GPU capture of a 60-second play session can range from 50 MB (minimal channels) to over 1 GB (full CPU + memory + named events). The companion `.ucache` file in the same directory stores resolved symbol data and is regenerated on demand. You can safely delete `.ucache` files; they are rebuilt the next time you open the trace. Do not delete `.utrace` files unless you are certain you no longer need them — there is no undo.

To cap trace size during automated CI captures, use a duration-bounded capture:

```ini
-trace=cpu,frame,gpu,bookmark -tracefile=C:\Traces\build_1234.utrace
```

Then issue `Trace.Stop` from a console command triggered at a known frame count, or launch with `-seconds=N`, which exits the game after N seconds (`-benchmarkseconds=N` is only read together with `-benchmark`; `-ExitAfterCsvProfiling` belongs to CSV captures started with `-csvCaptureFrames=N`) ([Intel UE5 Optimization Guide Chapter 2](https://www.intel.com/content/www/us/en/developer/articles/technical/unreal-engine-optimization-chapter-2.html)).

##### Late-Attach with `Trace.Send` and `-tracehost=`

If you forgot to start a trace before launching a game instance, you can attach without restarting. From the in-game console, run (**[UE5 only]**, UE4.27 has no `Trace.Send`):

```
Trace.Send 127.0.0.1 cpu,frame,gpu,bookmark
```

This tells the already-running instance to begin emitting the specified channels to the local trace server. The trace will start from the current moment — you cannot retroactively recover pre-attach data. For a game already running on a remote machine, replace `127.0.0.1` with the IP of the machine running `UnrealTraceServer.exe`. The alternative to late-attach is to always launch with `-trace=` on the command line, which begins tracing from process startup ([Unreal Engine Community Wiki — Profiling with Unreal Insights](https://unrealcommunity.wiki/profiling-with-unreal-insights-ilad24y4)).

---

#### Trace Channels — The Channel Cheat Sheet

##### Default Channels

When you pass `-trace` on the command line without channel arguments, or click "Start Trace" from the editor status bar without customization, the engine uses the "default" channel set. In UE5 this is `cpu`, `gpu`, `frame`, `log` and `bookmark`, plus `screenshot` **[UE5.2+]** and `region` **[UE5.3+]**. It does not include `counters`, `memory`, `net`, or `animation` by default — those require explicit opt-in. The difference between minimal and full traces is an order of magnitude in both overhead and file size.

| Channel | What it captures | Relative overhead |
|---------|-----------------|-------------------|
| `cpu` | CPU timing events (scoped timers) | Low |
| `frame` | Frame begin/end markers | Minimal |
| `bookmark` | Named bookmarks from `TRACE_BOOKMARK` | Minimal |
| `counters` | Integer/float counter time series | Low |
| `log` | UE log output | Low |
| `gpu` | GPU hardware timestamps (DX11/DX12/Vulkan) | Low–Medium |
| `loadtime` | Asset loading durations | Low |
| `rendercommands` | Render command buffer | Medium |
| `rhicommands` | RHI command buffer events | Medium |
| `object` | UObject create/destroy events | Medium |
| `net` | Network replication packets | Medium (with `-NetTrace=1`) |
| `animation` | Animation graph state and poses (**[UE5.4+]** not in Test builds) | Medium–High |
| `memory` | Full allocation trace (all allocs/frees) | **Very High** |
| `assetmetadata` **[UE5.1+]** | Asset name metadata for memory | Medium |
| `task` | Task Graph scheduling and dependencies | Medium |

Presets you can use in place of a list: `default`; `memory` (= `memtag,memalloc,callstack,module`); `memory_light` **[UE5.5+]** (= `memtag,memalloc`, no callstacks); and from `[Trace.ChannelPresets]` in `BaseEngine.ini`: `rendering`, `loading` **[UE5.4+]**, `taskgraph` and `contextswitching` **[UE5.5+]**. Add your own presets to that section in `DefaultEngine.ini`.

([Unreal Engine Community Wiki](https://unrealcommunity.wiki/profiling-with-unreal-insights-ilad24y4); [Intel UE5 Profiling Fundamentals](https://www.intel.com/content/www/us/en/developer/articles/technical/unreal-engine-optimization-profiling-fundamentals.html))

##### Memory Channels: Costs and Tradeoffs

Memory profiling has three levels of depth, each with increasing overhead:

- **`memtag`** (enabled via `-trace=default,memtag` or the `memory` channel group): Captures per-LLM-tag totals at frame granularity. Suitable for tracking broad memory categories over time. Minimal runtime cost, but compiled out of Shipping, and before UE5.6 also out of Test unless you add `ALLOW_LOW_LEVEL_MEM_TRACKER_IN_TEST=1` to your `.Target.cs`.

- **`memory`** (full allocation trace): Captures every `malloc`, `realloc`, and `free` with a call stack. This is essential for leak hunting but adds significant CPU overhead and generates traces that can exceed 10 GB for long sessions. The `MarkerSamplePeriod` constant in `MemoryTrace.cpp` (engine rebuild needed) defaults to emitting a timestamp every 4096 allocation/free events; set it to 0 for per-event granularity (much larger files) ([Epic Memory Insights docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/memory-insights-in-unreal-engine)).

- **`assetmetadata`**: Works alongside `memory` to attach asset package names to allocations. Required for the "Asset (Package)" grouping preset in Memory Insights. Combined command line: `-trace=default,memory,metadata,assetmetadata`.

The memory trace channel **must be active from process start** — you cannot retroactively capture allocation history by late-attaching the memory channel. Plan ahead and always pass it on the command line if you intend to do memory analysis.

##### GPU Channel Limitations

The `gpu` channel captures GPU hardware timestamps and requires an RHI with timestamp query support (D3D11, D3D12 or Vulkan). A common gotcha: on some NVIDIA and AMD driver versions, the GPU track appears empty or shows only a flat line. If the GPU track is missing, check that the `gpu` channel is enabled, that your driver supports timestamp queries, and that you are running a Test or Development build (not Editor-only PIE). As of UE 5.6, GPU profiling in Insights was substantially improved with the GPU Profiler 2.0, which unifies `stat gpu`, `ProfileGPU`, and Insights GPU data into a single stream ([Tom Looman — UE 5.6 Performance Highlights](https://tomlooman.com/unreal-engine-5-6-performance-highlights/)).

##### Custom Channel Creation in C++

You can gate your custom trace events behind a named channel. Declare a channel in a header:

```cpp
// MyModule.h
UE_TRACE_CHANNEL_EXTERN(MyGameChannel, MYGAME_API);  // your own module's API macro
```

Define it in the corresponding `.cpp`:

```cpp
// MyModule.cpp
UE_TRACE_CHANNEL_DEFINE(MyGameChannel);
```

Or for module-private use, just declare and define together in one `.cpp`:

```cpp
UE_TRACE_CHANNEL(MyGameChannel);
```

Channels are disabled by default. Enable at runtime:

```
Trace.Enable MyGameChannel
```

Or on the command line:

```ini
-trace=cpu,frame,MyGameChannel
```

Events can be gated on multiple channels simultaneously using bitwise OR: `UE_TRACE_LOG(MyLogger, MyEvent, MyGameChannel|CpuChannel)` emits only if both channels are active ([Epic Developer Guide to Tracing](https://dev.epicgames.com/documentation/en-us/unreal-engine/developer-guide-to-tracing-in-unreal-engine)).

##### The `Trace.Enable` / `Trace.Status` / `Trace.Stop` Workflow

The three most useful Trace console commands during a live session (**[UE5 only]**; UE4.27 has just `Trace.Start`, which records to a file, and `Trace.Stop`):

```
Trace.Status            — prints which channels are active and where data is going
Trace.Enable gpu,loadtime — enables additional channels on an already-running trace (memory channels are startup-only and get rejected)
Trace.Stop              — finalizes and closes the trace file
```

Use `Trace.Status` first whenever Insights shows an empty or unexpected trace — it reveals whether the instance is connected to a store and which channels are emitting. `Trace.Stop` is safe to call at any time; it does not crash the game instance and leaves the file in a valid, analyzable state.

##### `-trace=...` Command Line vs In-Editor Toggle

The command line argument is evaluated at startup before any gameplay systems initialize, making it the correct place to specify channels that must be active from frame zero (especially `memory` and `loadtime`). The in-editor toggle via the status bar toolbar widget in UE5 starts the trace after the editor is already running — fine for CPU timing investigations, but will miss any allocations that occurred during module loading. For packaged builds, always use the command line or the `-ExecCmds="Trace.File default"` pattern if you want to defer the trace start. `-ExecCmds` splits on commas, so pass a channel preset there, not a comma-separated list.

##### Bookmark Channel and `TRACE_BOOKMARK` Macro

Bookmarks are zero-overhead markers that appear as vertical lines in the Timing Insights timeline. They are invaluable for correlating gameplay events ("player crossed checkpoint", "GC pass started", "level stream completed") with timing data:

```cpp
TRACE_BOOKMARK(TEXT("LevelStream::StartLoad::%s"), *LevelName.ToString());
```

The `bookmark` channel carries these events and has near-zero overhead. A community-recommended pattern from [Reddit r/unrealengine](https://www.reddit.com/r/unrealengine/comments/1cacdpe/best_resource_for_learning_how_to_use_and/) is to add bookmarks at every major game state transition so that when you see a spike in a trace, you can immediately identify which phase of gameplay it belongs to. **[UE5.8+]** You can also add annotations (point, range or event) afterwards inside Insights; they are saved in a sidecar `.ini` file you can share with the team.

---

#### Capturing Data

##### Editor vs Standalone vs Packaged Test Build Differences

This is not a stylistic preference — it is the most impactful decision in your profiling workflow. The Editor runs additional subsystems (content browser, level viewport, undo history, property details panels) that consume Game Thread cycles independently of your game code. Measurements taken in Editor PIE can be 2× to 4× slower than in a packaged standalone build. [Jake Simpson at Unreal Fest 2024](https://www.youtube.com/watch?v=KxREK-DYu70) documented a concrete case: a project showed 15 ms Game Thread time in Editor PIE and only 4 ms in a standalone build.

The correct build hierarchy for profiling, from least accurate to most accurate:

1. Editor PIE — only for rapid iteration and catching obvious regressions
2. Standalone launch (Play > Standalone Game in UE5) — removes some editor overhead, but still runs with Development optimizations
3. Development packaged build — full packaged build, Development config, all optimizations enabled
4. **Test packaged build** — identical to Shipping in terms of optimizations, but Insights works, and stat named events and logging can be switched on (see below); this is the gold standard

##### The "Always Profile in Test Build" Rule

Test builds strip out STATS groups, debug draw calls, and PIE bookkeeping but retain the trace infrastructure. You need a source-built engine for this: the Epic Games Launcher version cannot build the Test configuration, so with it use a packaged Development build instead. To enable additional profiling features in your `.Target.cs`:

```cpp
bool bIsTest = Target.Configuration == UnrealTargetConfiguration.Test;
if (bIsTest)
{
    bAllowProfileGPUInTest = true;          // ProfileGPU and GPU markers; UE5.3+ (older: add the define ALLOW_PROFILEGPU_IN_TEST=1)
    bUseLoggingInShipping = true;           // enables log-to-file
    // The next two are already the default in Test from UE5.7
    GlobalDefinitions.Add("ENABLE_STATNAMEDEVENTS=1");
    GlobalDefinitions.Add("ENABLE_STATNAMEDEVENTS_UOBJECT=1");
    // Optional: full LLM in Test (already the default from UE5.6)
    // GlobalDefinitions.Add("ALLOW_LOW_LEVEL_MEM_TRACKER_IN_TEST=1");
}
```

([Intel UE5 Profiling Fundamentals](https://www.intel.com/content/www/us/en/developer/articles/technical/unreal-engine-optimization-profiling-fundamentals.html))

##### Targeted Captures with `Trace.File` / `Trace.Stop`

For steady-state profiling of a specific gameplay moment, use the console to start and stop the trace around the relevant window rather than recording from startup. No Insights connection is needed (the Connection tab starts a trace of its own, and a second start then fails with "already tracing"). Confirm with `Trace.Status` that nothing is being traced yet, then:

```
Trace.File cpu,frame,gpu,bookmark   // Trace.Start is the older name, deprecated since UE5.0
// ... play the scenario you want to profile ...
Trace.Stop
```

This produces a small, focused trace that is much faster to analyze than a 10-minute session dump. For automated testing, drive this via `-ExecCmds`:

```ini
# -ExecCmds splits on commas: use a channel preset, and give the path to Trace.File instead of -tracefile=
YourGame-Win64-Test.exe -ExecCmds="Trace.File C:/Perf/focused.utrace default"
```

##### Capturing the First 60 Seconds vs Steady-State

The first 60 seconds of a session include asset streaming, shader compilation flushes, and initial GC passes that will not represent steady-state behavior. For performance optimization work, target steady-state: load the level, wait for streaming to settle, then start the trace. For load-time and hitching investigations, start the trace from process startup using `-trace=loadtime,cpu,frame,bookmark` to capture the full initialization sequence.

##### Network Captures (Multiple Clients)

Launch each game instance (server and clients) with the net trace parameters, pointing at a shared trace server:

```ini
YourServer-Win64-Test.exe -trace=net -NetTrace=1 -tracehost=192.168.1.100
YourClient-Win64-Test.exe -trace=net -NetTrace=1 -tracehost=192.168.1.100
```

Each instance creates a separate `.utrace` file in the store. In the Networking Insights tab, the "Game Instance" dropdown lets you switch between server and client views, and the "Connection" dropdown selects specific connections ([Epic Networking Insights docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-insights-in-unreal-engine)).

##### Late-Attach to Running Instances

From the Insights frontend: Connection tab → enter the game instance IP and port 1985 → Connect. The session appears in the session browser with a "LIVE" badge. Channel selection at this point only captures data from the moment of connection onward. This workflow is useful for profiling production builds that are already running, or for server farms where you do not control the launch parameters ([Epic DevCom forum](https://forums.unrealengine.com/t/connecting-unreal-insights-to-a-remote-trace-server/2662205)).

##### Trace.RegionBegin / Trace.RegionEnd (UE5.3+) — Tagging Multi-Frame Regions

Regions mark a named span that can cross frame boundaries and appear as a dedicated track in Timing Insights. This is useful for tagging specific scenarios (a combat encounter, a level stream) for later comparison (the console commands need **[UE5.5+]**):

```
Trace.RegionBegin BossArena
// ... play through the boss encounter ...
Trace.RegionEnd BossArena
```

In C++:

```cpp
uint64 RegionId = TRACE_BEGIN_REGION_WITH_ID(TEXT("BossArena"));
// ... work ...
TRACE_END_REGION_WITH_ID(RegionId);
```

In Blueprints: "Trace Mark Region Start" / "Trace Mark Region End" nodes. Regions need the `region` channel **[UE5.3+]** (part of the default preset). The `Trace.RegionBegin` / `Trace.RegionEnd` console commands and the `_WITH_ID` macros need **[UE5.5+]**; UE5.3–5.4 only have `TRACE_BEGIN_REGION(Name)` / `TRACE_END_REGION(Name)`. **[UE5.6+]** the C++ macros take an optional second parameter, a category you can filter and group by in Insights. Regions are especially powerful for automated comparison: the Insights CLI can export timer statistics scoped to a named region:

```ini
UnrealInsights.exe -AutoQuit -NoUI -OpenTraceFile="capture.utrace" ^
  -ExecOnAnalysisCompleteCmd="TimingInsights.ExportTimerStatistics results.csv -region=BossArena -threads=GPU*"
```

([Intel UE5 Optimization Guide Chapter 2](https://www.intel.com/content/www/us/en/developer/articles/technical/unreal-engine-optimization-chapter-2.html))

---

#### CPU Insights (Timing Insights)

##### Reading Flame Graphs

The Timing panel is the core of CPU Insights. It shows horizontal bars for each thread, stacked vertically, where each bar represents a named scope and its width represents duration. You read it left-to-right (time), top-to-bottom (nesting depth). A wide parent bar with one narrow child means the work is spread across many anonymous calls that are not individually instrumented — a signal to add more `TRACE_CPUPROFILER_EVENT_SCOPE` markers. A wide parent bar with one child that is nearly as wide means a single bottleneck function.

The Frame panel at the top shows every frame as a colored bar: green up to 16.7 ms, yellow up to 33.3 ms, red above that. These are 60/30 FPS defaults, not your project's budget; **[UE5.5+]** right-click the panel → Setup Thresholds to change them. Click a spike to zoom the Timing panel to that frame. This is the correct entry point for every profiling session: find the worst frames first, not the most recent frames.

##### Aggregation Panel, Sorting, and Filters

The Timers tab below the flame graph aggregates all scope instances across the selected time range. The columns are: Name, Count (instances), Inclusive Time (total wall time including children), and Exclusive Time (time spent only in this scope, not children). Sort by Exclusive Time to find the single most expensive function. Sort by Count to find code that runs unexpectedly many times per frame. The Callers/Callees panel shows the call hierarchy for the selected timer, which helps trace back from a symptom (an expensive function) to a root cause (the caller that invokes it too frequently).

##### Threads View: GameThread, RenderThread, RHIThread, TaskGraph Workers

A typical UE5 game produces dozens of threads in the trace. The actionable ones are:

- **GameThread** — executes actor ticks, Blueprints, physics, input, networking receive. This is where most gameplay code runs.
- **RenderThread** — builds render commands, submits draw calls, drives Lumen and Nanite CPU-side work. In UE5, this is often the thread that bottlenecks with complex scenes.
- **RHIThread** — translates Unreal's render commands into D3D12/Vulkan API calls. On modern hardware this is pipelined; stalls here indicate command buffer management issues.
- **TaskGraph workers** — labeled `Foreground Worker` / `Background Worker` in UE5 (`TaskGraphThread*` in UE4), used for async tasks like animation updates, physics cloth, and Niagara.

The filter icon in the Timing panel lets you show/hide individual thread tracks. For Game Thread analysis, hide everything else — the visual noise from dozens of TaskGraph threads makes the Game Thread nearly invisible by default ([Unreal Fest 2024 — Optimizing the Game Thread](https://www.youtube.com/watch?v=KxREK-DYu70)).

##### Identifying GT-Bound vs RT-Bound vs RHIT-Bound vs GPU-Bound

Use `stat unit` in-game first. The readout shows:

| `stat unit` line | Over budget means |
|-----------------|------------------|
| `Frame` | Longest of all threads |
| `Game` | Game Thread bottleneck |
| `Draw` | Render Thread bottleneck |
| `GPU` | GPU bottleneck |
| `RHIT` | RHI Thread bottleneck |

In Insights, confirm by looking at which thread's bar extends furthest to the right before the next frame marker. The thread that causes the frame to miss budget is the one you optimize.

##### The "Wait for GPU" Trap

The most common misdiagnosis in UE5 profiling: the Render Thread has a long idle period labeled `WaitForGPU` or similar, and developers conclude that the Render Thread is underutilized. In reality, this means the GPU is the bottleneck and the Render Thread is stalled waiting for the GPU to finish the previous frame before it can submit new work. The Render Thread is not slow — it is fast enough to outrun the GPU. The correct fix is to reduce GPU workload (shadows, resolution, draw calls), not to optimize Render Thread code. The [Mastering Performance Analysis with Unreal Insights talk at Unreal Fest Bali 2025](https://www.youtube.com/watch?v=HQLYkwoDoT4) explicitly covers this pattern.

##### Filtering by Event Name, Regex

In the Timers tab search box, type a partial name to filter the list. The search supports substring matching. For flame graph filtering, use the Timing view's **Quick Find...** command (Ctrl+F), which finds or filters events by timer name and other conditions. This is useful when looking for all instances of a specific Blueprint function across the entire session.

##### Comparing Two Captures Side by Side

Insights does not natively support side-by-side comparison within the same window, but you can open two separate Insights windows (launch `UnrealInsights.exe` twice) and load different `.utrace` files into each. Alternatively, use the CLI export with `TimingInsights.ExportTimerStatistics` for both files and compare the CSV output in a spreadsheet — this is the most reliable method for A/B comparisons after a code change ([Intel UE5 Optimization Guide Chapter 2](https://www.intel.com/content/www/us/en/developer/articles/technical/unreal-engine-optimization-chapter-2.html)).

---

#### Adding Your Own Scopes (Instrumentation)

##### SCOPE_CYCLE_COUNTER (Stats System)

The classic instrumentation macro, part of the Stats System. Requires a prior declaration and shows up in the in-game `stat` overlay. It reaches Insights only when named events are on (`-statnamedevents` or `stat namedevents`) together with the `cpu` channel:

```cpp
// At file scope
DECLARE_CYCLE_STAT(TEXT("GetModuleByClass"), STAT_GetModuleByClass, STATGROUP_MyGame);

// In the function
void AMyShip::GetModuleByClass(...)
{
    SCOPE_CYCLE_COUNTER(STAT_GetModuleByClass);
    // ... work ...
}
```

Stats are stripped in Test and Shipping builds by default. They are good for developer-visible metrics that the whole team can see with `stat MyGame` in the viewport. However, the Stats System has more overhead than the Trace-native macros below ([Tom Looman — Adding Counters & Traces](https://tomlooman.com/unreal-engine-profiling-stat-commands/)).

##### TRACE_CPUPROFILER_EVENT_SCOPE / _SCOPE_STR

The preferred modern approach for custom Insights scopes. Lower overhead than the Stats System and does not require a separate declaration:

```cpp
#include "ProfilingDebugging/CpuProfilerTrace.h"

void UMyComponent::DoWork()
{
    TRACE_CPUPROFILER_EVENT_SCOPE(UMyComponent::DoWork);

    {
        TRACE_CPUPROFILER_EVENT_SCOPE_STR("Fancy inner scope");
        // Only this block is timed
    }
}
```

The `_STR` variant accepts a static string literal; for names built at runtime use `TRACE_CPUPROFILER_EVENT_SCOPE_TEXT(*Name)` — use static strings whenever possible, as dynamic strings carry extra memory and CPU cost. These events appear in the `cpu` Timing track and require the `cpu` channel to be enabled ([Epic Developer Guide to Tracing](https://dev.epicgames.com/documentation/en-us/unreal-engine/developer-guide-to-tracing-in-unreal-engine)).

##### SCOPED_NAMED_EVENT — Overhead Warning

`SCOPED_NAMED_EVENT` is the correct macro when you need an event that is visible in both Insights AND in external GPU frame debuggers (RenderDoc, PIX, Nsight) as a CPU-side annotation. However, it carries significantly more overhead than `TRACE_CPUPROFILER_EVENT_SCOPE` — [Tom Looman documents](https://tomlooman.com/unreal-engine-profiling-stat-commands/) reports from developers of up to 20% added frame time when enabled broadly. Never leave `SCOPED_NAMED_EVENT` in hot paths in production. In Insights it appears as soon as the `cpu` channel is on. The switches below additionally turn the engine's stat scopes and per-UObject names into named events:

```ini
-statnamedevents           # command line
stat namedevents            # in-game console
```

```cpp
SCOPED_NAMED_EVENT(MyActionName, FColor::Green);
SCOPED_NAMED_EVENT_FSTRING(GetClass()->GetName(), FColor::White);  // runtime name, extra overhead
```

The `_FSTRING` variant evaluates the string at runtime every call — reserve it for very-low-frequency events only.

##### LLM Tags for Memory: LLM_SCOPE / DECLARE_LLM_MEMORY_STAT

LLM scopes tag allocations so Memory Insights can attribute memory to categories:

```cpp
// MySystem.h
LLM_DECLARE_TAG(MySystem);

// MySystem.cpp
LLM_DEFINE_TAG(MySystem);

void UMySystem::Initialize()
{
    LLM_SCOPE_BYTAG(MySystem);
    BigBuffer.Reset(new uint8[1024 * 1024]);  // tagged as MySystem
}
```

LLM adds 21 bytes per live allocation (pointer, size, tag, hash key) and can add 100 MB+ of overhead for large games. It is compiled out of Shipping, and before UE5.6 also out of Test unless you enable it with `ALLOW_LOW_LEVEL_MEM_TRACKER_IN_TEST=1` in your Target.cs (**[UE5.6+]** has it in Test by default). The investment is worthwhile when hunting down memory regressions between builds ([Epic LLM docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-the-low-level-memory-tracker-in-unreal-engine)).

##### Custom Counters: TRACE_INT_VALUE / TRACE_FLOAT_VALUE

Track game-state values over time as a line graph in the Counters tab:

```cpp
// At file scope
TRACE_DECLARE_INT_COUNTER(ActiveEnemyCount, TEXT("Game/ActiveEnemies"));
TRACE_DECLARE_FLOAT_COUNTER(PlayerHealthPct, TEXT("Game/PlayerHealth"));

// In update code
TRACE_COUNTER_SET(ActiveEnemyCount, EnemyManager->GetCount());
TRACE_COUNTER_ADD(PlayerHealthPct, DeltaHealth);
TRACE_COUNTER_SUBTRACT(ActiveEnemyCount, DestroyedCount);
```

Counters require the `counters` channel to be active. They are excellent for correlating performance with game state: if frame time spikes when `ActiveEnemyCount` exceeds 40, you have a scaling problem to investigate ([Tom Looman — Adding Counters & Traces](https://tomlooman.com/unreal-engine-profiling-stat-commands/)).

##### Custom Trace Channels in C++ (`UE_TRACE_CHANNEL`)

Full custom channel with custom events (beyond just CPU timing) uses the raw Trace API:

```cpp
UE_TRACE_CHANNEL(MyGameChannel);

UE_TRACE_EVENT_BEGIN(MyLogger, SpawnEvent)
    UE_TRACE_EVENT_FIELD(uint32, ActorId)
    UE_TRACE_EVENT_FIELD(UE::Trace::WideString, ActorClass)
UE_TRACE_EVENT_END()

void LogActorSpawned(uint32 Id, const FString& ClassName)
{
    UE_TRACE_LOG(MyLogger, SpawnEvent, MyGameChannel)
        << SpawnEvent.ActorId(Id)
        << SpawnEvent.ActorClass(*ClassName);
}
```

Custom events require a custom analyzer plugin in Insights to be visualized — the engine does not automatically render arbitrary event types. For most gameplay code, `TRACE_CPUPROFILER_EVENT_SCOPE` and `TRACE_BOOKMARK` cover 95% of use cases without needing a custom analyzer ([Epic Developer Guide to Tracing](https://dev.epicgames.com/documentation/en-us/unreal-engine/developer-guide-to-tracing-in-unreal-engine)).

---

#### Memory Insights (LLM)

##### Enabling Memory Tracing

Memory tracing must be enabled from process start. The minimal command line for leak investigation:

```ini
YourGame-Win64-Development.exe -trace=default,memory -tracefile=memory_session.utrace
```

For asset-level attribution (which package or asset owns the memory):

```ini
YourGame-Win64-Development.exe -trace=default,memory,metadata,assetmetadata -tracefile=asset_memory.utrace
```

The `-LLM` flag enables the Low Level Memory Tracker (which populates the LLM prefix graphs in Insights), and `-LLMCSV` additionally writes out a CSV file continuously. These are separate from the memory trace channel but complement it: the LLM graphs show per-tag totals at frame granularity, while the full memory trace shows individual allocations with callstacks ([Epic Memory Insights docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/memory-insights-in-unreal-engine)).

##### LLM Tags Overview

Key built-in LLM tags visible in the Memory Insights graphs:

| Tag | What it covers |
|-----|---------------|
| `UObject` | All UObject-derived allocations |
| `StaticMesh` | Static mesh render data |
| `Textures`, `Meshes`, `RHIMisc` | GPU-side render resources (textures, vertex/index buffers, other RHI allocations) |
| `Audio` | Audio system buffers |
| `RenderTargets` | Render target allocations |
| `SceneRender` | Per-frame render scene data |
| `EngineMisc` | Engine allocations not in other categories |
| `TaskGraphMiscTasks` | Task graph overhead |

Custom tags defined with `LLM_DEFINE_TAG` appear alongside built-in tags after enabling `-LLM`. Use the LLM Tags panel in Memory Insights to show/hide categories, group them, or assign custom colors.

##### Snapshots: Trace.SnapshotFile vs Memreport

`Trace.SnapshotFile [Path]` **[UE5.1+]** writes the in-memory tail of the trace (the last few seconds of enabled channels) to a `.utrace`, which is ideal for "it just hitched" moments; enlarge the buffer with `-tracetailmb=N`. **[UE5.8+]** `snapshothitches -start` / `-stop` does this automatically: every detected hitch saves a trace snapshot and a screenshot to `Saved/Profiling/Hitches` (some stat group must be active).

To capture a memory state at a specific moment without running a full allocation trace session, use `Memreport` from the in-game console:

```
Memreport -full
```

This writes a text report to `Saved/Profiling/MemReports/` listing UObject counts, asset memory, and pool usage. It is fast and works in every configuration except Shipping, but gives only a static snapshot with no callstack attribution. For callstack-accurate leak hunting, use the Memory Insights allocation trace with three time markers (A, B, C) around the suspected leak window and use the "Memory Leaks" query rule in the Investigation panel ([Epic Memory Insights docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/memory-insights-in-unreal-engine)).

##### Finding Leaks: Comparing Snapshots

The Memory Insights Investigation panel has a "Memory Leaks" query rule with three time points (A, B, C). It identifies allocations that were made between A and B but not freed before C. A practical workflow for detecting a level-transition leak:

1. Launch the game with `-trace=default,memory` and go to the main menu (the memory channels cannot be switched on later).
2. Mark region A at the point of level-load-start.
3. Mark region B when the level is fully loaded.
4. Trigger the level transition (which should unload the level).
5. Mark region C after the transition is complete.
6. In the Investigation panel, run the "Memory Leaks" query for A–B–C.

Any allocations in the result set are candidates for leak investigation. Right-click an allocation to jump to its callstack ([Epic Memory Insights docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/memory-insights-in-unreal-engine)).

##### The "Asset Memory by Category" View

With `assetmetadata` tracing active, switch to the "Asset (Package)" preset grouping in Memory Insights. This breaks down allocations by package path and asset name, making it trivial to see which texture, mesh, or Blueprint is consuming the most memory. The Path Breakdown hierarchy further decomposes by LLM tag within each asset. This view has replaced the old `obj list` console command for most memory attribution tasks in UE5. **[UE5.6+]** adds experimental per-asset LLM tracing with per-platform budgets; **[UE5.9+]** memory snapshots list every actor that references a package, not just the nearest one.

---

#### Networking Insights

##### Capturing Replication

Each game instance (server + clients) needs `-trace=net -NetTrace=1` to populate the Networking Insights tab. `-NetTrace=1` already records packets, bunches, RPCs and per-property sizes; `-NetTrace=2` adds more verbose internals (higher overhead). When running in the editor:

```ini
-NetTrace=1 -trace=net -tracehost=localhost
```

In the Networking Insights tab, the Connection Selection Panel has three dropdowns: Game Instance (server or client), Connection (specific connection), and Connection Mode (incoming vs outgoing). Start with the server's outgoing data to understand what is being sent, then switch to a client's incoming data to see what it receives.

##### Packet View, Bunches, RPCs

The Packet Overview Panel displays a bar graph where each bar is a network packet. Bar height corresponds to bit count. Tall bars indicate unexpectedly large packets. Click a bar to expand it in the Packet Content Panel, which reveals the packet hierarchy:

- **Level 0**: Bunches (named after the channel they belong to: `Actor ChannelId:28`, etc.)
- **Level 1**: Replicated Actors within each bunch
- **Level 2**: Replicated properties and RPCs for that Actor
- **Level 3–4**: Serialized property values and array contents

Dropped packets appear in red. Split bunches — events larger than the bunch size — appear with their first part at the originating frame and their final part when reassembled. Example finding: an RPC named `NetMulticast_InvokeGameplayCueExecuted_FromSpec` consuming 1301 bits per call is visible immediately at Level 2 ([Epic Networking Insights docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-insights-in-unreal-engine)).

##### Identifying Expensive Replicated Properties

Sort the Net Stats panel by "Total Inclusive Size (bits)" to rank all replicated events by bandwidth consumption. Filter by actor name to focus on a specific class. High-frequency properties with large sizes are prime candidates for either Push Model conversion (to reduce frequency) or quantization (to reduce size per update).

##### Push Model Verification

The Push Model optimization (`DOREPLIFETIME_WITH_PARAMS_FAST` with `FDoRepLifetimeParams::bIsPushBased = true` and the `MARK_PROPERTY_DIRTY_FROM_NAME` API) requires `bWithPushModel = true` in your `.Target.cs` (needs a source-built engine; on by default only for Editor targets) and `net.IsPushModelEnabled=1` in `DefaultEngine.ini` to be active. A subtle production bug: if a property is declared as Push Model but never explicitly marked dirty, it replicates on initial replication and then stops updating; when the actor goes dormant and wakes up, the current value may be sent anyway, which hides the mistake. In Networking Insights, this shows as a property that sends data on actor spawn but then goes silent — which may or may not be correct behavior for your game. Verify Push Model is working by checking that the property's bit contribution disappears between `MARK_PROPERTY_DIRTY_FROM_NAME` calls ([UE Issues tracker UE-226689](https://issues.unrealengine.com/issue/UE-226689)).

##### Iris vs Generic Replication Captures

Iris (enabled via the Iris plugin plus `net.Iris.UseIrisReplication=1` and `net.SubObjects.DefaultUseSubObjectReplicationList=1` in `DefaultEngine.ini`) replaces the default replication system's `NetBroadcastTickTime` with Iris-specific scopes like `FReplicationWriter_Write`. **[UE5.7+]** Iris is Beta and always compiled in, but still off by default. The Networking Insights view works identically for both systems. When analyzing Iris traces, watch for `FReplicationWriter_PrepareWrite` and `FReplicationWriter_FinishWrite` consuming more than expected — these wrap a per-frame temporary allocation that a [real-world analysis](https://bormor.dev/posts/iris-one-hundred-players/) showed to be 524 KB allocated and freed 101 times per frame at 100-player scale.

---

#### Animation Insights

##### Enabling Animation Insights

Animation Insights needs the `Animation Insights` plugin; add `Insights Data Source Filters` if you want per-actor filtering. (`Trace Data Filtering` is deprecated in UE5.5 and **[removed in UE5.7]**; channel toggles moved to the Trace Control widget in the Session Frontend and to Live Trace Control in Insights.) Enable them in Edit > Plugins, restart the editor, then navigate to Tools > Profile > Animation Insights. The recommended trace channel combination is:

```ini
-trace=cpu,frame,object,animation
```

The `object` channel is required for actor tracking; `animation` carries the pose, graph, curve, and montage events. **[UE5.4+]** The `animation` events are compiled out of Test builds, so capture them in the editor or in a packaged Development build. Use the source filters from `Insights Data Source Filters` to limit data to specific Actors or Components using Class Filters and User Filters (Blueprint-based filters for custom logic).

##### Skeletal Animation Cost Analysis

Animation Insights adds tracks per-Actor below the CPU thread view. Each actor with a Skeletal Mesh Component gets a set of tracks: **Notifies**, **Curves**, **Pose**, **Graph**, **Montage**, and **Blend Weights**. The **Graph** track shows when the Animation Blueprint evaluated, with vertical bars indicating update ticks. Wide bars indicate expensive evaluation. Right-click a Graph track bar → "Debug this Graph" to open the Animation Blueprint debugger at that exact point in time, showing pose link weights, state machine positions, and blendspace sample coordinates ([Epic Animation Insights docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/animation-insights-in-unreal-engine)).

##### Anim Graph Performance

Animation Insights replaces the older `showdebug animation` text overlay with a visual timeline that can be scrubbed and reviewed post-capture. Key information visible in the Graph track includes which sub-graphs updated, the order of evaluation, and the time spent in each. Compare the Animation Blueprint eval time in Insights with the overall `USkeletalMeshComponent_TickAnimation` scope in the Game Thread view to understand what fraction of Game Thread budget animation consumes.

For projects with many characters, use Source Filtering to trace only specific Actors by class or name rather than all actors — this dramatically reduces trace size and overhead. Save filter presets for common investigation scenarios (player only, enemy archetype only) via the Filter Preset dropdown.

**[UE5 only]** The same `Animation Insights` plugin also contains the **Rewind Debugger**: record PIE and scrub animation state in the editor, without opening a separate trace.

---

#### GPU Profiling

##### Insights GPU Track Limitations

The `gpu` channel in Insights captures GPU hardware timestamp queries and presents them as a timeline track. This is useful for identifying which passes are most expensive at a glance, but it has limitations before UE 5.6:

- Pass names can be generic ("DrawMesh", "RenderScene") without the fine-grained sub-pass detail available in dedicated GPU profilers.
- The GPU timeline does not show async compute queue utilization (before UE 5.6 GPU Profiler 2.0).
- Empty GPU tracks occur when timestamp queries are disabled or unsupported (e.g. pre-Maxwell NVIDIA cards on D3D11), or on certain driver/OS combinations.

As of UE 5.6, the GPU Profiler 2.0 unifies `stat gpu`, `ProfileGPU`, and Insights GPU data into a single stream from the RHI breadcrumb system, adding multi-queue awareness and compute pipeline visibility ([Tom Looman — UE 5.6 Performance Highlights](https://tomlooman.com/unreal-engine-5-6-performance-highlights/)).

##### When to Use GPU Visualizer (`ProfileGPU`) Instead

For identifying which specific render pass is expensive, `ProfileGPU` (keyboard shortcut Ctrl+Shift+, in editor, or type `ProfileGPU` in console) gives a hierarchical breakdown with exact millisecond costs per pass, including sub-passes inside Nanite, Lumen, VSM, and RDG. It is compiled into Development and Test builds (with `bAllowProfileGPUInTest = true` in Target.cs **[UE5.3+]**). Use it when the GPU track in Insights shows high cost on the GPU but you cannot identify which pass is responsible.

Enable detailed events before capturing:

```
r.EmitMeshDrawEvents 1
r.ShowMaterialDrawEvents 1
r.RHISetGPUCaptureOptions 1   // turns on draw events and r.ShowMaterialDrawEvents (UE5.5+: also r.RDG.Events 3); does not touch r.EmitMeshDrawEvents
```

([Intel UE5 Profiling Fundamentals](https://www.intel.com/content/www/us/en/developer/articles/technical/unreal-engine-optimization-profiling-fundamentals.html))

##### When to Use RenderDoc / PIX / Nsight

External GPU frame debuggers provide pixel-level analysis that Insights cannot: shader disassembly, texture contents, depth buffer visualization, draw call reordering. The decision matrix:

| Tool | Best for |
|------|---------|
| Unreal Insights | CPU+GPU correlation, session-length profiling, memory, networking |
| ProfileGPU (`stat gpu`) | Quick per-pass GPU cost breakdown without external tools |
| RenderDoc | Pixel-perfect debugging, overdraw visualization, shader stepping |
| PIX | GPU timeline with CPU correlation on Windows, deep D3D12 analysis |
| Nsight | NVIDIA-specific: warp occupancy, memory bandwidth, shader ALU analysis |

A common production pattern documented by developers at [r/unrealengine](https://www.reddit.com/r/unrealengine/comments/1mcc65m/small_studios_how_do_you_approach_game_performance/) is: confirm GPU bound in Insights → use ProfileGPU to identify expensive pass → use RenderDoc to inspect the specific draw calls in that pass.

##### Combining Traces (CPU Insights + GPU Visualizer Dump)

There is no single native workflow that fuses an Insights trace with a RenderDoc capture, but you can manually correlate them by using `TRACE_BOOKMARK` to mark the exact frame you then capture in RenderDoc. In your C++ BeginFrame or a console command:

```cpp
TRACE_BOOKMARK(TEXT("RenderDoc::CaptureFrame::%d"), GFrameNumber);
```

Then trigger a single-frame RenderDoc capture at the same frame number. The bookmark appears in Insights as a visible line, letting you confirm which frame in the session corresponds to the captured RenderDoc frame.

---

#### Workflow Tricks (The Lesser-Known Stuff)

##### Bookmarks for Level Streaming Events / GC Pass

Add bookmarks to engine events you care about by subclassing or using a delegate:

```cpp
// In your streaming manager or via a hook
FCoreUObjectDelegates::PreLoadMap.AddLambda([](const FString& MapName) {
    TRACE_BOOKMARK(TEXT("Map::PreLoad::%s"), *MapName);
});
```

For GC passes, `FCoreUObjectDelegates::GetPostGarbageCollect()` fires after each collection — add a bookmark there to correlate GC hitches with Insights timing data.

##### Auto-Trace on Startup with `-trace=...` and `-statnamedevents`

The most common launch arguments for a Steam game in Test config, suitable for sharing with QA:

```ini
YourGame-Win64-Test.exe -trace=cpu,frame,gpu,bookmark,counters,log -tracehost=127.0.0.1 -statnamedevents
```

Add this to the game's Steam launch options override: right-click the game in Steam → Properties → General → Launch Options. The [Epic Technical Developer Relations team demonstrated this at Unreal Fest Stockholm](https://www.youtube.com/watch?v=C-AjCqjKRSs) as the recommended way to profile a game you do not have source access to recompile.

##### Headless Server Traces in CI/CD

For a dedicated server running in CI, redirect the trace to a central `UnrealTraceServer` on your build machine:

```ini
YourServer-Win64-Test.exe -trace=cpu,frame,net,bookmark -tracehost=10.0.0.5 -NetTrace=1 &
```

The trace server stores the session with a timestamp-based filename. After the CI run, download the `.utrace` file as a build artifact. This enables regression tracking — if a build's `Game Thread` timer increases by more than a threshold, flag the CI run as a performance regression.

##### Symbol Resolution for Shipping Builds

Callstacks in Memory Insights require debug symbols to resolve function names. Memory tracing itself is compiled out of Shipping, so capture in Test or Development. For a packaged build:

1. Build with `bUsePDBFiles=true` (or keep PDB files from the build machine).
2. Store the PDB files alongside the binary on your symbols server or a local path.
3. In Memory Insights, open the Modules panel and load symbols from the PDB directory.

Symbol resolution search order: user-specified paths → executable path → `UE_INSIGHTS_SYMBOL_PATH` environment variable → `_NT_SYMBOL_PATH` (Windows symbol path) → user config. Setting `UE_INSIGHTS_SYMBOL_PATH` in your environment is the most portable solution for team-wide symbol access ([Epic Memory Insights docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/memory-insights-in-unreal-engine)).

##### The `-statnamedevents` Command Line Flag — Shipping-Friendly Named Events

Adding `ENABLE_STATNAMEDEVENTS=1` to your Test target's `GlobalDefinitions` (already the Test default in **[UE5.7+]**) and launching with `-statnamedevents` exposes the engine's stat scopes (`SCOPE_CYCLE_COUNTER`, per-UObject names) in the Insights trace without the full STATS system. The tradeoff documented by [the Unreal Fest Stockholm profiling session](https://www.youtube.com/watch?v=C-AjCqjKRSs) is approximately 20% frame time overhead — use it for investigation, not for baseline performance measurement.

##### Trace Size Management

For long sessions, control file size by:

1. Enable only the channels you need: `-trace=cpu,frame,bookmark` is 10× smaller than `-trace=cpu,frame,gpu,memory,net`
2. Use `Trace.Stop` as soon as you have captured the scenario of interest
3. For CI, use `-seconds=60` to exit the game (and close the trace) after 60 seconds
4. Disable `rhicommands` and `rendercommands` unless you are specifically investigating RHI threading — these channels are high volume

##### Filtering Noise: Hiding TaskGraph Workers and RHIThread

In the Timing panel toolbar, open the **CPU/GPU** menu and switch off the worker groups (`Foreground Workers` / `Background Workers` in UE5). Hide `RHIThread` in the **All Tracks** menu instead, because it shares the `Render` group with the Render Thread. This leaves Game Thread, Render Thread, and GPU as the primary view — sufficient for 90% of optimization work.

##### Insights "Live" Mode for Real-Time Monitoring

When you launch a game with `-tracehost=127.0.0.1` and Insights is open, the session appears in the browser with a green "LIVE" status. Double-click it to open a live-updating Timing view. The data streams in real time and the frame panel scrolls automatically. This is useful for monitoring a headless server or watching for intermittent hitches without needing to stop the process and re-analyze a file.

##### The Hidden CSV Export for Spreadsheet Analysis

From the Insights CLI, export timer statistics for any region or the entire session:

```ini
UnrealInsights.exe -AutoQuit -NoUI -OpenTraceFile="session.utrace" ^
  -ExecOnAnalysisCompleteCmd="TimingInsights.ExportTimerStatistics output.csv -threads=GameThread"
```

The resulting CSV has columns (UE5.5): Name, Count, Incl, I.Min, I.Max, I.Avg, I.Med, Excl, E.Min, E.Max, E.Avg, E.Med, with times in seconds. `-columns` and `-timers` are ignored by this export, and GPU timers are always included, whatever `-threads` says. Import into Excel or Python for trend analysis across builds. **[UE5.8+]** `TraceQuery`, a small command-line program you build from the engine source, reads `.utrace` files and prints JSONL without starting Insights. **[UE5.9+]** also ships an experimental Unreal Insights MCP server that lets an AI client start/stop traces and analyze them. The CSV export remains the foundation of automated performance regression detection ([Intel UE5 Optimization Guide Chapter 2](https://www.intel.com/content/www/us/en/developer/articles/technical/unreal-engine-optimization-chapter-2.html)).

---

#### Common Pitfalls

##### Profiling in Editor Instead of Test Build

Already covered, but worth repeating as the single most common mistake. [Forum posts on r/unrealengine](https://www.reddit.com/r/unrealengine/comments/175y7ue/if_game_has_the_highest_ms_under_stat_unit_how_do/) document 3–4× frame time differences between Editor and Test. Optimization work done on Editor numbers is directionally useful at best, and actively misleading at worst.

##### Forgetting to Enable Channels Before Trace Start

The memory and loadtime channels must be active from process start. Enabling `loadtime` via `Trace.Enable` after the game is running captures data only from that moment forward, so all asset loads that already occurred are invisible. The memory channels are read-only after startup: `Trace.Enable memory` just logs an error. Always use the command line for these channels.

##### GPU Track Empty — DX12 Driver / Vendor Mismatch Issues

If the GPU track shows nothing or a flat line: confirm the `gpu` channel is on (`Trace.Status`), verify your graphics driver is current, and confirm the engine is not running with `-nullrhi`. On some integrated GPU configurations the timestamp query may not be supported — try on a discrete GPU. Before UE 5.6, the GPU channel required specific driver support; after 5.6 the GPU Profiler 2.0 is more robust across vendors.

##### Symbol Resolution Failing in Shipping

Common causes: the PDB file does not match the binary (binaries rebuilt without updating PDB path), the `_NT_SYMBOL_PATH` points to a Microsoft symbol server that does not have your private symbols, or the PDB was stripped during packaging. Solution: always archive your PDB files alongside each Steam build. Add a post-build step in your CI pipeline to copy PDBs to a versioned symbols directory.

##### Insights Crash on Huge Traces — Chunking Captures

Traces exceeding approximately 4–8 GB can cause Insights to crash or become unresponsive during analysis, depending on available RAM. Solution: scope captures to specific scenarios using `Trace.File`/`Trace.Stop`, keep the memory channel disabled unless specifically investigating leaks, and use regions to export only the relevant time window to CSV for analysis rather than loading the full file.

##### Confusing GPU Duration with Frame Time

The GPU track in Insights shows the duration of GPU work, not the time from frame start to frame end on the GPU. If async compute is enabled, multiple GPU queues may overlap — before UE5.6 the visual track shows only the graphics queue (**[UE5.6+]** has separate Graphics and Compute tracks). A frame where the GPU executes for 12 ms starting 3 ms after frame start does not necessarily mean a 12 ms GPU contribution to frame time. Always cross-reference with `stat unit`'s GPU readout, which measures GPU frame duration from the perspective of the Render Thread's present-to-present time.

---

#### Quick Reference: CVars and Command Lines

##### Essential Launch Arguments

```ini
# Minimal CPU profiling (low overhead)
-trace=cpu,frame,bookmark,counters

# Full CPU + GPU profiling
-trace=cpu,frame,gpu,bookmark,counters,log

# Named events (higher overhead, ~20% frame time cost)
-trace=cpu,frame,gpu,bookmark -statnamedevents

# Full memory leak investigation (must be from process start)
-trace=default,memory,metadata,assetmetadata -LLM

# Networking profiling (server + clients)
-trace=cpu,frame,net,bookmark -NetTrace=1

# Animation investigation (UE5.4+: Development build, not Test)
-trace=cpu,frame,object,animation

# Send to remote trace server
-tracehost=192.168.1.100

# Save directly to file (no server required)
-tracefile=C:\Traces\session.utrace

# CI/CD automated capture
-seconds=60 -trace=cpu,frame,gpu,bookmark -tracefile=build_perf.utrace
```

##### Key Console Commands

```
Trace.Status               — show active channels and connection state (UE5 only)
Trace.Enable <channels>    — add channels to a running trace (UE5 only)
Trace.Stop                 — finalize and close the trace file
Trace.Send <ip> <channels> — start sending to a trace server from a running instance (UE5 only)
Trace.RegionBegin <name>   — start a named multi-frame region (UE5.5+)
Trace.RegionEnd <name>     — end a named multi-frame region (UE5.5+)
ProfileGPU                 — capture one frame of GPU pass timing
stat unit                  — show GT/RT/GPU/RHIT frame times
stat namedevents           — enable named events at runtime
```

##### Instrumentation Macro Cheat Sheet

| Macro | Channel needed | Overhead | Use case |
|-------|----------------|----------|----------|
| `TRACE_CPUPROFILER_EVENT_SCOPE(Name)` | `cpu` | Low | Primary custom CPU scope |
| `TRACE_CPUPROFILER_EVENT_SCOPE_STR("text")` | `cpu` | Low | Static string scope |
| `SCOPE_CYCLE_COUNTER(STAT_X)` | `cpu` + `-statnamedevents` | Low–Medium | Dual Stats System + Insights |
| `SCOPED_NAMED_EVENT(Name, Color)` | `cpu` | High | Cross-tool annotations |
| `TRACE_BOOKMARK(TEXT("..."), ...)` | `bookmark` | Minimal | Event markers |
| `TRACE_DECLARE_INT_COUNTER(...)` | `counters` | Low | Game state over time |
| `LLM_SCOPE_BYTAG(Tag)` | `memtag`/`memory` + `-LLM` | Medium | Memory attribution |
| `TRACE_BEGIN_REGION_WITH_ID(TEXT("..."))` **[UE5.5+]** | `region` | Minimal | Multi-frame spans |

##### Build Configuration Profiling Capability

| Feature | Shipping | Test | Development |
|---------|----------|------|-------------|
| Unreal Insights trace | `UE_TRACE_ENABLED=1` **[up to UE5.4]**, unsupported (`static_assert`; opt-out define from UE5.7) **[UE5.5+]** | Yes | Yes |
| PIX / GPU markers | `bAllowProfileGPUInShipping` **[UE5.3+]** | `bAllowProfileGPUInTest` **[UE5.3+]** | Yes |
| `stat` commands | No | Limited (`FORCE_USE_STATS=1`, has no effect together with `ENABLE_STATNAMEDEVENTS=1`) | Full |
| `-statnamedevents` | No | `ENABLE_STATNAMEDEVENTS=1` (default in **[UE5.7+]**) | Yes |
| LLM Tracker | No | `ALLOW_LOW_LEVEL_MEM_TRACKER_IN_TEST=1` (default in **[UE5.6+]**) | Yes |
| Log to file | `bUseLoggingInShipping` | `bUseLoggingInShipping` | Yes |

([Intel UE5 Profiling Fundamentals](https://www.intel.com/content/www/us/en/developer/articles/technical/unreal-engine-optimization-profiling-fundamentals.html))


---

### CSVtoSVG Tool **(UE4 + UE5)**

Epic's `CSVtoSVG` tool converts CSV profiling output (from the `CsvProfile Start` / `CsvProfile Stop` console command, `-csvCaptureFrames=N` or Gauntlet automation) into SVG charts. Useful for regression tracking across builds in CI pipelines. Located in `Engine/Binaries/DotNET/CsvTools/`.

---

### RenderDoc / PIX / NSight **(UE4 + UE5)**

Enable RenderDoc via Plugins > RenderDoc and restart the editor. From **[UE5.2+]** the plugin is on by default, but loads only if you launch with `-AttachRenderDoc` or turn on `renderdoc.AutoAttach` in the plugin settings and restart. A toolbar button appears for frame capture. Inside RenderDoc:
- Inspect per-draw-call shader source, resource bindings, and output
- Examine render target contents after each pass
- Profile with GPU timing overlay

When capturing with D3D12, set `r.ShowMaterialDrawEvents 0` before capture to eliminate GPU marker overhead from skewing timing. Use PIX (Microsoft) or NSight (NVIDIA) when you need warp-level or shader register analysis.

---

### GPU Profiling & Debugging Field Tips **(UE4 + UE5)**

*(contributed by [Radosław Paszkowski](https://www.linkedin.com/in/rpaszkowski/))*

- If you forgot to enable `r.ShowMaterialDrawEvents` (or other GPU profiling CVars) in your `.ini` files, you can simply run **`r.RHISetGPUCaptureOptions 1`** during gameplay — it automatically sets most of the things needed for GPU profiling/debugging.
- When the PIX plugin is enabled, you can always attach it by launching with **`-AttachPIX`**. Then, even without launching PIX itself, you can capture either via the editor button or via **`pix.GpuCaptureFrame`**.
- On **Vulkan**, launch with **`-ForceVulkanDrawMarkers`** for profiling. (Careful: in older Unreal versions the flag had a typo — `-ForceVulkanDDrawMarkers` — fixed around 5.6.)
- When the **GPU crashes**, launching with **`-gpucrashdebugging`** helps a lot — it enables breadcrumbs, DRED, and Aftermath. All of these are extremely useful for finding out why and what actually blew up.
- The first thing to do on a GPU crash: enable the **DirectX Debug Layer** via **`-d3ddebug`** or through the DirectX Control Panel (`dxcpl`).
- Always remember the **upscaler settings** when profiling. Dynamic Resolution can be silently enabled — you conclude "the game runs OK" while it is actually running at 50% upscaling and barely holding 30 FPS.
- And obviously: **disable VSync and the FPS limit** when profiling.
- When debugging shaders, enable **shader debug symbols**. In `BaseEngine.ini` there is a `[ShaderCompiler]` block with the relevant toggles, or add these to your own `.ini`:

```ini
r.Shaders.Symbols=1
r.Shaders.GenerateSymbols=1
r.Shaders.WriteSymbols=1
r.Shaders.Optimize=0
r.Shaders.ExtraData=1
```

  - **Source check:** except for `r.Shaders.Optimize`, these names are **[UE5]**. UE4.27 uses `r.Shaders.KeepDebugInfo=1` and `r.Shaders.ExportDebugInfo=1` instead.

- When launching the game you can pass extra parameters for which map to load and with which GameMode, e.g. `Game.exe /Game/Maps/BonusMaps/BonusMap.umap?game=MyGameMode`. This is extremely handy for automated testing — create a test GameMode that does a flythrough, and instead of building a special version or writing extra code, just swap the GameMode this way.
  - **Source check (UE 5.5.4):** a short GameMode name works only if it is listed in `GameModeClassAliases` (Project Settings → Maps & Modes); otherwise pass the full class path. Shipping clients ignore the command-line map unless the target defines `UE_ALLOW_MAP_OVERRIDE_IN_SHIPPING=1`.

---

### Build Configurations **(UE4 + UE5)**

| Config | Optimization | Logging | Profiling | Use For |
|---|---|---|---|---|
| Debug | None | Full | Full | Engine/plugin debugging |
| DebugGame | Full (engine) | Full | Full | Gameplay debugging |
| Development | Full | Full | Full | Daily iteration |
| Test | Full (Shipping) | Configurable | Insights; of the stats only simple ones such as `stat unit` and `stat fps` | **Performance profiling** |
| Shipping | Full | Minimal | None | Release builds |

**Always profile in Test** (needs a source-built engine; the launcher version has no Test configuration). It matches Shipping optimizations but retains Insights trace support. In `.Target.cs`:
```cpp
if (Target.Configuration == UnrealTargetConfiguration.Test)
{
    bAllowProfileGPUInTest = true;                                      // UE5.3+
    GlobalDefinitions.Add("ENABLE_STATNAMEDEVENTS=1");                  // default from UE5.7
    GlobalDefinitions.Add("ALLOW_LOW_LEVEL_MEM_TRACKER_IN_TEST=1");     // default from UE5.6
}
```

---

### LLM (Low-Level Memory Tracker) **(UE4.18+ expanded in UE5)**

LLM tracks memory at the allocation level, categorized by LLM tags. Enable with `-LLM` on launch. View in Insights (memtag channel) or via `stat LLM` overlay. Define custom tags in C++:
```cpp
LLM_DEFINE_TAG(MySystem, NAME_None, NAME_None, GET_STATFNAME(STAT_MySystemLLM), GET_STATFNAME(STAT_MySystemLLM_Summary));

// In code:
LLM_SCOPE_BYTAG(MySystem);
```
LLM has overhead in non-shipping builds. The `memtag` channel in Insights (minimal overhead) is suitable for live monitoring; full `memory` channel is for leak investigation.

---

## Prerequisites for Checkups

Before profiling:

1. **Profile in a Test build** packaged for the target platform, not in Editor PIE.
2. **Close other applications** consuming CPU or GPU resources (Chrome, Discord, OBS, secondary monitors with heavy compositors).
3. **Establish a stable 60-second baseline** in a representative gameplay scenario — not the main menu, not a cutscene, but actual gameplay.
4. **Disable VSync and any FPS limit** during CPU/GPU bottleneck investigation (`r.VSync 0`, `t.MaxFPS 0`) to see uncapped frame times.
5. **Check the upscaler / Dynamic Resolution state.** Dynamic Resolution left enabled can silently mask results — the game "runs OK" while actually rendering at 50% resolution and barely holding 30 FPS. *(contributed by [Radosław Paszkowski](https://www.linkedin.com/in/rpaszkowski/))*
6. **Profile on target hardware.** Profiling on a developer workstation and shipping on console gives misleading data. Use platform-specific profiling tools for console targets.
7. **One change at a time.** Make one optimization, measure, compare. Multiple simultaneous changes make it impossible to attribute gains or regressions.

---

## Basic Checkup List **(UE4 + UE5)**

1. Run `stat unit` in a representative play session. Identify the bottleneck thread (Game, Draw, GPU, RHIT).
2. If GPU-bound: run `ProfileGPU`. Find the most expensive passes. Use View Modes (Shader Complexity, Nanite Overdraw, VSM Visualization) to localize.
3. If Game Thread-bound: open Insights with `cpu,frame,bookmark` channels. Sort Timers by Exclusive Time. Look for tick-heavy actors, frequent GC passes (`CollectGarbageFull`, `CollectGarbageIncremental`, `IncrementalPurgeGarbage`; before UE5.2 `CollectGarbageInternal`), or expensive physics.
4. If Render Thread-bound: excessive draw calls (non-Nanite geometry), overdraw from translucency, or high Material/Shader complexity on the Render Thread task list.

---

## Advanced Checkup List **(UE4 + UE5)**

1. **Baseline capture.** Test build, `stat unit` stable, Insights trace running (`cpu,frame,gpu,bookmark`). The stat groups used below (`stat gc`, `stat streaming`, `stat net`) work in Test only with `FORCE_USE_STATS=1` and without `ENABLE_STATNAMEDEVENTS=1`; otherwise read them in a Development build.
2. **Identify the stack.** Use `stat unit` → Insights flame graph → ProfileGPU in that order. Never jump directly to GPU tooling if the Game Thread is the bottleneck.
3. **Tick budget audit.** In Insights Timers tab, filter by Game Thread, sort Exclusive Time. Look for `FActorComponentTickFunction::ExecuteTick`, individual actors (listed by name with `-statnamedevents`), and custom tick functions above 0.5 ms.
4. **GC pressure check.** In Insights, look for `CollectGarbageFull` / `CollectGarbageIncremental` spikes (`CollectGarbageInternal` before UE5.2), or run `stat gc`. If GC > 5 ms regularly, audit UObject count (`obj list`), enable clustering, reduce per-frame UObject allocations.
5. **Memory audit.** `Memreport -full` or Memory Insights with `memory,metadata,assetmetadata`. Look for texture pool overrun (`r.Streaming.PoolSize`), unexpected asset loads (check Soft vs Hard references with Size Map).
6. **Streaming hitch audit.** `stat streaming`. Hitches from streaming = too-large cells, too many actors per cell, or synchronous loads. Use `Trace.RegionBegin/End` **[UE5.5+]** around level transitions. **[UE5.8+, Experimental]** The `WorldStreamingInsights` plugin shows World Partition cell streaming on a 2D map. It is off by default: add it to `ProgramEnabledPlugins` in `Engine/Programs/UnrealInsights/Config/DefaultEngine.ini` and capture with `-trace=WorldStreaming`.
7. **GPU pass breakdown.** ProfileGPU. Identify top 3 passes by cost. Shadow rendering (VSM, shadow depth) and Lumen Screen Probe Gather are most commonly over-budget.
8. **Nanite audit [UE5 only].** `NaniteStats` + Nanite → Overdraw view mode. Identify overdraw clusters > 4×. Check for Nanite enabled on simple meshes (< 300 triangles).
9. **Network audit (multiplayer).** `stat net`. Check for excessive bandwidth, actor relevancy overhead, or RPC spam. Enable Networking Insights for packet-level analysis.
10. **Validate in Shipping build.** Run a final smoke test in Shipping config. Some optimizations that appear in Development (stat display overhead) are not present in Shipping.

**Frame budget targets:**

| Target FPS | Frame budget | Game Thread | Render Thread | GPU |
|---|---|---|---|---|
| 60 FPS | 16.7 ms | < 8 ms | < 7 ms | < 16 ms |
| 30 FPS | 33.3 ms | < 15 ms | < 14 ms | < 33 ms |
| 120 FPS | 8.3 ms | < 4 ms | < 4 ms | < 8 ms |

These are guidelines — threads run in parallel, so the effective frame time is the maximum of the three, not the sum.

---

*Sources: [Epic — Unreal Insights docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-insights-in-unreal-engine) | [Epic — Memory Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/memory-insights-in-unreal-engine) | [Epic — Networking Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-insights-in-unreal-engine) | [Epic — Animation Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/animation-insights-in-unreal-engine) | [Epic — Developer Guide to Tracing](https://dev.epicgames.com/documentation/en-us/unreal-engine/developer-guide-to-tracing-in-unreal-engine) | [Epic — LLM Tracker](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-the-low-level-memory-tracker-in-unreal-engine) | [Tom Looman — Adding Counters & Traces](https://tomlooman.com/unreal-engine-profiling-stat-commands/) | [Tom Looman — UE 5.6 Performance Highlights](https://tomlooman.com/unreal-engine-5-6-performance-highlights/) | [Intel — UE5 Profiling Fundamentals](https://www.intel.com/content/www/us/en/developer/articles/technical/unreal-engine-optimization-profiling-fundamentals.html) | [Intel — UE5 Optimization Guide Chapter 2](https://www.intel.com/content/www/us/en/developer/articles/technical/unreal-engine-optimization-chapter-2.html) | [Unreal Community Wiki — Profiling with Insights](https://unrealcommunity.wiki/profiling-with-unreal-insights-ilad24y4) | [Unreal Fest 2024 — Optimizing the Game Thread](https://www.youtube.com/watch?v=KxREK-DYu70) | [Unreal Fest Bali 2025 — Mastering Performance Analysis with Unreal Insights](https://www.youtube.com/watch?v=HQLYkwoDoT4) | [Unreal Fest Stockholm 2025 — Performance Lessons from a Real Project](https://www.youtube.com/watch?v=C-AjCqjKRSs) | [BorMor — Iris 100 Players Analysis](https://bormor.dev/posts/iris-one-hundred-players/) | [Epic DevCom — Trace Server Ports](https://forums.unrealengine.com/t/connecting-unreal-insights-to-a-remote-trace-server/2662205)*

