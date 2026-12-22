# UE4 / UE5 Optimization Guide

---

## How to Read This Guide

This guide covers Unreal Engine 4 (4.22–4.27) and Unreal Engine 5 (5.0–5.9). CVar defaults are from UE 5.5 unless noted; they do change between versions. UE 5.9 came out in December 2026, so tips tagged for it come from release notes and source, not from production use. Every tip that differs meaningfully between engine generations is tagged:

- **[UE4 + UE5]** — applies to both engines without significant changes
- **[UE4 only]** — UE4-specific feature or workflow removed or replaced in UE5
- **[UE5 only]** — UE5-exclusive feature not present or experimental in UE4
- **[Deprecated in UE5]** — was standard in UE4, removed or superseded in UE5
- **[UE5.6+]**, **[UE5.3–5.4]**, **[removed in UE5.5]** — exact versions: available from, only in, or gone since that release. A word such as Beta or Experimental is Epic's own status for that version

**Profile first.** Every section assumes you have profiling data pointing at the bottleneck. Optimizing without data produces regressions as often as gains.

---

## Glossary

You can find those [HERE](https://github.com/GameDevGrzesiek/OptimizationBible/blob/main/Definitions.md)

---

## Tools

You can find them [HERE](https://github.com/GameDevGrzesiek/OptimizationBible/blob/main/UnrealEngineTools.md)

---

## Table of Contents

- [How to Read This Guide](#how-to-read-this-guide)
- [Glossary](#glossary)
- [Tools](#tools)
- [Guidelines per Specialization](#guidelines-per-specialization)
  - [General Tips (UE4 + UE5)](#general-tips-ue4--ue5)
  - [Code and Mechanics (Programmers / Gameplay Engineers) (UE4 + UE5)](#code-and-mechanics-programmers--gameplay-engineers-ue4--ue5)
  - [Blueprint Scripters (UE4 + UE5)](#blueprint-scripters-ue4--ue5)
  - [Level Design / Environment Art (UE4 + UE5 unless tagged)](#level-design--environment-art-ue4--ue5-unless-tagged)
  - [Materials / Shader Authors (UE4 + UE5)](#materials--shader-authors-ue4--ue5)
  - [Meshes / 3D Art (UE4 + UE5)](#meshes--3d-art-ue4--ue5)
  - [Lights and Shadows (UE4 + UE5)](#lights-and-shadows-ue4--ue5)
  - [VFX / Niagara (UE4 + UE5)](#vfx--niagara-ue4--ue5)
  - [Audio (UE4 + UE5)](#audio-ue4--ue5)
  - [Animations (UE4 + UE5)](#animations-ue4--ue5)
  - [UI / UMG / Slate (UE4 + UE5)](#ui--umg--slate-ue4--ue5)
  - [Networking and Multiplayer (UE4 + UE5)](#networking-and-multiplayer-ue4--ue5)
  - [QA / Build / Production (UE4 + UE5)](#qa--build--production-ue4--ue5)
  - [Tech Art (UE4 + UE5)](#tech-art-ue4--ue5)
  - [Last Resort Methods (UE4 + UE5)](#last-resort-methods-ue4--ue5)
- [Optimization Sweep Steps (Pre-Milestone Checklist)](#optimization-sweep-steps-pre-milestone-checklist)
  - [Map Objects](#map-objects)
  - [Meshes / Models](#meshes--models)
  - [Lighting](#lighting)
  - [Volumetrics](#volumetrics)
  - [Post Processing](#post-processing)
  - [Streaming and Memory](#streaming-and-memory)
  - [Networking Sweep (Multiplayer Titles)](#networking-sweep-multiplayer-titles)
  - [Build and Cook Validation](#build-and-cook-validation)
- [Top 30 Most Common Mistakes](#top-30-most-common-mistakes)
- [CVars Quick Reference](#cvars-quick-reference)
  - [Nanite CVars (UE5 only)](#nanite-cvars-ue5-only)
  - [Lumen CVars (UE5 only)](#lumen-cvars-ue5-only)
  - [Virtual Shadow Maps CVars (UE5 only)](#virtual-shadow-maps-cvars-ue5-only)
  - [Streaming CVars (UE4 + UE5)](#streaming-cvars-ue4--ue5)
  - [Niagara CVars (UE5 primarily; some UE4)](#niagara-cvars-ue5-primarily-some-ue4)
  - [Replication CVars (UE4 + UE5)](#replication-cvars-ue4--ue5)
  - [Animation CVars (UE4 + UE5)](#animation-cvars-ue4--ue5)
  - [Materials and Post-Process CVars (UE4 + UE5)](#materials-and-post-process-cvars-ue4--ue5)
  - [GC and Code CVars (UE4 + UE5)](#gc-and-code-cvars-ue4--ue5)
  - [Occlusion, Volumetrics, and Environment CVars (UE4 + UE5)](#occlusion-volumetrics-and-environment-cvars-ue4--ue5)
- [UE4 vs UE5 Feature Mapping](#ue4-vs-ue5-feature-mapping)
  - [Render Feature Equivalence Table](#render-feature-equivalence-table)
  - [Key UPROPERTY Changes UE4 to UE5](#key-uproperty-changes-ue4-to-ue5)
  - [Upgrading: Removed, Renamed, Deprecated](#upgrading-removed-renamed-deprecated)
- [Profiling Patterns](#profiling-patterns)
  - [Common Frame Spike Patterns and Solutions (UE4 + UE5)](#common-frame-spike-patterns-and-solutions-ue4--ue5)
  - [TRACE_BOOKMARK Workflow for Automated Regression (UE5.3+)](#trace_bookmark-workflow-for-automated-regression-ue53)
  - [Identifying the Frame Budget Breakdown (UE4 + UE5)](#identifying-the-frame-budget-breakdown-ue4--ue5)
- [Networking Deep Dive](#networking-deep-dive)
  - [Conditional Replication Patterns (UE4 + UE5)](#conditional-replication-patterns-ue4--ue5)
  - [Replication Graph Spatial Grid Setup (UE4.20+ / UE5)](#replication-graph-spatial-grid-setup-ue420--ue5)
  - [Server-Side Move Validation (UE4 + UE5)](#server-side-move-validation-ue4--ue5)
- [Build, Cook, and Iteration](#build-cook-and-iteration)
  - [Derived Data Cache (DDC) Strategy (UE4 + UE5)](#derived-data-cache-ddc-strategy-ue4--ue5)
  - [Live Coding Safe Practices (UE4.22+ / UE5 default)](#live-coding-safe-practices-ue422--ue5-default)
  - [Module Organization for Large Projects (UE4 + UE5)](#module-organization-for-large-projects-ue4--ue5)
- [GC, Memory, and Container Patterns](#gc-memory-and-container-patterns)
  - [GC Clusters (UE4 + UE5)](#gc-clusters-ue4--ue5)
  - [UObject Allocation Patterns (UE4 + UE5)](#uobject-allocation-patterns-ue4--ue5)
  - [Container Performance Patterns (UE4 + UE5)](#container-performance-patterns-ue4--ue5)
- [Extended Reference: Materials and Shaders — Advanced Patterns](#extended-reference-materials-and-shaders--advanced-patterns)
  - [Dynamic Switch vs Static Switch — A Critical Distinction (UE4 + UE5)](#dynamic-switch-vs-static-switch--a-critical-distinction-ue4--ue5)
  - [Custom HLSL Node Reference (UE4 + UE5)](#custom-hlsl-node-reference-ue4--ue5)
  - [WPO Performance — Complete Guide (UE5 only)](#wpo-performance--complete-guide-ue5-only)
  - [Runtime Virtual Texture (RVT) — Complete Setup (UE4.23+ / UE5)](#runtime-virtual-texture-rvt--complete-setup-ue423--ue5)
- [Niagara VFX Advanced Patterns](#niagara-vfx-advanced-patterns)
  - [Niagara Scalability and Effect Types (UE4.25+ / UE5)](#niagara-scalability-and-effect-types-ue425--ue5)
  - [Niagara Data Channels (NDC) — Deep Dive (UE5.3+)](#niagara-data-channels-ndc--deep-dive-ue53)
  - [GPU Simulation — Fixed Bounds and Distance Fields (UE4 + UE5)](#gpu-simulation--fixed-bounds-and-distance-fields-ue4--ue5)
- [Audio Advanced Patterns](#audio-advanced-patterns)
  - [Sound Concurrency Deep Dive (UE4 + UE5)](#sound-concurrency-deep-dive-ue4--ue5)
  - [Stream Caching (UE4.24+ / UE5)](#stream-caching-ue424--ue5)
  - [Audio Mixer and Submix Architecture (UE4.24+ / UE5)](#audio-mixer-and-submix-architecture-ue424--ue5)
- [Extended Reference: World Partition Internals](#extended-reference-world-partition-internals)
  - [Runtime Streaming Grid Architecture (UE5 only)](#runtime-streaming-grid-architecture-ue5-only)
  - [HLOD in World Partition — Practical Setup (UE5 only)](#hlod-in-world-partition--practical-setup-ue5-only)
  - [OFPA Source Control Workflow (UE5 only)](#ofpa-source-control-workflow-ue5-only)
- [Blueprint Anti-Patterns](#blueprint-anti-patterns)
  - [Get All Actors Of Class — Detailed Analysis (UE4 + UE5)](#get-all-actors-of-class--detailed-analysis-ue4--ue5)
  - [Pure Functions — Execution Model Explained (UE4 + UE5)](#pure-functions--execution-model-explained-ue4--ue5)
  - [Soft Reference Memory Escape Patterns (UE4 + UE5)](#soft-reference-memory-escape-patterns-ue4--ue5)
  - [Blueprint VM Optimization Cheat Sheet (UE4 + UE5)](#blueprint-vm-optimization-cheat-sheet-ue4--ue5)
- [Tech Art Tricks](#tech-art-tricks)
  - [Foliage Nanite — Practical Decision Matrix (UE5 only)](#foliage-nanite--practical-decision-matrix-ue5-only)
  - [Custom Depth Stencil — Stencil Value Strategy (UE4 + UE5)](#custom-depth-stencil--stencil-value-strategy-ue4--ue5)
  - [Render Targets for Procedural Workflows (UE4 + UE5)](#render-targets-for-procedural-workflows-ue4--ue5)
  - [Lumen Surface Cache — Advanced Tuning (UE5 only)](#lumen-surface-cache--advanced-tuning-ue5-only)
- [ISPC — Shaders for the CPU (UE4 + UE5)](#ispc--shaders-for-the-cpu-ue4--ue5)
  - [What Is ISPC and the SPMD Model](#what-is-ispc-and-the-spmd-model)
  - [Compiling and Integrating ISPC with UE (UE4.23+ / UE5)](#compiling-and-integrating-ispc-with-ue-ue423--ue5)
  - [Where UE Already Uses ISPC (and How to A/B Test It)](#where-ue-already-uses-ispc-and-how-to-ab-test-it)
  - [ISPC Use-Case Scenarios](#ispc-use-case-scenarios)
  - [Advanced ISPC Patterns](#advanced-ispc-patterns)
  - [CPU vs ISPC vs GPU — Decision Matrix](#cpu-vs-ispc-vs-gpu--decision-matrix)
  - [Determinism, Profiling, and Gotchas](#determinism-profiling-and-gotchas)
- [Bibliography and Further Reading](#bibliography-and-further-reading)
  - [Talks (Unreal Fest, GDC)](#talks-unreal-fest-gdc)
  - [Blogs and Articles](#blogs-and-articles)
  - [Official Documentation (dev.epicgames.com)](#official-documentation-devepicgamescom)
  - [YouTube Channels](#youtube-channels)
  - [Repositories and Community References](#repositories-and-community-references)
  - [Epic Forums and Knowledge Base](#epic-forums-and-knowledge-base)
  - [ISPC](#ispc)

---

## Guidelines per Specialization

### General Tips **(UE4 + UE5)**

- Never optimize without profiling data. Guessing is slower and less reliable than measuring.
- The 80/20 rule applies: 20% of systems cause 80% of frame budget. Find that 20%.
- Scalability groups (`sg.ResolutionQuality`, `sg.ShadowQuality`, etc.) are your primary tools for broad platform targeting. Define scalability profiles in your project's `Config/DefaultScalability.ini` per quality tier (it overrides the engine's `BaseScalability.ini`).
- Console variables (`CVar`) are your primary tuning interface. Expose per-scalability-group CVars in `DefaultScalability.ini` rather than hardcoding values.
- Use Data Assets and Data Tables to externalize configuration. Designers can tune without recompilation.
- `FAutoConsoleVariableRef` enables any parameter to be live-tuned from the console or `.ini` without recompilation — prefer it over hardcoded constants for tunable systems.

---

### Code and Mechanics (Programmers / Gameplay Engineers) **(UE4 + UE5)**

Gameplay C++ code runs on the Game Thread by default. Every millisecond spent here is a millisecond the renderer waits.

**Common pitfalls:**

- **Raw `UObject*` without `UPROPERTY`** — invisible to GC, will become a dangling pointer when the object is collected. Always use `UPROPERTY()`, in UE5 with a `TObjectPtr<>` member type; `TObjectPtr<>` without `UPROPERTY()` does not keep the object alive either. **[UE5.4+]**: if you turn on incremental reachability (`gc.AllowIncrementalReachability 1`, experimental, off by default), objects held by raw pointer UPROPERTY members may be collected too early.
- **`TWeakObjectPtr::IsValid()` followed by `Get()`** — this checks validity twice (double cache miss into `GUObjectArray`). Use `if (UObject* Obj = Weak.Get()) { ... }` for a single check.
- **`std::shared_ptr<UObject>`** — GC has no knowledge of shared_ptr ref counts. Use `UPROPERTY` or `TStrongObjectPtr` for UObject lifetime. `TSharedPtr` is for non-UObject types only.
- **`FName` constructed from string literals in hot paths** — `FName(TEXT("spine_01"))` acquires a thread lock on the global name table every call. Cache as `static const FName`.
- **Constructing or loading assets in constructors** — the native constructor runs for the CDO and again for every instance (property values are then copied from the CDO). Never put runtime logic in constructors.
- **Changing `UPROPERTY` or `CreateDefaultSubobject` names between Live Coding sessions** — corrupts Blueprint assets. Requires full editor restart.
- **`this` captured in lambda delegates without weak protection** — if the actor is GC'd before the lambda fires, the capture is a dangling pointer. Use `AddWeakLambda` or `MakeWeakObjectPtr`.
- **`!= nullptr` vs `IsValid()` on UObjects** — a destroyed actor passes `!= nullptr` but fails `IsValid()`. Always use `IsValid()` for destroyed-object guards.

**Recommended practices:**

- Use `TObjectPtr<T>` for all UPROPERTY members in UE5. **[UE5 only]** Zero shipping cost, editor access tracking, incremental GC compatibility.
- Pre-allocate `TArray` before bulk inserts: `Array.Reserve(ExpectedCount)`.
- Use `Array.Reset()` instead of `Array.Empty()` when you intend to refill immediately — `Reset()` preserves the heap allocation (sets Num=0, leaves Max unchanged), while `Empty()` frees and reallocates. One allocation vs zero allocations per frame.
- Use `Array.RemoveAtSwap(Index)` instead of `RemoveAt(Index)` when order does not matter. `RemoveAtSwap` is O(1); `RemoveAt` is O(n).
- Use `TMap<FName, V>` instead of `TMap<FString, V>` for identifier maps. FName comparison is an O(1) integer compare; FString is O(n).
- Use `FFastArraySerializer` for arrays replicated over the network — only items you mark dirty are processed, removals from the middle are cheap, and clients get per-item add/change/remove callbacks. A plain replicated `TArray` also sends only changed elements, but it compares all of them and re-sends everything after a removed one. Trade-off: item order may differ on clients.
- Push Model replication: use `MARK_PROPERTY_DIRTY_FROM_NAME` and `bIsPushBased = true` in `GetLifetimeReplicatedProps`. Properties are only compared when marked dirty, saving per-frame polling on the server. **[UE4.25+]** It is opt-in: set `bWithPushModel = true` in `Target.cs` (needs a unique build environment, so a source build; only Editor targets have it by default) and `net.IsPushModelEnabled=1`. Without both, properties are polled as usual.
- Use `UE::Tasks` (UE5) or `AsyncTask`/`ParallelFor` to move work off the Game Thread. Never read or write UObject properties from worker threads without `FGCScopeGuard`.
- Use `TStrongObjectPtr` to safely pin UObjects against GC from non-game-thread contexts **[UE5.5+: lighter ref-counted implementation]**. **[UE5.5+]** `WeakPtr.Pin()` turns a `TWeakObjectPtr` into a `TStrongObjectPtr` in one step, safe off the Game Thread.
- Gate editor-only code with `#if WITH_EDITORONLY_DATA` (data fields) and `#if WITH_EDITOR` (functions).
- Prefer `FAutoConsoleVariableRef` for tunable parameters — live-tunable from the console or `.ini` without recompilation. `ECVF_RenderThreadSafe` only covers the render thread. For worker threads, use `TAutoConsoleVariable` with `GetValueOnAnyThread()`, or copy the value on the Game Thread and pass it into the task.
- `UE_LOG` is compiled out in Shipping and Test by default, but active categories still cost time in Development. Its arguments are evaluated only when that verbosity is enabled, so guard string building done *outside* the macro with `if (UE_LOG_ACTIVE(LogMyCategory, Verbose))`.

**Threading and async systems [UE5 only]:**

```cpp
// UE::Tasks — preferred modern async API:
UE::Tasks::Launch(UE_SOURCE_LOCATION, []() {
    // background work — no UObject access here
}, UE::Tasks::ETaskPriority::BackgroundNormal);

// FGCScopeGuard — prevents GC during worker UObject access (it does not stop Game Thread writes):
{
    FGCScopeGuard GCGuard;
    if (UMyObject* Obj = WeakObj.Get()) // captured TWeakObjectPtr; resolve it here, GC may have run before the guard
    {
        Obj->DoReadOnlyThing();
    }
}

// TStrongObjectPtr for thread-safe UObject lifetime pinning:
TStrongObjectPtr<UMyObject> PinnedObject(MyObject);
AsyncTask(ENamedThreads::AnyBackgroundThreadNormalTask, [PinnedObject]() {
    PinnedObject->DoWork();
});

// Marshal results back to the GameThread:
AsyncTask(ENamedThreads::GameThread, [Result]() {
    // Apply results to UObjects here
});
```

| System | Best For | Notes |
|---|---|---|
| `UE::Tasks` (UE5 new API) | Dependent task graphs, modern C++ | Cleaner API; same backend as TaskGraph |
| `TaskGraph` (`FFunctionGraphTask`) | Legacy code, dependent graphs | Being replaced by `UE::Tasks` |
| `AsyncTask` / `Async()` | Fire-and-forget background work | `EAsyncExecution::Thread` = dedicated OS thread |
| `FRunnable` / `FRunnableThread` | Long-lived, persistent background threads | Higher overhead; prefer for continuous systems |
| `ParallelFor` | Data-parallel loops | Avoid TMap writes inside the body |

Use `FCriticalSection` + `FScopeLock` (not `std::mutex`). Use `FRWLock` when reads significantly outnumber writes.

**FAutoConsoleVariableRef pattern:**
```cpp
namespace MySystem
{
    static float CollisionRadius = 120.f;
    static FAutoConsoleVariableRef CVar_CollisionRadius(
        TEXT("my.CollisionRadius"),
        CollisionRadius,
        TEXT("Radius used by proximity check system"),
        ECVF_Scalability
    );
}
```

**Push Model replication code:**
```cpp
// GetLifetimeReplicatedProps:
FDoRepLifetimeParams Params;
Params.bIsPushBased = true;
DOREPLIFETIME_WITH_PARAMS_FAST(AMyActor, Health, Params);

// Setter — MARK_PROPERTY_DIRTY on every change:
void AMyActor::SetHealth(float NewHealth)
{
    Health = NewHealth;
    MARK_PROPERTY_DIRTY_FROM_NAME(AMyActor, Health, this);
}
```

**Lambda delegate safety patterns:**
```cpp
// DANGEROUS: 'this' captured raw in a timer lambda:
GetWorldTimerManager().SetTimer(Handle, [this]() { DoThing(); }, 1.f, false);

// SAFE — AddWeakLambda:
SomeDelegate.AddWeakLambda(this, [this]() { DoThing(); });

// SAFE — explicit weak pointer:
auto WeakThis = MakeWeakObjectPtr(this);
GetWorldTimerManager().SetTimer(Handle, [WeakThis]() {
    if (WeakThis.IsValid()) WeakThis->DoThing();
}, 1.f, false);
```

**TWeakObjectPtr hot-path optimization:**
```cpp
// BAD: checks validity 3 times:
if (WeakPtr.IsValid()) { UObject* Obj = WeakPtr.Get(); if (IsValid(Obj)) ... }

// GOOD: single dereference with null check:
if (UObject* Obj = WeakPtr.Get()) { Obj->Foo(); Obj->Bar(); }
```

**Lesser-known tricks:**

- `TInlineAllocator<N>` keeps small arrays on the stack. Pass to functions via `TArrayView<T>` to preserve type compatibility.
- `FObjectInitializer::DoNotCreateDefaultSubobject(TEXT("CompName"))` in derived class constructors suppresses a parent's default subobject, but only one the parent made with `CreateOptionalDefaultSubobject` (e.g. `ACharacter`'s Mesh). For a plain `CreateDefaultSubobject` the engine logs an error (UE4: a warning) and creates it anyway.
- GC clustering (`gc.AssetClustreringEnabled 1`; the typo is in the engine, copy it exactly) can cut GC marking time by 50%+ for clustered assets. It is off by default in UE5 and only works in cooked builds. Asset and Actor clustering are in Project Settings > Engine > Garbage Collection; the Blueprint option (`gc.BlueprintClusteringEnabled`) was **[removed in UE5.3]**.
- `tick.AllowBatchedTicks` **[UE5.5+]** — groups similar tick functions and dispatches as batches to the Task Graph, reducing per-tick overhead.
- `GameplayDebugger` module — overlay runtime debug data in-game without polluting shipping code. Gate with `#if WITH_GAMEPLAY_DEBUGGER`.
- `MarkPendingKill` API is deprecated in UE5. Use `MarkAsGarbage()` and test with `IsValid(Obj)`.
- `FStringView` (UE4.27 + UE5): a non-owning view over an existing string buffer. Use it as the parameter type in functions to prevent implicit `FString` copies.
- Keep the live UObject count below ~200k as a good general practice. `gc.CreateGCClusters` is a global switch and already on by default. **[UE5.7+]** `gc.PerformGCWhileAsyncLoading 2` allows GC during async loading only when memory is low (`gc.LowMemory.MemoryThresholdMB`).

**Tools for this role:**
`stat unit`, Insights (cpu,frame), `Memreport -full`, Memory Insights

**CVars cheat sheet:**

| CVar | Default | Purpose | Engine |
|---|---|---|---|
| `gc.TimeBetweenPurgingPendingKillObjects` | 61.1 | Seconds between GC passes | UE4 + UE5 |
| `gc.MaxObjectsNotConsideredByGC` | 1 | Non-zero = startup objects go into a pool that GC never scans, 0 = off (`.ini` only, cooked builds) | UE4 + UE5 |
| `gc.AssetClustreringEnabled` (engine spelling) | 0 (UE4: 1) | GC clustering for assets, cooked builds only | UE4 + UE5 |
| `tick.AllowBatchedTicks` | 0 | Batch similar tick functions | UE5.5+ |
| `net.Iris.UseIrisReplication` | 0 | Enable Iris replication system (Experimental, Beta since UE5.7) | UE5.1+ |

---

### Blueprint Scripters **(UE4 + UE5)**

Every Blueprint node is a bytecode instruction interpreted by the VM. The VM overhead is real but manageable — 300 nodes executing once per event is often cheaper than 3 nodes executing every frame. Profile before rewriting Blueprints to C++.

**Common pitfalls:**

- **Tick enabled on every actor by default** — "Start with Tick Enabled" is checked by default. 200 actors with empty ticks = 200 per-frame VM dispatches. **[UE5.6+]** Blueprints with an empty Tick get it disabled automatically ([Tom Looman — UE 5.6 Performance Highlights](https://tomlooman.com/unreal-engine-5-6-performance-highlights/)). Uncheck in Class Defaults for every actor that doesn't need per-frame updates.
- **`Get All Actors Of Class` called in Tick or frequently** — collects every actor of that class (and its subclasses) through the UObject class hash and builds a new `TArray` on every call, so the cost grows with the number of matches. Catastrophically expensive. Use a manager/subsystem registration pattern or an octree instead (see the [detailed analysis](#get-all-actors-of-class--detailed-analysis-ue4--ue5)). Of the whole `Get All Actors...` family, **`Get All Actors With Interface` is the worst** — it not only iterates all actors, but for each actor it also iterates all classes it inherits from to check whether it implements the interface. *(contributed by [Urszula Kustra](https://www.linkedin.com/in/urszula-kustra/))*
- **Hard reference casts everywhere** — `Cast To BP_PlayerCharacter` placed in a UI widget loads the entire player character class (and every asset it references) into memory when the widget loads. One stray cast can add hundreds of MB of unexpected memory.
- **Pure functions wired to multiple nodes** — a pure function (green node, no exec pin) re-evaluates for every output consumer. Expensive computation wired to 3 nodes runs 3 times. Convert to impure (non-pure) and cache the result. **[UE5.5+]** This is easier to fight since UE5.5: right-click the pure function call in the Event Graph and choose **Show Exec Pins** — only that one call site is converted to an impure call. The option is available on most `CallFunction` nodes unless they override `UK2Node_CallFunction::CanToggleNodePurity`. *(contributed by [Urszula Kustra](https://www.linkedin.com/in/urszula-kustra/))*
- **`ForEachLoop` without break for search** — always iterates the full array. Use `ForEachLoopWithBreak` and wire the Break pin.
- **Spawning actors in Construction Script** — the engine blocks it: the Spawn Actor node cannot be placed there, and a spawn hidden in a function returns None with a log warning. C++ `OnConstruction` is not protected and runs on every property change in the editor, so there orphaned actors accumulate. Use Child Actor Components or spawn in BeginPlay.
- **Missing `Replicates = true`** in Class Defaults for networked actors — no variables replicate, no RPCs execute on remote machines.
- **`Make Array` inside Event Tick** — the array is emptied and rebuilt (heap allocation) every frame. Pre-allocate as a member variable.
- **`Delay` for cancellable timed logic** — cannot be cancelled. Use `Set Timer by Event` with a stored handle.
- **`Sequence` node misused for deferred work** — all outputs fire synchronously in the same frame; it does not spread work over time.

**Recommended practices:**

- Disable tick by default in Class Defaults. Enable via `Set Actor Tick Enabled` only when needed, disable again when no longer needed. The correct C++ initialization sequence:

```cpp
// C++ — set both flags in the constructor:
AMyActor::AMyActor()
{
    PrimaryActorTick.bCanEverTick = true;           // required, otherwise SetActorTickEnabled() is ignored
    PrimaryActorTick.bStartWithTickEnabled = false; // start disabled
}

void AMyActor::BeginPlay()
{
    Super::BeginPlay();
    SetActorTickEnabled(true); // now safe to enable/disable
}
```

If you leave `Start with Tick Enabled` on, a `SetActorTickEnabled(false)` made before BeginPlay (e.g. in the Construction Script) is overwritten when the actor initializes ([Epic Forums — SetActorTickEnabled bugged](https://forums.unrealengine.com/t/setactortickenabled-bugged/357835)).

- Set `Tick Interval (secs)` for actors that need periodic but not per-frame updates (AI checks, regeneration, proximity queries). 0.1s = 10 ticks/second. An actor never ticks more than once per frame, so an interval shorter than the frame time just means "every frame". Looping **timers** are different: with a rate below the frame time they fire several times per frame, so keep them at 0.05–0.1s or slower ([CBgameDev tick guide](https://www.cbgamedev.com/blog/quick-dev-tip-74-ue4-ue5-optimising-tick-rate)).
- Replace Tick polling with Event Dispatchers. A dispatcher fires only when state changes; a Tick check fires every frame regardless. This is architecturally the Observer pattern.
- Event mechanism selection:

| Mechanism | Direction | Coupling | Use Case |
|---|---|---|---|
| Event Dispatcher | One → Many (broadcast) | Loose | Score updates, player death, level events |
| Blueprint Interface (BPI) | One → One/Many (message) | Loose | "Can this actor be interacted with?" |
| Direct Cast | One → One | Tight (hard reference) | Internal communication within the same module |

- Use Blueprint Interfaces (BPI) for loose coupling instead of hard casts. **Important nuance**: if the interface function parameter type is a specific Blueprint class, that class still loads into memory. Use base types (Actor, Pawn) as parameter types to maintain the memory escape.
- **[C++]** When checking interfaces in C++, `Cast<IDummyInterface>(Object)` is faster than `Object->Implements<UDummyInterface>()`, because it does not iterate over all classes the object inherits from. Caveat: `Cast` only works for interfaces implemented in C++ — for interfaces added in Blueprint you still need `Implements`. *(contributed by [Urszula Kustra](https://www.linkedin.com/in/urszula-kustra/))*
  - **Source check (UE 5.5.4):** both calls walk the class hierarchy and its interface lists, so neither skips that work. The gain of `Cast` is that one lookup returns a usable interface pointer, while `Implements` only answers yes or no and you still need a cast to call the C++ interface.
- Cache costly Blueprint operations (component gets, cast results) in member variables. One cast in BeginPlay is fine. A cast in Tick is not.
- Use `Validated Get` (right-click the Get node of an object or class reference variable → Convert to Validated Get) instead of the Is Valid + Branch + Get triple pattern. Same result, one node instead of three, one `Is Valid` and `Is Not Valid` exec output.
- `Set Timer by Event` instead of `Delay` for cancellable timed logic. Delay cannot be cancelled; if the actor is destroyed mid-delay, the latent action is dropped and nothing after it ever runs, so don't put required cleanup there.
- Use **Soft Object References** (`TSoftObjectPtr`) for assets that should load on demand. Combine with `Async Load Asset`, but watch what you cast the result to: a `Cast To BP_X` node is itself a hard reference and loads `BP_X` together with the owning Blueprint. Cast to a lightweight native/base class or call an interface instead.
- Use `Size Map` (right-click asset → Size Map) regularly to audit reference footprint. Run it on UI Blueprints and GameInstance — these are the most common culprits for unexpected memory chains ([Tom Looman optimization talk](https://tomlooman.com/unreal-engine-optimization-talk/)).
- **Blueprint Nativization is gone in UE5.** **[Deprecated in UE5]**: Removed in UE5.0. The modern alternative is C++ Blueprint Function Libraries (`UFUNCTION(BlueprintCallable)`) for hot computation. C++ tight loops can run ~800× faster than equivalent Blueprint loops for math workloads ([Spacemarine658 — 5 tips to optimize your UE5 game!](https://www.youtube.com/watch?v=Z5pKkBNEyc0)).
- Use `UGameInstanceSubsystem` for global events and manager state. Persists across level transitions; avoids `Get All Actors Of Class` for manager lookups. Place global game events (currency change, pause) as Event Dispatchers on a `UGameInstanceSubsystem` — any Blueprint can bind without Tick and survives level transitions ([Global EventDispatchers](https://forums.unrealengine.com/t/global-eventdispatchers-in-gameinstance/485353)).
  - **[UE5]** Alternatively, integrate the **GameplayMessageRouter** plugin from Epic's [Lyra sample](https://dev.epicgames.com/documentation/en-us/unreal-engine/lyra-sample-game-in-unreal-engine). It ships a `GameInstanceSubsystem` with one generic delegate that accepts any struct as input, plus a generic AsyncAction node that reacts to that delegate — so you can create any number of global events without recompiling code. *(contributed by [Urszula Kustra](https://www.linkedin.com/in/urszula-kustra/))*
- Make items and characters `Primary Data Assets` (`UPrimaryDataAsset`), reference them from DataTable rows by `FPrimaryAssetId` or soft reference, and load via Asset Manager. Enables async loading and bundle-based streaming (load only the "UI" bundle for shop menus, full "Actor" bundle when spawning) ([Tom Looman Asset Manager guide](https://tomlooman.com/unreal-engine-asset-manager-async-loading/)).

**Actor Dormancy — an underrated multiplayer optimization [UE4 + UE5]:**

Without dormancy: ~15 ms of replication overhead in total, 99.3% waste rate. With `DormantAll`: 0.13 ms in total, zero waste ([Reddit UE5 dormancy benchmark](https://www.reddit.com/r/UnrealEngine5/comments/1lzi6xg/networking_optimization_in_unreal_engine_5_with/)). For static or rarely-changing actors (barrels, furniture, world props), dormancy eliminates the constant replication overhead.

```
DORM_Awake        — replicates normally, can be put to sleep later (default)
DORM_Never        — can never go dormant
DORM_Initial      — placed in the map: starts dormant for all connections
DORM_DormantAll   — dormant to all connections; call FlushNetDormancy() BEFORE changing replicated state
DORM_DormantPartial — per-connection dormancy control (Epic plans to deprecate it)
```

Blueprint nodes: `Set Net Dormancy`, `Flush Net Dormancy`.

**Tick Groups:** if Actor B reads a position set by Actor A, and both are in the same tick group, order is non-deterministic. Use `Add Tick Prerequisite Actor` sparingly — every prerequisite is resolved again each frame when the tick is queued, and adds a dependency that limits parallelism and batching. Prefer assigning different Tick Groups over a web of prerequisites ([Epic Forums: Tick Group vs Tick Prerequisite](https://forums.unrealengine.com/t/tick-group-vs-tick-prerequisite/1728813)).

UE5.5 adds the `tick.AllowBatchedTicks` CVar — when enabled, the engine groups similar tick functions and dispatches them to the Task Graph as batches, reducing per-tick overhead for actors with many instances ([Tom Looman — UE 5.5 Performance Highlights](https://tomlooman.com/unreal-engine-5-5-performance-highlights/)).

**Casting pitfall — the most important memory concept in Blueprint development:**

When you place `Cast To BP_Enemy` anywhere in a Blueprint graph, the VM reads the entire `BP_Enemy` class — including all of its hard-referenced assets — into memory at the time the owning Blueprint loads. This happens even if the cast branch never executes at runtime. A single `Cast To BP_PlayerCharacter` in a UI widget means the entire character class (and everything it references) is loaded when the widget loads ([Intax Blueprint VM performance guide](https://intaxwashere.github.io/blueprint-performance/)).

Soft Object References: a `Soft Class Reference to BP_Enemy` variable stores only the asset path — nothing is loaded until explicitly resolved. Pitfall: if you call `Load Asset` and wire the result into `Cast To BP_Enemy`, the cast node still hard-references `BP_Enemy`, so it loads together with the Blueprint that contains the node. Escape: use a lighter (ideally native) base class for the soft reference and cast to that base class or call an interface. Casting to `BP_Enemy` itself brings the hard reference back, even after the async load.

**GC and Construction Script rules:**

The Construction Script runs on every property change in the Details panel, every time an actor is moved in the editor, at level load in the editor/PIE, and whenever the actor is spawned at runtime. In cooked builds, actors placed in the level do not re-run it on load. What not to do in the Construction Script:
- Spawn actors: the engine blocks it (use Child Actor Components instead)
- Expensive synchronous work (blocking loads, big loops) — it stalls the editor thread on every change. Async is no way out: latent nodes such as `Delay` or `Async Load Asset` cannot be placed there
- Fetch references to other actors — they may not exist when the CS runs at level load
- Modify level state — the CS has no guaranteed execution order relative to other actors

**Lesser-known tricks:**

- `Instance Editable + Expose on Spawn` on a variable makes it an input pin on `Spawn Actor from Class` — eliminates post-spawn setter chains.
- `Tools > Find in Blueprints` (UE4: `Window` menu) provides project-wide search. **[UE5.4+]** Right-click a function call → Find References → `By Class Member (All)` for exact call-site discovery.
- `Tick Prerequisites` (`Add Tick Prerequisite Actor`) enforce actor ordering within a tick group, but each one is resolved again every frame when the tick is queued. Prefer assigning different Tick Groups over a web of prerequisites.
- Blueprint diff tool: right-click Blueprint → Revision Control → Diff Against Depot. Binary `.uasset` files cannot be diffed with standard text tools ([Kokku Games Blueprint diff guide](https://kokkugames.com/tutorial-stop-guessing-what-changed-in-your-blueprintsgit-blueprint-diff-inside-unreal-engine/)).
- Editor Utility Widgets (EUW) run Blueprint logic in the editor only. Use for batch operations, naming convention validation, and procedural level setup — without any runtime cost.
- `Get Class Defaults` node accesses CDO data without constructing an instance.
- Adaptive Net Update Frequency: `net.UseAdaptiveNetUpdateFrequency 1` — when enabled, the engine dynamically lowers the update rate to `MinNetUpdateFrequency` when no properties have changed ([Matt Gibson's replication settings guide](https://www.mattgibson.dev/blog/unreal-replication-settings)).

**Tools for this role:**
`stat game` (Blueprint Time), `stat unit`, Insights (cpu,frame), Size Map

---

### Level Design / Environment Art **(UE4 + UE5 unless tagged)**

Level design decisions — geometry placement, lighting configuration, streaming setup — have the broadest performance impact of any discipline because they affect nearly every other system simultaneously.

**Common pitfalls:**

- **Nanite enabled on simple meshes** **[UE5 only]** — Nanite clusters geometry for micro-polygon rendering. Meshes with fewer than ~300 triangles pay the cluster overhead without sufficient geometry to amortize it. In production tests, disabling Nanite on a handful of simple meshes yielded a ~3 ms gain with zero visual difference ([r/UnrealEngine5, 2025](https://www.reddit.com/r/UnrealEngine5/comments/1ot0ms4/nanite_warning_lower_performance_with_simples/)).
- **Nanite + Masked Material + WPO on foliage** **[UE5 only]** — forces the Programmable Rasterizer (material code runs in the raster pass), 2–4× more expensive than opaque Nanite. Disabling WPO shadow evaluation per-mesh can reduce shadow depth cost from 8 ms to 3 ms in foliage-heavy scenes ([StraySpark VSM blog](https://www.strayspark.studio/blog/virtual-shadow-map-optimization-open-worlds-ue5-7)).
- **Nanite overdraw from dense overlapping geometry** **[UE5 only]** — When geometry layers overlap densely (e.g. thick foliage, tightly packed rocks), Nanite renders all overlapping triangles. Visible as white-to-yellow areas in the `r.Nanite.Visualize Overdraw` mode ([Nanite for Artists | GDC 2024](https://www.youtube.com/watch?v=eoxYceDfKEM)).
- **Nanite Fallback Mesh left unreduced** **[UE5 only]** — with `Fallback Relative Error = 0`, or `Fallback Target = Percent Triangles` left at 100%, the fallback is identical to the source mesh. The default error is 1.0, which does reduce it. In projects with many unique meshes, fallback meshes can occupy 100–400 MB of VRAM ([Epic Forums, 2025](https://forums.unrealengine.com/t/nanite-fallback-mesh-buffers-vram-residence/2563974)).
- **VSM Page Pool too small for open world** **[UE5 only]** — the default at Epic shadow quality, 4096 pages (256 MB; High uses 2048, Low/Medium 512), overflows in large open worlds, causing shadow stippling artifacts. Caching static geometry separately (default since UE5.1) doubles that memory. Increase to `r.Shadow.Virtual.MaxPhysicalPages=8192` for open world PC/console targets.
- **HLOD left at "Lowest Detail LOD" for landscape** **[UE5.4+]** — produces a visually degraded gray blob. On the Landscape actor (Details > HLOD), set `HLOD Mesh Source LOD Policy` = Specific LOD and `HLOD Mesh Source LOD` = 4–5.
- **Auto-Save with OFPA active** **[UE5 only]** — every edited actor is its own package, so after a bulk edit Auto-Save writes thousands of files and stalls the editor. By default these are backups in `Saved/Autosaves`; only the Backup and Overwrite method **[UE5.2+]** saves the real actor files. Disable Auto-Save (Editor Preferences > Loading & Saving) and save manually.
- **Too many Point Lights with Cast Shadows** — each local VSM light maintains its own shadow pages. Dozens of cast-shadow point lights = instant page pool overflow and performance collapse.
- **Cull Distance Volumes absent in dense interiors** — without explicit cull distances, small props render at any distance. CPU-side culling is nearly free; not using it is a missed optimization.
- **Monolithic building meshes** **[UE5 only]** — a single "entire building" mesh gets 12 Lumen Cards by default, too few to cover its rooms. Interior surfaces without coverage do not bounce light and are black in reflections. Build modularly.

**Recommended practices:**

**Nanite tuning [UE5 only]:**
- Use Nanite for hero props, architecture, terrain, and rocky cliffs — not for simple flat planes, small cubes, or any mesh below ~300 triangles.
- Tune `r.Nanite.MaxPixelsPerEdge 2` on medium settings and `4` on low settings (from code or a device profile; it is not a scalability CVar) — large gains with minimal visual regression ([Intel UE5 Optimization Guide Ch.2](https://www.intel.com/content/www/us/en/developer/articles/technical/unreal-engine-optimization-chapter-2.html)).
- Configure fallback mesh settings:

```ini
; Per-mesh in Static Mesh Editor. UE5.3+: Fallback Target picks ONE of the two fields below
Fallback Target = Percent Triangles ; or Relative Error; Auto ignores both and uses error 1.0
Fallback Triangle Percent = 1-5%   ; aggressive reduction for decorative assets
Fallback Relative Error = 1.0      ; default; higher = more reduction, 0 = full copy of the source

; Project-wide (cook), UE5.6+:
[/Script/WindowsTargetPlatform.WindowsTargetSettings]
bGenerateNaniteFallbackMeshes=False   ; strip all fallbacks from the cook entirely
```

- Stop foliage WPO from invalidating cached shadows: set `Shadow Cache Invalidation Behavior = Rigid` **[UE5.3+]** on the component (Details > Lighting, advanced) or the Foliage Type. To drop WPO entirely on small plants, turn off `Evaluate World Position Offset` (it affects all passes, not just shadows).
- Set `World Position Offset Disable Distance` on foliage (in cm: 3000 for small plants, 8000 for trees; 0 = never disabled) — Nanite won't evaluate WPO for distant objects.
- For Nanite Tessellation **[UE5.3+, Experimental]**: use selectively on hero assets and key terrain features — it can double Nanite pass time if applied broadly. **[UE5.8+]** `r.Shadow.Virtual.Nanite.AllowTessellationDirectional=0` and `r.Shadow.Virtual.Nanite.AllowTessellationLocal=0` drop displacement from shadows.

```ini
r.Nanite.Tessellation=1        ; already the default in UE5.5+
r.Nanite.AllowTessellation=1   ; UE5.3-5.4 only, set in DefaultEngine.ini; removed in UE5.5
r.Nanite.DicingRate=2          ; default 2px — higher = less dense, cheaper
                               ; global, not per asset: 4-8 for low presets, 1-2 for close-up quality
                               ; not a scalability CVar: set it from code or a device profile
```

| Situation | Recommendation |
|---|---|
| Meshes < 300 triangles (simple cube, plane) | Traditional LOD / ISM |
| Meshes with Masked material and WPO (grass, leaves) | Traditional LOD or opaque Nanite geometry |
| Skeletal meshes (UE5.4 and older) | Traditional LOD (Nanite SK experimental from 5.5) |
| Translucent geometry (glass, water) | Traditional — Nanite does not support translucency |
| Foliage with opaque geometry leaves | Nanite + `Preserve Area` flag (**[UE5.7+]** `Shape Preservation` = Preserve Area or Voxelize) |

**World Partition [UE5 only]:**
- Use Runtime Grid Cell Size matching environment scale: 128 m (default) for most worlds, 64 m for dense cities, 256 m for sparse landscapes. Loading Range = 2× Cell Size.
- Data Layers: Runtime Data Layers for game state variations (peaceful vs. combat). External Data Layers **[UE5.4+]** for DLC. Avoid overlapping multiple Runtime Data Layers in the same spatial area — this multiplies cell count.
- Data Layers vs Level Instances — these are fundamentally different concepts:

| Use Case | Solution |
|---|---|
| DLC / seasonal content | External Data Layer (EDL) **[UE5.4+]** — content in a separate plugin |
| Game state (peaceful village vs. raided) | Runtime Data Layer |
| Repeating POIs (gas stations, houses) | Level Instance → Packed Level Actor |
| Modular building in multiple locations | Level Instance + Embedded (no runtime overhead) |

External Data Layers are NOT compatible with Level Instances — you cannot place a Level Instance inside an EDL, nor use an EDL inside a Level Instance. Regular Runtime Data Layers are fine: assign them to the Level Instance actor and its content inherits them ([xbloom.io WP Internals](https://xbloom.io/2025/10/24/unreals-world-partition-internals/)). Too many overlapping Data Layers + Runtime Grids produces a combinatorial explosion of streaming cells.

- Level Instances and Packed Level Actors: use PLA for repeating modular props (gas stations, buildings). PLAs batch identical meshes into ISMs (HISMs for non-Nanite meshes) when the packed Blueprint is created or updated in the editor, so update it after editing the source level. One PLA with 20 instances of the same mesh = 1 draw call ([KitBash3D Guide](https://help.kitbash3d.com/en/articles/12038349-a-quick-guide-packed-level-actors-level-instancing-in-unreal-engine-with-kitbash3d)).
- Runtime Cell Transformers **[UE5.5+]**: set Static Mobility on decorative props with no gameplay references, then add `WorldPartitionRuntimeCellTransformerISM` to World Settings > World Partition Setup > `Runtime Cells Transformer Stack` (empty by default). It batches non-replicated Static Mesh Actors into ISMs during Streaming Generation (PIE and cook).
- HLOD configuration: for Nanite meshes, use HLOD Layer Type = Instancing (no decimation). For non-Nanite large world objects, use Merged Mesh with appropriate LOD settings. Lumen's Far Field (hardware ray tracing, `r.LumenScene.FarField=1`, off by default) uses HLODs that are always loaded (not spatially loaded) and have their own built mesh, typically HLOD1.
- **Fast Geometry Streaming plugin [UE5.6+, Experimental]**: streams immutable static geometry without registering full actors and components, which cuts streaming hitches in dense worlds. Enable the plugin and add `FastGeoWorldPartitionRuntimeCellTransformer` to the same transformer stack ([Tom Looman — UE 5.6](https://tomlooman.com/unreal-engine-5-6-performance-highlights/)).
- Streaming switches, both off by default: `s.UseUnifiedTimeBudgetForStreaming 1` **[UE5.6+]** gives async loading and level streaming one shared time budget at the end of the frame; `s.ContinuouslyIncrementalGCWhileActorsPendingPurge` **[UE5.8+]** triggers incremental GC by the number of unloaded actors waiting to be purged.
- **Async physics bodies during streaming [UE5.6+, Experimental]**: `p.Chaos.EnableAsyncInitBody=1` with `LevelStreaming.AllowIncrementalPreRegisterComponents=1` and `LevelStreaming.AllowIncrementalPreUnregisterComponents=1` creates and destroys physics state asynchronously. All off by default; test thoroughly.
- OFPA best practices: disable Auto-Save for large WP scenes. Rename folders containing OFPA actors only after verifying and updating all references. Use `wp.Editor.DumpStreamingGenerationLog` to debug streaming cell assignments.

**Occlusion and culling:**
- HISM vs ISM in the Nanite era: HISM for non-Nanite foliage (hierarchical LOD + CPU occlusion). ISM for Nanite meshes (Nanite handles LOD/cull on GPU — HISM hierarchy is wasted CPU).
- Precomputed Visibility for closed indoor environments (dungeons, corridors): place Precomputed Visibility Volumes covering player-accessible areas, tick `Precompute Visibility` in World Settings and build lighting (needs `Allow Static Lighting`; not available in World Partition maps); the volumes alone do nothing. It hides only non-movable actors and Epic recommends it for small to medium levels ([Epic Docs: Visibility and Occlusion Culling](https://dev.epicgames.com/documentation/unreal-engine/visibility-and-occlusion-culling-in-unreal-engine)). Can reduce draw calls by 50–90% with zero runtime GPU cost.
- Cull Distance Volumes: set cull distances by bounding sphere size. Rule of thumb: `[Size 50, CullDistance 2000]` — cull props around 50 cm in diameter when farther than 20 m. The volume picks the entry with the *closest* size, so add a second pair with a large size and distance `0` (= never cull), otherwise big objects are culled at 20 m too. Affects only Static components.

**Lesser-known tricks:**

- `wp.Editor.DumpStreamingGenerationLog` — dumps a log of which actors ended up in which streaming cells. Output in `Saved/Logs/WorldPartition/`.
- Predictive streaming source for vehicles/fast movement: add a secondary Streaming Source component offset in the direction of velocity. Fills cells before the player arrives, eliminating pop-in. The default Streaming Source is purely reactive.
- Large actors spanning more than one cell size (churches, bridges) are "promoted" to a higher grid level and may load independently of normal cells — be aware of this when designing large structures.
- World Composition → World Partition migration: `UnrealEditor.exe "project.uproject" -run=WorldPartitionConvertCommandlet "MapName"`. It converts World Composition tiles and partitions their foliage itself; verify the result before deleting the old map.
- HZB Occlusion `r.HZBOcclusion` — `0` = hardware occlusion queries (default), `1` = HZB, `2` = force HZB. If you enabled it, set it back to `0` to test whether HZB is causing false occlusion culling artifacts (rare bug in some UE5 versions with fast camera rotation).
- `r.Nanite.Streaming.StreamingPoolSize` — controls Nanite geometry streaming pool. Default 512 MB. Reduce for memory-constrained platforms.
- VSM diagnostics:

```
r.Shadow.Virtual.ShowStats 1          ; page pool usage (UE5.7+: r.Shadow.Virtual.Stats.Visible 1); the log also warns "Virtual Shadow Map Page Pool overflow"
NaniteStats VirtualShadowMaps         ; Nanite cost of rendering the shadow pages
r.Shadow.Virtual.Cache.DrawInvalidatingBounds 1  ; UE5.0-5.6: heat map of what invalidates the cache (2 = static only, 3 = dynamic only)
viewmode VisualizeVirtualShadowMap    ; needed first: the CVar below only picks the channel
r.Shadow.Virtual.Visualize cache      ; green = cached, red = uncached, blue = only the static page is cached
```

**Tools for this role:**
Nanite Visualization modes, Lumen Surface Cache view, VSM Visualize, `stat nanite`, `NaniteStats VirtualShadowMaps`, `r.Shadow.Virtual.ShowStats 1`, `stat initviews`, `show LOD`, `show Bounds`

**CVars cheat sheet:**

| CVar | Default | Notes | Engine |
|---|---|---|---|
| `r.Nanite.MaxPixelsPerEdge` | 1 | Higher = fewer triangles, faster | UE5 only |
| `r.Nanite.Streaming.StreamingPoolSize` | 512 (MB) | Nanite geometry pool size | UE5 only |
| `r.Shadow.Virtual.MaxPhysicalPages` | 4096 (Epic), 2048 (High), 512 (Low/Medium) | Increase to 8192 for open worlds | UE5 only |
| `r.Shadow.Virtual.Cache.DrawInvalidatingBounds` | 0 | 1 = heat-mapped bounds of VSM cache invalidators | UE5.0–5.6 |
| `r.HZBOcclusion` | 0 | 0 = hardware occlusion queries, 1 = HZB, 2 = force HZB | UE4 + UE5 |
| `Cell Size` (World Settings > World Partition Setup, not a CVar) | 12800 | World Partition cell size in cm. To test loading ranges: `wp.Runtime.OverrideRuntimeLoadingRange -grid=<name> -range=<cm>` (UE5.5+) | UE5 only |

---

### Materials / Shader Authors **(UE4 + UE5)**

Shaders are the silent bottleneck. High instruction count hurts fill rate; too many unique shaders hurts PSO compilation and Nanite shading bins.

**Common pitfalls:**

- **Static Switch explosion** — every Static Switch Parameter doubles compiled permutations. N switches = 2ᴺ permutations. With 8 switches in a master material, that is up to 256 shader variants compiled to disk, each needing a PSO (UE compiles only the combinations your Material Instances actually use, so audit those). Static Switches have zero runtime cost but blow up cook time and memory if overused. Keep master materials to fewer than 6 static switches; use separate master materials for fundamentally different shading models. Every combination of settings is a separate shader from the GPU's perspective ([Epic's Knowledge Base on shader permutations](https://forums.unrealengine.com/t/knowledge-base-understanding-shader-permutations/264928)).
- **Dynamic Switch vs Static Switch distinction** — a dynamic switch (an `If` or `Lerp` driven by a scalar parameter, or the `Switch` node **[UE5.2+]**) compiles BOTH branches into the shader; both consume instruction budget even when not taken. They do not add PSOs, though: it is static permutations that multiply PSOs and PSO changes, which is what causes context rolls on AMD GPUs. Use Static Switches for quality tier variations; use dynamic switches only when the change happens at runtime per-instance.
- **Texture Sampler limit** — base hardware limit is 16 samplers per shader. Exceeding this is a compile error, and the mesh renders with the Default Material. UE has 13 slots for use before engine reserves are consumed. Audit with the Material Stats window.
- **Dynamic Material Instance created per-frame** — `CreateDynamicMaterialInstance` allocates a new UObject on the heap. Pool MIDs: create once, store, update parameters only.
- **Custom HLSL node pitfalls** — TEXCOORD overflow (limit of 8 UV interpolators, 16 scalars shared with `VertexInterpolator` nodes; same in UE5), texture sampling requires `Texture2DSample(Tex, TexSampler, UV)` not `tex2D()` in SM5, the HLSL compiler aggressively unrolls loops (add `[loop]` attribute for dynamic counts), and helper functions can be wrapped in a struct declaration or included via `#include "/Engine/Private/Common.ush"`.
- **Translucency overuse** — translucent objects render in a separate pass that depth-tests against opaque geometry but does not write depth, so overlapping layers never occlude each other. Layered translucency (many overlapping transparent meshes) is the fastest way to destroy fill rate.
- **PDO shadow pass limitations** — Pixel Depth Offset does not run during the shadow depth pass, causing severe self-shadowing artifacts. PDO also forces materials off Nanite's fixed-function raster path into the slower programmable one. **[UE5 only]** Lumen ghosting: when PDO is active and Lumen's temporal GI is accumulating, displaced pixels cause smearing during camera movement. Nanite Tessellation (UE5.3+) is a better alternative for displacement with correct shadows.
- **WPO + Nanite per-cluster culling** **[UE5 only]** — the `Max World Position Offset Displacement` setting in the material controls Nanite's per-cluster culling for WPO. Setting it too high makes culling useless; `0` (default) means *no maximum*: it does not disable WPO, but culling bounds are not extended either, so moving clusters can pop. Non-zero values clamp the offset per axis. Set it to the tightest accurate value for each material.
- **Material Complexity not measured** — a material with 200+ instructions in the pixel shader will saturate fill rate on mid-range hardware. Target <100 instructions for non-hero background surfaces.

**Recommended practices:**

- Use `Material Stats` window (the statistics panel in Material Editor) to monitor instruction count, sampler count, and interpolator usage per shader permutation.
- Use `Material Layers` (UE5 Material Layer Functions) to compose surface variations without separate master materials.
- Use `Material Quality Switch` node to route through Low/Medium/High/Epic branches, controlled by `r.MaterialQualityLevel` (mind the order: 0 = Low, 2 = Medium, 1 = High, 3 = Epic). Stock scalability sets 1 even at the Epic tier, so an Epic-only branch needs a manual 3. Strip expensive features (normal map blending, distance-based roughness variation) on lower settings without maintaining separate master materials.
- Use **Shared Wrap sampler** for textures using the same wrap mode. UE packs multiple textures into a single sampler slot — this allows up to 128 textures per shader (vs. the default 16 hardware limit) ([Reddit discovery thread](https://www.reddit.com/r/unrealengine/comments/3myppm/til_you_can_use_more_than_16_texture_samplers_by/)). On any `Texture Sample` node, set `Sampler Source → Shared: Wrap` (or `Shared: Clamp`). Trade-off: all textures using the shared sampler must use the same wrapping mode.
- Use `VertexInterpolator` node for expensive per-pixel calculations that can be pre-computed per-vertex. Moves cost from pixel shader to vertex shader — massive fill rate gain when a mesh covers far more pixels than it has vertices. Not on Nanite meshes **[UE5.1+]**: there the interpolator code runs for all three triangle vertices in every shaded pixel, so it can cost more than plain per-pixel math.
- **[UE5 only] Substrate** (Beta in UE5.5–5.6, production-ready since UE5.7): Material Layer Functions within Substrate allow physically-based slab stacking. Enable it in `Project Settings > Rendering > Substrate`; **[UE5.7+]** new projects have it on by default. Existing materials work without conversion.
- **[UE5 only] Nanite + opaque materials**: Nanite shades in bins, and each Material Instance gets its own bin **[UE5.4+]**, even when instances share one shader. Minimizing unique materials is more impactful in a Nanite scene than reducing polygon count. Merging variants into one master saves permutations and PSOs, not bins; to save bins, share one instance and vary it with Custom Primitive Data.
- Use `Blend Mode: Masked` whenever binary opacity suffices — Masked runs a depth pre-pass then shades surviving quads once. Translucent skips depth prepass and shades every pixel every time.
- Pack multiple single-channel data maps into one RGBA texture and use component masks: R = AO, G = Roughness, B = Metallic. One texture fetch returns four values. Set sRGB = Off on packed textures.
- `Material Attributes` (enable `Use Material Attributes` on a material or function) collapses all inputs/outputs into a single `MaterialAttributes` pin. Use `BlendMaterialAttributes` to lerp between two attribute structs — ideal for layered materials (BaseLayer → WetnessLayer → SnowLayer) without spaghetti wiring.
- Use `VertexInterpolator` node for pre-computable-per-vertex data. Moves cost from pixel shader to vertex shader (non-Nanite meshes only, see above).
- Classic tessellation is removed in UE5.0 **[Deprecated in UE5]**. Use Nanite Tessellation: tick `Enable Tessellation` in the material and drive `Displacement`; no plugin is needed. **[UE5.3–5.4]** needs `r.Nanite.Tessellation=1` and `r.Nanite.AllowTessellation=1` in `DefaultEngine.ini`; **[UE5.5+]** it is on by default, though Epic's docs still label it experimental. The Nanite Displaced Mesh plugin is a separate tool that bakes displacement offline.
- For translucency: prefer `Blend Mode: Masked` for binary opacity. Translucency lighting modes by cost:

| Mode | Cost | Quality | Use Case |
|---|---|---|---|
| `Volumetric PerVertex NonDirectional` | Cheapest | Flat lighting, evaluated per vertex | Dense smoke/fog sprites |
| `Volumetric NonDirectional` | Cheapest per-pixel mode | Flat lighting | Smoke, fog |
| `Surface Translucency Volume` | Medium | GI approximate | Water, semi-transparent props |
| `Surface Forward Shading` | Expensive | Full PBR + specular | Glass, gems, hero props |

Refraction forces a scene color capture (read-before-write) — very expensive. For secondary materials, consider fake refraction via normal-mapped distortion.

**WPO CVars:**
```
r.Shadow.Virtual.Clipmap.WPODisableDistance 1
r.Shadow.Virtual.NonNanite.IncludeInCoarsePages 0
```
The first (**[UE5.4+]**, on by default) stops WPO animation in distant shadow clipmap levels based on each primitive's `World Position Offset Disable Distance`, so set that distance. WPO movement that invalidates VSM shadow cache pages is the main source of WPO performance regression on dense foliage; set `Shadow Cache Invalidation Behavior = Rigid` on components that do not need moving shadows. The older `r.Shadow.Virtual.Cache.MaxMaterialPositionInvalidationRange` does not exist in UE5.3 and later.

**Lesser-known tricks:**

- `r.ShaderPipelineCache.Enabled 1` and PSO pre-compilation from captured PSO caches can eliminate first-draw stutter. Capture PSOs during QA and ship the cache.
- **PSO precaching [UE5.3+]** (`r.PSOPrecaching`, on by default) compiles likely PSOs in the background when components load, so captured caches only cover what it misses. Cooked builds already contain compiled shaders: the first-use stall is PSO creation. Keep the loading screen up until `FShaderPipelineCache::NumPrecompilesRemaining()` returns 0. Find misses with `r.PSOPrecache.Validation=2` and `stat PSOPrecache`, launching with `-clearPSODriverCache`.
- **Advanced Shader Delivery [UE5.8+, Windows D3D12]**: `ASDTool` builds a PSO database from a cooked game so the store can deliver PSOs precompiled. Microsoft names UE 5.8.4, Windows 11 24H2+ and, for now, the Microsoft Store and Xbox app; Steam and Epic Games Store are announced ([Microsoft](https://devblogs.microsoft.com/directx/advanced-shader-delivery-is-available-now-across-hardware/)). Keep PSO precaching on.
- Strip shaders you never ship: `r.128BitBPPSCompilation.Allow=0` **[UE5.7+]** (Epic: up to about 50,000 shaders), `r.MegaLights.Supported=0` **[UE5.8+]**, `r.RayTracing.Shadows.Supported=0` **[UE5.9+]**. All three are read-only, so set them in `DefaultEngine.ini`.
- Custom HLSL nodes can read `View.ViewToClip`, `View.TranslatedWorldToView`, and other view-uniform data. Document what uniforms you reference.
- Tiling atlases vs. Texture Arrays: use `Texture2DArray` when you need to sample many variants of the same resolution/format in one shader.
- For 1D gradient LUTs (color ramp, SSS falloff): store as a 256×1 or 256×16 texture. One texture fetch replaces an expensive math chain.
- `Material Quality Switch` routes execution based on `r.MaterialQualityLevel` — use it to strip expensive features at lower quality without maintaining separate master materials.

**Tools for this role:**
Material Stats panel, Shader Complexity View Mode, Quad Overdraw View Mode, `stat shadercompiling`, RenderDoc shader debugger

**CVars cheat sheet:**

| CVar | Default | Notes | Engine |
|---|---|---|---|
| `r.MaxAnisotropy` | 4 (code); `sg.TextureQuality` sets 4 on High, 8 on Epic | Texture filter quality | UE4 + UE5 |
| `r.PSOPrecaching` | 1 (0 in UE5.1–5.2) | Compile likely PSOs ahead of first use | UE5.1+ |
| `r.Nanite.Tessellation` | 1 (0 in UE5.3–5.4) | Enable Nanite displacement | UE5.3+ |
| `r.Nanite.DicingRate` | 2 | Micropolygon size in pixels (higher = cheaper) | UE5.3+ |
| `r.ShaderPipelineCache.Enabled` | 1 (0 in UE4–UE5.0, except Mac) | PSO cache usage | UE4 + UE5 |
| `r.MaterialQualityLevel` | 1 | 0=Low, 1=High, 2=Medium, 3=Epic (not in order) | UE4 + UE5 |

---

### Meshes / 3D Art **(UE4 + UE5)**

**Common pitfalls:**

- **Nanite on foliage cards** **[UE5 only]** — alpha-masked foliage (leaves as cards) with WPO triggers Programmable Rasterizer on every triangle, including masked ones. Each shadow pass is also affected. Best practice: use full opaque geometry for Nanite foliage leaves, or disable Nanite and use HISM LODs.
- **Fallback mesh too high-poly** **[UE5 only]** — `Fallback Relative Error = 0` keeps an exact copy of the source: for a 500k polygon source mesh, the fallback is also 500k polygons. The default is 1.0, so check assets that override it. For decorative assets set `Fallback Target = Percent Triangles` **[UE5.3+]** with `Fallback Triangle Percent = 1–5%`, or raise `Fallback Relative Error` above 1.0.
- **Nanite Foliage WPO incompatibility** **[UE5 only]** — Nanite runs per-vertex WPO wind animation only through its programmable raster path, which is slower than the fixed-function path. Solutions: (1) Pivot Painter 2 — bake pivot data into UV channels, disable unused Wind Settings groups to remove instructions; (2) Hybrid setup — a traditional mesh with WPO wind for hero plants near the camera, a Nanite mesh with instance-level sway only for the rest (two assets: Nanite is set per mesh, so one mesh cannot mix both across its LODs); (3) Per-Instance Custom Data — instance animation (rotation around base pivot) for subtle swaying ([StraySpark Nanite foliage guide](https://www.strayspark.studio/blog/nanite-foliage-ue5-complete-guide)). **[UE5.7+, Experimental]** Nanite Foliage targets this case: plants are built from reusable branch meshes (Nanite Assemblies), wind uses skinning instead of WPO, and distant foliage turns into voxels (`Shape Preservation = Voxelize`). It is built for real leaf geometry, not alpha masks ([Epic docs](https://dev.epicgames.com/documentation/en-us/unreal-engine/nanite-foliage)).
- **Procedural foliage collision trap** — enabling collision on procedurally spawned foliage kills performance (the physics engine iterates all instances). The Kite Demo deliberately has no foliage collision. Use a proximity sphere around the player with separate simplified collision proxies.
- **Collision meshes too detailed** — complex collision (`Use Complex as Simple`) on dense static meshes is expensive for physics queries. It has no effect on Lumen HWRT: the BLAS is built from the render mesh (for Nanite, the fallback mesh, or in new **[UE5.6+]** projects a separate ray tracing proxy), not from collision. Use simplified custom collision or box/sphere primitives for most props.
- **No LODs on non-Nanite meshes** — skeletal meshes, translucent meshes, and any mesh not using Nanite need LODs. Imported meshes get none unless you ask: set an `LOD Group` or raise `Number of LODs` to generate them with the built-in reduction, or author them by hand. A 50k polygon character without LODs tanks GPU fill rate at medium distance.
- **Unique materials per mesh in non-Nanite scene** — each unique material on a mesh requires a separate draw call. Merge materials using texture atlases.
- **Lightmap UVs overlapping or too dense** — overlapping lightmap UVs produce lighting artifacts; too-dense packing wastes texture memory.

**Recommended practices:**

- **Nanite: use for hero props, architecture, and terrain — not for simple geometry**: Triangle threshold ~300. Below that, ISM/HISM batching is usually cheaper.
- **Nanite Fallback Mesh**: Set `Fallback Target = Percent Triangles` and `Fallback Triangle Percent = 1–5%` for decorative assets. For cook-time removal of all fallbacks **[UE5.6+]**: `bGenerateNaniteFallbackMeshes=False` in target platform settings. Verify non-Nanite render paths visually.
- **WPO Disable Distance [UE5 only]**: Set it (in cm) on the Static Mesh Component or the Foliage Type, not in the Static Mesh Editor. Small foliage: 30 m. Large trees: 80 m. Hero props requiring wind animation: 150 m or leave enabled.
- **Distance Field Resolution Scale**: Set to 0.5 for background geometry, 1.0 for hero props, 2.0 for Lumen-critical geometry.
- **Merge Actors** for static background props that will never be individually referenced by gameplay. Reduces draw calls but sacrifices per-element LOD. Use Runtime Cell Transformers (World Partition, **[UE5.5+]**) as a non-destructive alternative.
- **GPU Skin Cache [UE4 + UE5]**: Tick `Support Compute Skin Cache` in Project Settings > Rendering > Optimizations (`r.SkinCache.CompileShaders=1`, off by default). Moves skeletal mesh skinning to GPU compute, freeing vertex shader slots and reducing CPU overhead. Required for Recompute Tangents and ray-traced skinned meshes; meshes with a Mesh Deformer bypass it. `r.SkinCache.Mode` is already 1 by default and does nothing without those shaders.
- **Mesh Deformer [UE5 only]**: Replaces morph target deformation with a compute shader path. More efficient for face shapes and body morphs at scale. Not supported on Nanite Skeletal Meshes ([Epic staff on the UE forums, March 2026, UE5.7](https://forums.unrealengine.com/t/crash-with-deformer-graph-on-nanite-mesh/2719086)), so keep Nanite off on meshes that use one.
- For collision on vegetation and foliage: use simple convex hull or even no collision. Never use complex-as-simple for foliage.
- Foliage density scalability (affects only Foliage Types with `Enable Density Scaling` ticked, off by default):

```ini
[FoliageQuality@0]
foliage.DensityScale=0.4
[FoliageQuality@2]
foliage.DensityScale=1.0
```

**Lesser-known tricks:**

- **Nanite Skeletal Mesh [UE5.5+, Experimental]**: Significant FPS gains in crowd scenes (~22 FPS → 55+ FPS in a 500-character scene). Enable it per asset in the Skeletal Mesh Editor (`Nanite Settings`) ([The Future of Nanite Foliage | Unreal Fest Stockholm 2025](https://www.youtube.com/watch?v=aZr-mWAzoTg)).
- **Nanite Preserve Area flag**: for foliage with Nanite enabled, set Preserve Area (**[UE5.7+]** `Shape Preservation` = Preserve Area or Voxelize) to maintain silhouette accuracy at distant LODs.
- **`NaniteStats` console command** — shows per-frame Nanite cluster and instance stats beyond what `stat nanite` shows. Streaming has its own group: `stat NaniteStreaming` **[UE5.2+]**.
- Quad Overdraw View Mode (`View → Optimization Viewmodes → Shader Complexity & Quads`) reveals how many GPU quads are wasted by sub-pixel triangles. When a triangle is smaller than one quad, the GPU still shades all 4 pixels — 75% wasted work.

**Tools for this role:**
Nanite Overdraw view mode, LOD Coloration view, `stat nanite`, `stat scenerendering`, Static Mesh Editor (Nanite fallback settings)

---

### Lights and Shadows **(UE4 + UE5)**

**Common pitfalls:**

- **Many Point Lights with Cast Shadows enabled** — all VSM lights share one physical page pool, and every shadow-casting local light takes its own pages from it. Dozens of cast-shadow point lights with overlapping radii = page pool overflow, stipple artifacts, and severe performance degradation.
- **Stationary Directional Light without CSM tuning [UE4, or UE5 with VSM disabled]** — default CSM settings are generous. `CascadeDistributionExponent`, `DynamicShadowCascades`, and `DynamicShadowDistanceStationaryLight` all need per-project tuning.
- **Lumen left at Epic Scalability defaults** **[UE5 only]** — Epic scalability targets high-end benchmarking hardware. Default `TracingOctahedronResolution`, `DownsampleFactor`, and `MaxTraceDistance` are too expensive for mid-range console targets without tuning.
- **Lumen emissive lighting transients** **[UE5 only]** — emissive lighting through Lumen has no historical data after a cut or level load. Visible GI flickering for 0.5–2 seconds after cuts. Mitigation: back critical emissive sources with a Point/Spot Light for stable GI. Enable the `Emissive Light Source` checkbox on an actor to prevent the Surface Cache from culling it.
- **Monolithic building meshes killing Lumen Card generation** **[UE5 only]** — a single "entire building" mesh gets 12 Lumen Cards by default, too few to cover its rooms. Interior surfaces without coverage do not bounce light and are black in reflections. Build modularly — separate meshes for walls, floors, ceilings — for correct Lumen GI coverage inside ([Unreal Fest Gold Coast 2024](https://www.youtube.com/watch?v=szgnZx2b0Zg)).
- **VSM Page Pool overflowing in open worlds** **[UE5 only]** — the default 4096 pages (Epic shadow quality; High is only 2048) is appropriate for linear games but too small for open-world projects. An overflowed page pool produces visible stippling patterns when rotating the camera ([StraySpark VSM Deep Dive](https://www.strayspark.studio/blog/virtual-shadow-map-optimization-open-worlds-ue5-7)).

**Recommended practices:**

**[UE4, or UE5 with baked lighting] Stationary Light workflow:**
- **[UE5.5+]** Turn on `Allow Static Lighting` in Project Settings first: new projects start with it off, and without it nothing is baked. World Partition maps also force baked lighting off ([details](PCConfigurationsSpecs.md#31-indie-game-stylized-low-poly-or-2d3d-hybrid)).
- Use Stationary Directional + Stationary Sky for the main outdoor lighting. Bakes indirect; dynamic shadows handled by CSM.
- Stationary Point/Spot lights bake indirect light plus the shadows of static geometry (distance field shadow maps, one of 4 channels); each movable object adds two dynamic per-object shadows per light.
- Never exceed 4 overlapping Stationary lights — UE4 falls back to dynamic for the 5th.
- Use GPU Lightmass for baking — 5–10× faster than CPU Lightmass. It is a plugin **[UE4.26+ / UE5]**: off by default, Windows + DXR GPU only, and still marked Beta in UE5.9.

**[UE5 only] Hardware vs Software Lumen decision matrix:**

| Consideration | Software Lumen | Hardware Lumen |
|---|---|---|
| GPU requirement | Any (DX12/Vulkan); on DX12 it needs SM6 in **[UE5.5+]** | RT hardware required |
| Skinned mesh GI | No | Yes |
| Far Field (beyond Max Trace Distance, 200 m by default) | No | Yes (uses HLOD1) |
| Small objects (largest face < ~10×10 cm) | Excluded from Surface Cache | Same cut-off, but rays hit triangles instead of distance fields |
| Reflections | Surface Cache (approximate) | Surface Cache by default; Hit Lighting (full material eval) is opt-in with `Ray Lighting Mode` |
| Use case | Broad platform, consoles up to UE5.5 | Consoles from UE5.6, archviz, film, Metahuman GI |

When to use Software: broad platform support, console games up to UE5.5. When to use Hardware: archviz, scenes with many mirror-like reflections, cinematic animations with Metahuman GI ([NVIDIA UE5.4 RT Guide](https://dlss.download.nvidia.com/uebinarypackages/Documentation/UE5+Raytracing+Guideline+v5.4.pdf)).

**[UE5.6+]** The balance shifts toward Hardware Lumen: Epic now recommends it as the console default for both 30 and 60 fps. It still costs more than Software Lumen, so keep the ray tracing scene lean (Epic's console guideline: under ~100,000 instances after culling, few overlapping meshes). Software Lumen remains the fallback, but its mesh SDF detail traces are deprecated and off by default (`r.Lumen.TraceMeshSDFs 0`).

**[UE5 only] Lumen Surface Cache:**
- An object's largest face must be at least ~10×10 cm to enter the Surface Cache (`r.LumenScene.SurfaceCache.MeshCardsMinSize`, default 10); with `Emissive Light Source` on, ~4.5×4.5 cm is enough. Yellow objects in GI = culled (too distant or too small).
- Build modularly — the interior of a building as separate meshes. A single large "building" mesh will not generate correct cards for the interior.
- Raise `Max Lumen Mesh Cards` (Static Mesh Editor → Build Settings) above its default of 12 for interior-critical meshes that cannot be split into modules (rooms need more cards than simple exterior props).

**[UE5 only] Lumen tuning:**
```ini
; GI quality reduction (measure on your target):
r.Lumen.ScreenProbeGather.TracingOctahedronResolution=4   ; default 8, clamped to 4-16; lower = cheaper, noisier
r.Lumen.ScreenProbeGather.DownsampleFactor=32             ; probe spacing in pixels, HIGHER = cheaper (High 32, Epic 16, Cinematic 8)
r.Lumen.ScreenProbeGather.IntegrateDownsampleFactor=2     ; [UE5.6+] ~3x faster integration pass, but softer normals and more noise

; Reflection quality reduction:
r.Lumen.Reflections.DownsampleFactor=2
r.Lumen.Reflections.MaxRoughnessToTrace=0.2               ; default 0.4 (UE5.4+: -1 = use the Post Process value, 0.4), lower = fewer surfaces get dedicated reflection rays

; Far Field (open worlds, requires HLOD1):
r.LumenScene.FarField=1
r.LumenScene.FarField.OcclusionOnly=1                      ; [UE5.6+] ~50% cheaper Far Field, but its geometry then only blocks light

; Firefly suppression (default 10 in UE5.6+, 40 in UE5.1-5.5):
r.Lumen.ScreenProbeGather.MaxRayIntensity=10
```

- **Lumen Lite [UE5.8+, Beta]**: Medium GI (`sg.GlobalIlluminationQuality 1`) now runs an irradiance-field gather that Epic calls twice as fast as High; with `sg.ReflectionQuality 1`, reflections fall back to SSR. It targets 60 fps on Switch 2 and mid-spec PC. Before 5.8, Medium switched Lumen GI off.

Sources: [StraySpark Lumen 60fps Guide](https://www.strayspark.studio/blog/ue5-lumen-optimization-60fps), [Tom Looman UE5.6 Highlights](https://tomlooman.com/unreal-engine-5-6-performance-highlights/)

**[UE5 only] VSM tuning:**
```ini
r.Shadow.Virtual.MaxPhysicalPages=8192   ; for open world (High 2048, Epic 4096, Cinematic 8192)
r.Nanite.AsyncRasterization.ShadowDepths=1  ; Nanite shadow raster on async compute; default 0 since UE5.4, so profile it
r.Shadow.Virtual.AsyncProjection=1       ; [UE5.9+] VSM projection on async compute (default 0)
r.Shadow.Virtual.ResolutionLodBiasDirectionalMoving=0.5  ; cheaper pages while the sun itself moves (time of day), not the camera
r.Shadow.Virtual.NonNanite.IncludeInCoarsePages=0        ; large gains for foliage-heavy scenes
r.Shadow.Virtual.Cache.MaxPageAgeSinceLastRequest=20     ; [UE5.4+] default 1000 frames since UE5.5; lower it only if fast WP streaming fills the pool

; Clipmap tuning for directional light:
r.Shadow.Virtual.Clipmap.FirstLevel=6    ; default — finest level
r.Shadow.Virtual.Clipmap.LastLevel=20    ; reduce from 22 if horizon fog covers the far distance
r.Shadow.Virtual.ResolutionLodBiasDirectional=0   ; lower = sharper, more pages (Epic -1.5; High -0.5 up to UE5.5, 0 from UE5.6)
```

- **[UE5.6+]** VSM receiver masks (`r.Shadow.Virtual.UseReceiverMaskDirectional`) skip shadow work that no visible pixel receives — useful in dense scenes with a lot of dynamic geometry. Off by default in 5.6, on from 5.7 (about 10 MB of extra memory).
- **[UE5.9+]** Shadow Quality Low and Medium use Stochastic PCSS instead of SMRT for directional lights (faster, lower quality). `r.Shadow.Virtual.ProjectionResolutionScale` below 1 renders the VSM projection at reduced resolution.
- Use `IES Profile` textures for realistic light shapes without extra light sources. Cost: one texture lookup.
- `Light Functions` (material functions applied to lights) are expensive — by default each one runs its own shader pass per light. **[UE5.5+]** Atlas-compatible materials are sampled from a shared atlas instead (directional lights only from UE5.8): that is automatic when the material reads no world position, scene depth or scene textures and has no `Texture Coordinate` node (even unscaled) or custom texture UVs, or forced with `Compatible With Light Function Atlas`. Use sparingly for hero props.
- MegaLights **[UE5.5+]** (Experimental in 5.5–5.6, Beta in 5.7, production-ready in 5.8): designed for very large numbers of dynamic shadow-casting sources at a reasonable cost — use when you genuinely need many local lights with shadows. It needs Hardware Ray Tracing and does not work with the Forward Renderer. Directional lights are opt-in from 5.6 (`r.MegaLights.DirectionalLights 1`); Epic recommends leaving a strong sun on VSM.
- `r.DistanceFields.SupportEvenIfHardwareRayTracingSupported=0` — disable distance field generation when using Hardware Lumen only. Saves VRAM for DF atlases.

**Lesser-known tricks:**

- **[UE5.6+]** `r.Lumen.ScreenProbeGather.IntegrateDownsampleFactor=2` makes the probe integration pass ~3× faster (about 0.3–0.5 ms on console at 1080p), but adds noise and softens normals ([Tom Looman UE5.6 highlights](https://tomlooman.com/unreal-engine-5-6-performance-highlights/)). It is off by default, and Epic's UE5.8 release notes remove it from the High preset for that reason — compare images before you ship it.
- Lumen Cards count per mesh: raise `Max Lumen Mesh Cards` (Static Mesh Editor > Build Settings) above the default of 12 for interior-critical meshes, or split the mesh.
- Surface Cache resolution: `r.LumenScene.SurfaceCache.CardMinResolution` (default 4) is global — cards that would get a lower resolution are dropped, so raising it saves cache space but removes small and distant meshes from Lumen. Per-prop detail comes from cards (`Max Lumen Mesh Cards`), not from this CVar. **[UE5.8+]** The Epic preset sets it to 2.
- VSM WPO shadow cost on foliage: in a PS5 test, disabling WPO shadow for floor foliage reduced cost from 8.2 ms to 3.1 ms. One setting.

**Tools for this role:**
Lumen Surface Cache view, VSM Visualize, `r.Shadow.Virtual.ShowStats 1` (**[UE5.7+]** `r.Shadow.Virtual.Stats.Visible 1`), `NaniteStats VirtualShadowMaps`, `stat shadowrendering`, `stat gpu`, GPU Visualizer (ShadowDepths, Lumen passes)

---

### VFX / Niagara **(UE4 + UE5)**

**[Deprecated in UE5]**: Cascade is available but not developed. Migrate to Niagara for all new VFX.

**Common pitfalls:**

- **Niagara fixed simulation bounds disabled** — by default, CPU emitters compute bounds dynamically each frame, which costs CPU time per particle. For systems with predictable extents, use fixed bounds. GPU emitters do not support dynamic bounds: they always use fixed (or script-set) bounds, so set them explicitly.
- **GPU simulation without LOD** — GPU simulations spawn particles at a cost, but the rendering cost scales with screen coverage. A 100k-particle GPU sim off-screen still pays compute overhead. Use a Niagara Significance Handler (by distance or age) with instance limits to keep the simulation budget down.
- **GPU sims disappear on camera rotation** — this is a fixed bounds trap. If the fixed bounds are off-screen, the renderer culls the effect and it disappears entirely, even with particles in view. The simulation keeps running (and costing GPU time) unless you turn on visibility culling in the Effect Type or the system's scalability settings. For travelling effects (projectile trails), expand bounds generously.
- **Using GPU sim for small particle counts** — GPU dispatch overhead means GPU sims only pay off above ~1,000 particles. For 1–100 particles, use CPU simulation. For 1–1,000 particles, the decision depends on whether gameplay integration is needed ([Niagara optimization guide](https://morevfxacademy.com/complete-guide-to-niagara-vfx-optimization-in-unreal-engine/)).
- **Spawning new Niagara Component per VFX event** — creates a UObject per effect instance. Pool Niagara components via `UNiagaraFunctionLibrary::SpawnSystemAtLocation` with `PoolingMethod = ENCPoolMethod::AutoRelease` (the default is `None`, i.e. no pooling) or implement a manual pool for high-frequency effects.
- **CPU particles on GPU-heavy scenes** — CPU particles pay CPU cost per particle for every update (simulated in async tasks on worker threads by default, not on the Game Thread). Use GPU simulation for high-count emitters (> ~500–1000 particles).
- **Niagara Data Channel data missed** **[UE5.3+]** — NDC data is transient — the channel keeps the current frame and, by default, the previous one. A reader that misses both loses the data ([Epic forum NDC discussion](https://forums.unrealengine.com/t/niagara-data-channel-niagara-emitters-not-taking-the-set-spawn-count/2599289)).

**Recommended practices:**

- Enable `Fixed Bounds` in Niagara System settings for effects with predictable spatial extents.
- On GPU emitters set `Max GPU Particles Spawn per Frame`, and use `Allocation Mode = Fixed Count` as a hard cap. Without a cap, a spawner parameter bug can create millions of particles and stall the GPU.
- Use **Niagara Significance Manager** integration: set a `Significance Handler` on the Niagara Effect Type. It ranks the systems that use it, so instance limits cull the least significant ones first, and emitters can read `Engine.System.SignificanceIndex` (0 = most significant) to reduce spawn rate or switch off. Built-in handlers: `Distance` (closest to camera wins) and `Age` (newest wins); anything else needs a custom C++ `UNiagaraSignificanceHandler`.
- Use **Niagara Data Channels [UE5.3+]** to pass data between gameplay code and Niagara systems, or between systems, without spawning a component per event (for particle-to-particle neighbor queries use `Neighbor Grid 3D`). Uses: bullet impacts spawning multiple effect types from one location, rain writing wetness data read by puddle splashes, global wind direction affecting all outdoor particle systems.
- **Niagara GPU Simulation** advantages: particles can sample Distance Fields, Volume Textures, and Scene Depth for collision. Use for fire, smoke, and environmental effects.
- **LOD via Niagara Scalability**: define scalability levels in Niagara System settings. Quality levels are 0=Low, 1=Medium, 2=High, 3=Epic (default), 4=Cinematic; level 0 does not stop simulation unless you disable emitters or cull the system for that level. Bind to project scalability groups.
- Cull systems by distance with `Max Distance` in the Niagara Effect Type (or the system's scalability override). Before a hard kill distance, try instance limits ranked by the Significance Handler. Niagara scalability has no screen-size culling setting.
- Every Niagara system should have a `Niagara Effect Type` asset assigned — it is the global control center for scalability: cull distances, max instances, spawn count scales, and budget limits.
- GPU particle Distance Field collision: uses the Global Distance Field — effective range 20,000 units (200 m) from the camera by default (`Global Distance Field View Distance` in World Settings). Beyond that range, collisions become unreliable. `Particle Radius Scale` default 0.1 is often too small; increase to 1.0–5.0 for visible effects.

**[UE4 only] Cascade-specific:**
- Cascade `LOD Distance Check Time` controls how often LOD levels are evaluated. Default 0.25s (4 Hz). Increase it (e.g. 1s) for background effects.
- Cascade `Max Draw Count` limits visible sprite count per emitter.

**Lesser-known tricks:**

- `Niagara Debugger` (`Tools > Debug > Niagara Debugger` in UE5): shows per-system runtime stats (particle count, GPU time, scalability level). Essential for identifying expensive VFX systems.
- Distance Field Collision in Niagara GPU: enable via `Collision Module > GPU Collision Type = Distance Field`. No CPU involvement; works with Lumen's DF generation.
- Render Target sampling in Niagara for gameplay-driven VFX: a Render Target updated by Blueprint (health state, power level) can drive Niagara simulation parameters via a texture sample.
- `Niagara Data Interface: Skeletal Mesh` — sample bone/socket positions directly in GPU simulation. Use for character-attached sparks, blood drips.
- Niagara significance crash **[UE5.0–5.6]**: with cull proxies on and short-lived pooled systems finishing during significance processing, the engine can index out of bounds and crash. Set `Cull Proxy Mode` to `None` (the default) or port the reporter's workaround from the [Epic forum thread](https://forums.unrealengine.com/t/niagara-scalability-crash-when-processing-significance/2611550). **[UE5.7+]** The engine creates the proxies after that loop.

**Tools for this role:**
Niagara Debugger, `stat niagara`, `stat niagaraoverview`, GPU Visualizer (Niagara pass). `stat particles` covers Cascade only.

**CVars cheat sheet:**

| CVar | Default | Notes | Engine |
|---|---|---|---|
| `fx.MaxNiagaraGPUParticlesSpawnPerFrame` | 2000000 | Max GPU particles one emitter can spawn per frame; an emitter can override it | UE4 + UE5 |
| `fx.Niagara.SystemSimulation.TickBatchSize` | 4 | System instances per async CPU task | UE5 |
| `fx.Niagara.Emitter.MaxGPUBufferElements` | 0 | Max elements per GPU emitter buffer (0 = RHI limit) | UE5 |
| `fx.Niagara.QualityLevel` | 3 | 0=Low, 1=Medium, 2=High, 3=Epic, 4=Cinematic | UE5 |

---

### Audio **(UE4 + UE5)**

**Common pitfalls:**

- **Sound Cues as default in UE4 vs MetaSounds in UE5** — Sound Cues are Blueprint-like graphs executed on the Audio Thread. MetaSounds **[UE5 only]** are node-based DSP graphs with per-instance parameters. MetaSounds enable procedural audio, Quartz synchronization, and per-instance state without Blueprint overhead.
- **Sound Concurrency not configured** — without Concurrency assets, the only budget is the global `Max Channels` voice limit (32 by default). High-frequency gameplay (footsteps, gunshots) can spawn thousands of active sounds that compete for those voices. Configure Sound Concurrency assets and assign them to the sounds (Sound Wave/Cue/MetaSound) or Audio Components.
- **Streaming too many small sounds** — streaming is efficient for long ambient tracks (> 5–10 seconds). For short one-shot sounds, loading into memory is cheaper.
- **No attenuation curves** — default linear rolloff is rarely appropriate for complex environments.
- **Overlapping Audio Volumes without `Priority`** — they do not add up: only the highest-priority volume that contains the listener sets the reverb, and with equal priorities the choice is undefined. The CPU cost comes from the reverb effects on your submixes, not from the number of volumes.

**Recommended practices:**

- **Sound Classes** define categories (Music, SFX, Voice, Ambient). Assign volume, pitch, and low-pass filter controls per-class (concurrency is set on the sound asset or Audio Component, not on the class).
- **Sound Concurrency**: define `MaxCount`, `ResolutionRule` (Stop Quietest / Prevent New), and `RetriggerTime` per concurrency asset. `USoundConcurrency::MaxCount` set to 1 for UI confirm sounds with `RetriggerTime = 0.5` prevents double-trigger on rapid button press.
- **Stream Caching [UE4 + UE5]**: `au.streamcaching.TrimCacheWhenOverBudget 1` (default) and `Max Cache Size (KB)` in the platform's audio settings, or `au.streamcaching.StreamCacheSizeOverrideMB` (in MB, 0 = use the project setting), to match your audio memory budget.
- **Quartz [UE4.26+ / UE5]**: provides sample-accurate musical beat synchronization. Use for rhythm games, dynamic music systems, and synchronized SFX.
- **MetaSounds [UE5 only]**: replace complex Sound Cue randomization trees with MetaSound inputs. Pass gameplay state as input values rather than routing sound branches on the Audio Thread. MetaSound input parameters can be driven by Gameplay Attributes or Subsystems, enabling fully reactive procedural audio without Blueprint tick polling.
- Use `Attenuation Shape = Capsule` for corridor environments; `Sphere` for open spaces. Custom falloff curves for reverb blend allow gradual wet/dry transitions.
- **Audio Mixer** is the default in UE4.24+ and UE5. Each source can route to one or more Submixes (SFX Bus, Music Bus, Voice Bus). Add effects at the submix level for efficient processing — one reverb instance on the Environment submix versus one per environmental sound.
- Compress audio for shipping: `Bink Audio` **[UE5]** or `OGG Vorbis` **[UE4]** at `Quality 40–60` for most SFX (Vorbis is not in the UE5 codec list). `ADPCM` for short, frequently-triggered sounds (gunshots, footsteps) — faster decode, lower quality. `PCM` only for music where quality is critical and memory is not a constraint.
- HRTF Spatialization: set `Spatialization Method = Binaural` in Sound Attenuation settings (needs a spatialization plugin). HRTF adds CPU cost per virtualized source — budget carefully.

**Lesser-known tricks:**

- `au.Debug.SoundCues 1` — overlay active sounds in the viewport with their volume and Sound Class, plus a total count (red = muted, yellow = soloed).
- `au.streamcaching.FlushAudioCache` — flushes all non-retained audio from the stream cache, so the next play streams from disk again (debugging only).

---

### Animations **(UE4 + UE5)**

Skeletal mesh animation is one of the highest Game Thread costs in character-heavy projects. Three opt-in systems — URO, Animation Budget Allocator, and GPU Skin Cache — collectively cut CPU and GPU skinning cost dramatically when used together.

**Common pitfalls:**

- **URO not enabled per component** — Update Rate Optimizations (URO) allow animation evaluation to run at a reduced rate for distant or off-screen characters. It is opt-in per component.
- **Animation Budget Allocator plugin not enabled** — the plugin (UE4 and UE5) dynamically allocates per-frame animation CPU budget, throttling or entirely skipping distant characters. Off by default.
- **GPU Skin Cache disabled** — GPU Skin Cache moves skinning from vertex shader (runs once per draw call) to compute shader (runs once per mesh per frame). Required for Recompute Tangents and ray-traced skinned meshes (Cloth works without it; a Mesh Deformer replaces it). Enable `Support Compute Skin Cache` in Project Settings > Rendering.
- **Animation Blueprint Fast Path not maintained** — Fast Path executes nodes directly in native code without Blueprint VM overhead. Adding a single math node takes the AnimGraph node it feeds off Fast Path (the other nodes keep it). Lightning bolt on the AnimGraph node = Fast Path active.
- **Many morph targets on hero characters** — on SM5+ platforms morph targets are computed on the GPU by default (`r.MorphTarget.Mode`: 1 = GPU, 0 = CPU; read-only, set it in an ini). Below SM5 they fall back to the CPU, so cost grows quickly there.
- **Master/Leader Pose Component misused** — `SetLeaderPoseComponent` (renamed from `MasterPoseComponent` in UE5.1) drives multiple meshes from a single animation evaluation. All slave meshes share the same pose without individual evaluation cost. Correct for modular characters.

**Recommended practices:**

- **URO configuration** per character type: background NPCs → max 15 fps evaluation at 10 m+. Hero NPCs → 30 fps at 5 m+. Player character → no URO.
- **Animation Budget Allocator**: enable plugin, set `a.Budget.Enabled 1` (default 0), use `USkeletalMeshComponentBudgeted`, and set `a.Budget.BudgetMs` (default 1.0) per scalability level (e.g., 2 ms on low, 4 ms on high).
- **`SetLeaderPoseComponent` [UE5.1+] / `SetMasterPoseComponent` [UE4–5.0]**: on character spawn, set a single "driver" mesh, then attach all cosmetic meshes as followers. One animation evaluation drives all.
- **Anim BP node caching**: cache component references (Get Skeletal Mesh Component) in Update rather than re-querying per node.
- **Control Rig for procedural IK [UE5]**: replaces custom IK solver Blueprints with a compiled graph that runs on the worker thread, not the Game Thread.
- **GPU Skin Cache setup**: `r.SkinCache.CompileShaders=1` in `DefaultEngine.ini` (default 0; with the default `r.SkinCache.DefaultBehavior=1` all skeletal meshes then use it). `r.SkinCache.Mode` is only 0/1. Recompute tangents is a separate, more expensive switch: `r.SkinCache.RecomputeTangents` (0=off, 1=all meshes, 2=only sections with `Recompute Tangents` ticked, default).
- **Unreal Animation Framework (UAF) [UE5.6+, Experimental], called `Anim Next` in UE5.2–5.5**: a rewrite of the animation graph execution model, optimized for batch processing. Still Experimental in UE5.9; not recommended for production without thorough testing.
- **Mover [Experimental, including UE5.9]**: Epic's planned replacement for the Character Movement Component. Epic intends to support CMC for the foreseeable future even after Mover is production-ready, so there is no need to migrate a shipping project yet.

**Lesser-known tricks:**

- `a.Budget.Enabled` CVar for runtime toggle of ABA (default 0 — set it to 1 after enabling the plugin).
- Anim curves can drive material parameters, blend shape targets, and physics constraint settings — avoid Blueprint Tick polling for these by using curve-driven setups.
- `r.SkeletalMeshLODBias` — global LOD bias for all skeletal meshes. Set to 1 on low-end platforms to force all meshes one LOD step lower.

**Tools for this role:**
Animation Insights channel, `stat game` (ComponentTick), `stat gpu` (SkinCache), Anim Blueprint debugger, GPU Skin Cache visualization

**CVars cheat sheet:**

| CVar | Default | Notes | Engine |
|---|---|---|---|
| `r.SkinCache.CompileShaders` | 0 | 1 = build the skin cache shaders (project setting, required) | UE4 + UE5 |
| `r.SkinCache.Mode` | 1 | 0=off, 1=on; needs `r.SkinCache.CompileShaders=1` | UE4 + UE5 |
| `r.SkeletalMeshLODBias` | 0 | Global LOD offset for all skeletal meshes | UE4 + UE5 |
| `a.URO.Enable` | 1 | URO master toggle (per component still required) | UE4 + UE5 |
| `a.Budget.Enabled` | 0 (even with the plugin on) | ABA runtime toggle | UE4 + UE5 |
| `r.MorphTarget.Mode` | 1 | 1 = GPU morph targets (SM5+), 0 = CPU; read-only | UE4 + UE5 |

---

### UI / UMG / Slate **(UE4 + UE5)**

**[CORRECTED] The old advice "Do not use UMG if possible" is misleading and outdated.** UMG is the standard UI framework for all Unreal projects in the 2020s. The real rules are: use Invalidation Box to prevent unnecessary widget redraws, control tick carefully, and prefer event-driven data bindings over per-frame polling.

**Common pitfalls:**

- **Per-frame Blueprint binding on widget properties** — the default `Bind` button in UMG creates a function called every frame (a "tick binding") that evaluates the expression and updates the widget even when the value hasn't changed.
- **No Invalidation Box around complex widget trees** — without an Invalidation Box, every frame the renderer walks the full widget tree looking for dirty widgets. On a HUD with 100+ widgets, this is expensive.
- **Retainer Box misuse** — Retainer Box renders a widget subtree to an off-screen Render Target at a specified update rate. Misused on static UI panels it adds Render Target overhead without benefit.
- **High-frequency `Set Text` calls** — text layout and glyph rasterization are expensive. Throttle text updates.
- **Widget creation/destruction in Tick** — spawning a `CreateWidget` inside Tick creates a UObject per frame. Pool reusable widgets.

**Recommended practices:**

- Replace tick bindings with **event-driven updates**: bind to a game delegate/dispatcher that fires only when the value changes.
- Use **Invalidation Box** around static or slowly-changing widget trees. Mark constantly changing or moving children as `Is Volatile` (the old `Cache Relative Transforms` option is deprecated since UE4.24).
- **Visibility flags for performance:**

| Visibility | Render (Paint) | Hit Test | Layout space |
|---|---|---|---|
| Visible | Yes | Yes | Yes |
| HitTestInvisible | Yes | No | Yes |
| SelfHitTestInvisible | Yes | No (self only) | Yes |
| Hidden | No | No | Yes (occupies space) |
| Collapsed | No | No | No (layout skipped) |

**[CORRECTED — community feedback]** The old advice "always use `Collapsed` instead of `Hidden` because `Hidden` still ticks" was wrong on the tick part and oversimplified overall:

- Invisible widgets generally do **not** tick — this includes `Hidden` widgets (verified empirically on UE 5.7 — *contributed by [Leszek Górniak](https://www.linkedin.com/in/lgorniak/)*) and currently-invisible 3D widgets.
- The real difference is **Paint**, not Tick (profiling Slate in Insights shows two separate rows: Tick and Paint). A `Hidden` widget still occupies space in the viewport despite being invisible, so **Paint still runs on it**; a `Collapsed` widget takes 0 pixels, so it skips layout and paint entirely. Using `Collapsed` over `Hidden` is therefore a *paint* optimization. `Collapsed` is a valid alternative when the layout shift is acceptable — sometimes it isn't (hiding an element inside a list makes the remaining widgets jump around), sometimes it is (hiding the whole HUD or an entire 3D widget). *(contributed by [Urszula Kustra](https://www.linkedin.com/in/urszula-kustra/))*
  - **Source check (UE 5.5.4):** a `Hidden` widget is not painted — panels arrange only visible children for paint (`SPanel::OnPaint`). It is still measured and laid out, because only `Collapsed` widgets are skipped in prepass. So what `Collapsed` saves over `Hidden` is layout, not paint.
- `Collapsed` behaves completely differently from `Hidden` — it is not an "alternative" way of hiding, and no optimization justifies blind-swapping one for the other. `Hidden` reserves the UI area, `Collapsed` removes the object from layout entirely. If you are fighting UI performance, a better structural approach is a sensible, high-level hierarchy of **Widget Switchers** — tick effectively runs only on the switcher's active index (verified around UE 5.2). *(contributed by [Michał Kubas](https://www.linkedin.com/in/micha%C5%82-kubas-99549a79/))*

- **Common UI [UE4.27+ / UE5]**: Epic's Common UI plugin provides platform-agnostic input routing, activatable widget stack management, and action bar generation.
- **Texture Atlas**: pack small UI icons into a single texture atlas. Each texture slot in UMG requires a separate draw call. A 64-icon atlas uses one draw call; 64 individual textures use 64.
- Use `Set Visibility` rather than `Add to Viewport / Remove from Viewport` for panels that toggle frequently.
- For scrolling lists: `ListView` and `TileView` widgets virtualize — they create only enough widgets to fill the visible area, reusing them as the user scrolls.
- **Font caching**: avoid high-resolution dynamic fonts in real-time UI. Pre-rasterize fonts at fixed sizes.

**Lesser-known tricks:**

- `Slate.EnableGlobalInvalidation 1` (default 0) turns on Global Invalidation for whole windows. Ensure "volatile" (per-frame changing) widgets are marked volatile with `ForceVolatile(true)` in C++ or the `Is Volatile` checkbox in UMG.
- `Widget Reflector` tool (`Tools > Debug > Widget Reflector` in UE5): visualizes the live widget tree with per-widget paint times.
- Screen-space Render Targets for world-space UI: render a UMG widget to a Render Target and apply it as a material to a plane in the world.

**Tools for this role:**
Widget Reflector, `stat Slate`, `stat SlateVerbose`, `stat SlateMemory`

---

### Networking and Multiplayer **(UE4 + UE5)**

**Common pitfalls:**

- **Default dormancy (`DORM_Awake`) on all actors** — it means every replicated actor keeps being checked for changes at its net update frequency. Static world props (barrels, furniture) should be `DORM_DormantAll`. In one benchmark, replication cost 0.13 ms in total with dormant actors vs 15 ms in total with always-replicating ones, at a 99.3% waste rate ([Reddit dormancy benchmark](https://www.reddit.com/r/UnrealEngine5/comments/1lzi6xg/networking_optimization_in_unreal_engine_5_with/)).
- **Standard TArray replication for large collections** — the server compares the whole array; only changed elements are sent, but inserting or removing in the middle shifts the indices and re-sends everything after that point. Use `FFastArraySerializer` for large arrays or frequent add/remove — it tracks items by ID, sends per-item deltas only, and gives per-item callbacks.
- **Missing Adaptive Net Update Frequency** — `NetUpdateFrequency` defaults to 100 for every actor. Without adaptive frequency, actors update the server at max frequency even when stationary.
- **Multicast RPCs for cosmetics the server doesn't need** — `Multicast` RPC fires on server and all clients. For cosmetic-only effects (particle spawns), the server pays unnecessary cost. An `Unreliable` Multicast is cheaper to send but still runs on the server, so skip the effect there: `if (GetNetMode() == NM_DedicatedServer) return;`. A `Client` RPC reaches only the owning client.
- **Bandwidth limits never reviewed** — `TotalNetBandwidth` (`[/Script/Engine.GameNetworkManager]`) defaults to 32000 bytes/s and is split between clients on listen servers only; dedicated servers are limited per client by `MaxClientRate` / `MaxInternetClientRate` (100000 bytes/s).

**Recommended practices:**

- **Actor Dormancy**: set `DORM_DormantAll` on all static world props at level load. Call `FlushNetDormancy()` on an actor before changing its state.
- **Push Model Replication**: use `MARK_PROPERTY_DIRTY_FROM_NAME` and `bIsPushBased = true` for infrequently-changed properties. Add `NetCore` to your module's dependencies or you will get a linker error. Push Model must also be switched on, otherwise nothing changes at runtime: `bWithPushModel = true` in your `Target.cs` (default only for Editor targets) and `Net.IsPushModelEnabled 1` (default 0).
- **Replication Graph [UE4.20+ / UE5]**: for 50+ concurrent replicating actors per client, replace the default Net Driver's per-actor relevancy checks with the Replication Graph plugin. The Net Driver itself stays: set its `ReplicationDriverClassName`. Spatial grid nodes provide O(1) relevancy checks.
- **Iris [UE5.1+, opt-in]** (Experimental up to 5.6, Beta from 5.7; Epic's 5.8 release notes call it production-ready for licensees): a rewrite of the replication data path. It is off by default in every version: enable the Iris plugin (UE5.1 also needs `bUseIris = true` in `Target.cs`) and set `net.Iris.UseIrisReplication=1` plus `net.SubObjects.DefaultUseSubObjectReplicationList=1` (default 0; without it subobjects do not replicate properly). Backward-compatible with existing UPROPERTY replication. Better CPU scalability at high player counts.
- **Gameplay Ability System (GAS)** is also worth considering as a plugin that makes multiplayer optimization easier. For example, it reduces the need to enable replication on many actor instances just to fire a cosmetic Multicast — instead you can grab the `AbilitySystemComponent` from e.g. the Instigator and trigger a **GameplayCue** on it. *(contributed by [Urszula Kustra](https://www.linkedin.com/in/urszula-kustra/))*
- **RepNotify vs Replicated**: use `RepNotify` (ReplicatedUsing) when clients need to react to a state change with logic (update UI, play sound). Use bare `Replicated` for values clients read directly.
- **DOREPLIFETIME_CONDITION**: `COND_OwnerOnly` for per-player private data (inventory, ability cooldowns), `COND_SkipOwner` for state the owner already knows, `COND_InitialOnly` for setup data that never changes after spawn.

```cpp
void AMyActor::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);
    DOREPLIFETIME_CONDITION(AMyActor, PrivateInventory, COND_OwnerOnly);
    DOREPLIFETIME_CONDITION(AMyActor, ServerSimulatedPosition, COND_SkipOwner);
    DOREPLIFETIME_CONDITION(AMyActor, CharacterClass, COND_InitialOnly);
    FDoRepLifetimeParams PushParams;
    PushParams.bIsPushBased = true;
    DOREPLIFETIME_WITH_PARAMS_FAST(AMyActor, Health, PushParams);
}
```

- **`FFastArraySerializer`**: use for inventory, ability lists, and any `TArray` replicated over the network where individual items change frequently. The Item struct inherits `FFastArraySerializerItem`; the List struct inherits `FFastArraySerializer`; mark dirty via `MarkItemDirty(Items[Idx])` ([ikrima.dev — Fast TArray Replication](https://ikrima.dev/ue4guide/networking/network-replication/fast-tarray-replication/)).
- Set `MinNetUpdateFrequency = 2` and `NetUpdateFrequency = 100` with Adaptive Frequency enabled. **[UE5.5+]** Direct access is deprecated in C++; use `SetMinNetUpdateFrequency()` and `SetNetUpdateFrequency()`.

**Lesser-known tricks:**

- `net.Iris.ReplicationWriterMaxAllowedPacketsIfNotHugeObject` **[UE5.4+]** (default 3): controls per-batch packet cap in Iris.
- `-NetTrace=1` command line: enables the networking trace channel for Networking Insights analysis.

**Tools for this role:**
Networking Insights (`-NetTrace=1 -trace=net`), `stat net`, `stat packet`

**CVars cheat sheet:**

| CVar | Default | Notes | Engine |
|---|---|---|---|
| `net.UseAdaptiveNetUpdateFrequency` | 0 | 1 = enable adaptive update frequency | UE4 + UE5 |
| `TotalNetBandwidth` (ini, not a CVar) | 32000 | Bytes/sec, listen servers only (`[/Script/Engine.GameNetworkManager]`) | UE4 + UE5 |
| `net.Iris.UseIrisReplication` | 0 | 1 = enable Iris replication | UE5.1+ |
| `NetServerMaxTickRate` (ini, not a CVar) | 30 | Dedicated server tick rate (`[/Script/OnlineSubsystemUtils.IpNetDriver]`) | UE4 + UE5 |
| `MaxNetTickRate` (ini, not a CVar) | 120 | Upper limit of the replication tick rate (same section) | UE4 + UE5 |
| `AActor::NetUpdateFrequency` (property) | 100 | Max updates/sec per actor | UE4 + UE5 |

---

### QA / Build / Production **(UE4 + UE5)**

**Common pitfalls:**

- **Profiling in Editor instead of Test build** — Editor PIE adds 2–4× Game Thread overhead. All performance decisions from Editor numbers are unreliable.
- **Shipping with DDC not pre-populated** — the Derived Data Cache (DDC) stores cooked shader and physics data. Cold DDC on a fresh checkout = full shader compilation on first cook.
- **No automated performance regression testing** — manual profiling before milestones misses gradual regressions introduced over weeks.
- **Cook errors treated as warnings** — cook warnings about missing assets, oversized textures, or unset LODs ship as production issues.

**Recommended practices:**

- **Always deliver from Test build**: profiling, performance reviews, and QA sign-off should happen on Test packaged builds. Test needs a source-built engine; with the launcher version use a packaged Development build.
- **Gauntlet automation framework**: write performance tests (`UGauntletTestController` in game plus a C# Gauntlet node, or `FAutomationTestBase` tests) that run in CI, measure frame time, and fail on regression.
- **LLM memory tracking**: up to UE5.5, add `ALLOW_LOW_LEVEL_MEM_TRACKER_IN_TEST=1` to your Test target; **[UE5.6+]** LLM is in Test builds by default.
- **DDC pre-warm**: run on the build server and push results to a shared DDC. **[UE5.4+]** The local DDC runs on Unreal Zen Storage by default, and a shared Zen server can serve the team instead of, or next to, the file-share DDC (deprecated and out of the default graphs from UE5.9).
- **BuildGraph**: use Epic's BuildGraph for reproducible builds. The GitHub source has samples in `Engine/Build/Graph/Examples` and the installed-engine script `Engine/Build/InstalledEngineBuild.xml`.
- **Memreport on staging**: run `Memreport -full` after a full gameplay session. Diff against the previous milestone to catch new leaks.
- **PSO cache**: this is mainly a PC and mobile problem — on fixed-hardware consoles such as Xbox, PSOs are compiled to GPU code at cook time (for PS5, check the platform docs). **[UE5.3+]** Start with `r.PSOPrecaching` (on by default); if hitches remain, plan two cook passes: one for PSO capture playthrough, one for the final shipping build with the captured PSO cache included.
- **IWYU and build speed**: keep `PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs` in all module Build.cs files. Never use `#include "Engine.h"` or `#include "UnrealEd.h"`. Set `bUseUnity = false` for modules under heavy iteration.

**Lesser-known tricks:**

- `UE4 / UE5 Commandlets`: `-run=DerivedDataCache -fill` for DDC warm, `-run=ResavePackages` for bulk package resave, `-run=WorldPartitionConvertCommandlet` for WP migration.
- `AssetRegistry`: build the asset registry dump via `-DumpAssetRegistry` and diff it between builds to catch accidental asset additions.
- `Automation RunTests <filter>` console command (e.g. `-ExecCmds="Automation RunTests MyTests; Quit"`) with `-Unattended -NullRHI` allows headless automated test runs in CI without a display.
- Module organization: keep `Public/` headers minimal and stable; put implementation in `Private/`. Use `PrivateDependencyModuleNames` for everything not in your public API. Target a clean build time under 3 minutes for your most-changed module.

---

### Tech Art **(UE4 + UE5)**

Tech art sits at the intersection of all other disciplines. This section covers techniques specific to the tech art workflow.

**Common pitfalls:**

- **Runtime Virtual Texture (RVT) without fallback [UE4.23+ / UE5]** — RVT blends landscape material information into object materials. Without a fallback for platforms that don't support RVT, objects appear to float.
- **Custom Depth / Stencil on many actors** — Custom Depth renders a second depth pass for marked actors. Each actor with `Custom Depth Pass = Enabled` adds a draw call. Use selectively; batch related actors using a single Stencil Value.
- **Niagara + Distance Field queries on meshes without DF** — Niagara GPU simulations using Distance Field collision or queries fail silently on meshes without DF generated. The simulation looks wrong rather than crashing.
- **Virtual Heightfield Mesh without LOD bias [UE4.26+ / UE5, experimental]** — Virtual Heightfield Mesh (VHM) renders landscape displacement. Without appropriate LOD bias, the patch count at LOD0 can exceed the draw budget.
- **Static Switch permutation explosion in master materials** — 2ᴺ shader permutations (see Materials section). With N switches and various material instances, cook time and PSO stalls can multiply unexpectedly.
- **Translucency sorting cost hidden in profiling** — translucent objects are sorted back-to-front every frame in CPU. Cost scales with the number of translucent actors, and is often invisible in GPU profilers but shows in the Render Thread.

**Recommended practices:**

- **Runtime Virtual Texture (RVT) [UE4.23+ / UE5]**: configure RVT in the landscape material to bake per-texel color, normal, and roughness. Objects intersecting the landscape sample from RVT for context-sensitive shading. Enabling RVT on a complex landscape can reduce landscape overdraw from orange/red in Shader Complexity to full green by caching expensive material evaluation ([Brushify RVT Bootcamp](https://www.youtube.com/watch?v=0-xXIMjlmqE)).

RVT setup checklist:
1. **[UE5.5 and older]** Turn on `Enable virtual texture support` in Project Settings (`r.VirtualTextures`, off by default until UE5.6). Then create a `Runtime Virtual Texture` asset.
2. Place a `Runtime Virtual Texture Volume` over the landscape.
3. Assign the RVT asset to the volume; set bounds from the landscape.
4. Add the RVT to the landscape's Virtual Textures array.
5. Modify the landscape material: add `Runtime Virtual Texture Output` node.
6. Modify prop materials: add `Runtime Virtual Texture Sample` node.

- **Streaming Virtual Textures (SVT) [UE4.23+ / UE5]** (not to be confused with UE5's Sparse *Volume* Textures): for very large terrain data (64k×64k textures). SVT pages-in only the visible mip levels.
- **Render Target tricks**: drive procedural elements (lava flow, terrain deformation, decal accumulation) by rendering into Render Targets each frame or on demand. Use `Begin/EndDrawCanvasToRenderTarget` when performing multiple draws per frame — this reuses the FCanvas object instead of recreating it. GPU readback via `FRenderTarget::ReadPixels` or the Blueprint `Read Render Target` nodes is synchronous and stalls the CPU-GPU pipeline — use `FRHIGPUTextureReadback::EnqueueCopy` (non-blocking async readback) and read the result only once `IsReady()` returns true.
- **Custom Depth / Stencil**: use Stencil Value ranges per-system (0–15 for outline system, 16–31 for hit flash). Setup: `Project Settings → Rendering → Custom Depth-Stencil Pass → Enabled with Stencil`, then on the actor: `Rendering → Render Custom Depth Pass: ✓` and set `Custom Depth Stencil Value` (0–255). In the post-process material: `Scene Texture → Custom Stencil` + component mask.
- **Distance Field visualization**: `show VisualizeDistanceFieldAO`, `show VisualizeMeshDistanceFields`. Identify meshes without DF coverage for Lumen or ambient occlusion.
- **Niagara × Distance Fields**: use `QueryMeshDistanceFieldGPU` (Collision Query data interface) in Niagara GPU scripts for collision, attraction, and reaction.
- **View-dependent rendering tricks**: use the `Camera Vector` node (or `Fresnel`) in materials to fade grazing-angle surfaces and drive LOD-aware material complexity.

**Texture compression reference:**

| Format | Channels | Size | Best For |
|---|---|---|---|
| DXT1 / BC1 | RGB (no alpha) | 4 bpp | Opaque diffuse |
| BC4 | R only | 4 bpp | Single-channel masks, heightmaps |
| BC5 | RG | 8 bpp | Normal maps (stores XY, derives Z) |
| BC7 | RGBA | 8 bpp | High-quality diffuse with alpha |

UE5 uses BC5 by default for Normal Map compression. Do not use BC7 for normal maps without manual shader handling. sRGB rule: normal maps, masks, roughness, metallic, AO — all linear (sRGB off). Albedo/Color — sRGB.

**Post-process effect cost reference:**

| Effect | Approximate Cost | Notes |
|---|---|---|
| Bloom (Quality 5) | ~1–2 ms | Quality 1–2 significantly cheaper; convolution is a separate `Bloom > Method` setting and costs more |
| Depth of Field (Cinematic) | ~2–4 ms | Lower `r.DepthOfFieldQuality` to save; Gaussian DoF is mobile-only since UE4.23 |
| Motion Blur (Quality 4) | ~0.5–1 ms | Adds velocity buffer read + reconstruction pass |
| Chromatic Aberration | ~0.1 ms | Minor |
| Vignette | Negligible | |

```ini
r.MotionBlurQuality=0          ; 0=off, 4=max quality
r.DepthOfFieldQuality=0        ; 0=off, 4=max
r.BloomQuality=5               ; 0=off, 5=default and best (convolution = Bloom Method in the Post Process Volume)
```

**TSR vs DLSS vs FSR [UE5 only]:**
TSR is Epic's built-in solution, fully integrated with Lumen, Nanite, and the velocity buffer. Best quality-to-compatibility ratio — no plugin required. Can produce ghosting/smearing on fast-moving objects with WPO or PDO. DLSS generally produces the best motion clarity ([community comparisons](https://www.reddit.com/r/nvidia/comments/wb3dh4/dlss_vs_tsr_vs_fsr_20_motion_clarity_comparison/)). FSR up to 3.1 has the widest hardware compatibility; the ML-based FSR 4 runs only on recent AMD GPUs. All three temporal AA methods require accurate velocity vectors — WPO and PDO must write correct velocity (`Output velocities due to vertex deformation` in Project Settings > Rendering; `Output Depth and Velocity` on translucent materials). Before an engine upgrade, check that your DLSS/FSR/XeSS plugin already supports the new version — vendor plugins often lag behind.

Auto-Exposure: three metering modes: Manual (fixed EV100 — predictable, required for cutscenes), Histogram (physically correct), Basic (legacy, confused by bright skyboxes). **[UE5.1+]** `Extend default luminance range in Auto Exposure settings` is forced on in new projects: `Min/Max Brightness` (cd/m²) then show as `Min/Max EV100` and use EV100 units — check settings in projects migrated from UE4.

VT Pool Size tuning:
```
r.VT.PoolSizeScale 1.0       ; scale multiplier for all fixed pool sizes
r.VT.Residency.Show 1        ; [UE5 only] on-screen HUD showing pool occupancy per format
r.VT.Residency.Notify 1      ; [UE5 only] notification when the pool is oversubscribed
r.VT.DumpPoolUsage            ; [UE5 only] dump page counts per texture asset
```

Texture streaming pool: never ship `r.Streaming.PoolSize 0` — it means "unlimited", so streaming can fill the whole VRAM (heavy stutter, in the worst case an out-of-memory crash). Calibration method: temporarily set `r.Streaming.PoolSize 1`, fly through the level, note the peak warning value, use that value + a safety margin ([TechArtHub's streaming pool guide](https://techarthub.com/fixing-texture-streaming-pool-over-budget-in-unreal/)).

**Lesser-known tricks:**

- **Shared Wrap Sampler — going beyond the 16-sampler limit**: UE5's `Shared:Wrap` and `Shared:Clamp` share two engine-wide sampler states across all textures, allowing a material to reference up to 128 textures ([Reddit discovery thread](https://www.reddit.com/r/unrealengine/comments/3myppm/til_you_can_use_more_than_16_texture_samplers_by/)). When to use: when the Material editor reports "too many texture samplers" or a landscape material requires more than 16 unique textures.
- **Material Attributes pin system**: enable `Use Material Attributes` and use `BlendMaterialAttributes` to lerp between two complete material structs — `BaseLayer` → `WetnessLayer` → `SnowLayer` without spaghetti wire routing.
- `r.VT.FeedbackFactor` — size of the Virtual Texture feedback buffer = render resolution / factor (default 16). Higher = smaller, cheaper feedback, but tiles are discovered later.
- `ShowFlag.LumenReflections 0` — turn Lumen reflections off and compare GPU time to isolate their cost. `ShowFlag.ReflectionEnvironment 0` does not help here: with Lumen GI and reflections on, opaque surfaces skip the reflection capture pass anyway.
- `r.ReflectionCaptureResolution` — lower from 128 to 64 to cut reflection capture memory to a quarter, with minimal visual impact on non-mirror surfaces. It is global: all captures share one resolution.
- `r.GBufferFormat` — keep the default 1. `0` (force 8 bits per channel) does not save memory, because the default 10-bit normals are also 32 bits per pixel; `3` (16-bit normals) and `5` (16 bits everywhere) cost more VRAM and bandwidth.
- Quad Overdraw View Mode: `View → Optimization Viewmodes → Shader Complexity & Quads` reveals how many GPU quads (2×2 pixel groups) are wasted by sub-pixel triangles.
- LUT Packed Textures: instead of sampling multiple 1-channel textures, pack them into a single RGBA texture. Standard Substance Painter packing: R = AO, G = Roughness, B = Metallic.

**Tools for this role:**
`r.VT.FeedbackFactor`, Custom Depth/Stencil, `show VisualizeDistanceFieldAO`, `show VisualizeMeshDistanceFields`, Material Stats, `stat shadercompiling`, RenderDoc

**CVars cheat sheet:**

| CVar | Default | Notes | Engine |
|---|---|---|---|
| `r.VirtualTextures` | 0; 1 **[UE5.6+]** | Virtual Texture master switch (read-only project setting) | UE4.23+ UE5 |
| `r.VT.PoolSizeScale` | 1.0 | VT pool size multiplier | UE4 + UE5 |
| `r.Streaming.PoolSize` | 1000 (Epic), 800 (High) | MB; NEVER set to 0 | UE4 + UE5 |
| `r.ReflectionCaptureResolution` | 128 | Global, all captures; 64 = a quarter of the memory | UE4 + UE5 |
| `r.GBufferFormat` | 1 | 1 = default (10-bit normals); 3 = 16-bit normals, 5 = 16-bit everywhere, both cost more VRAM | UE4 + UE5 |
| `r.EyeAdaptation.MethodOverride` | -1 | -1=none, 1=histogram, 2=basic, 3=manual | UE4 + UE5 |

---

### Last Resort Methods **(UE4 + UE5)**

These are valid tools but should be used only after profiling identifies a specific bottleneck that targeted fixes can't fully address.

- **`r.ScreenPercentage`** — render at a sub-native resolution. 75% saves ~44% of fill rate. TSR/DLSS at 50–66% with temporal reconstruction can match native visual quality with significant savings.
- **Scalability Levels**: the built-in scalability system adjusts CVars globally per quality tier. Override tiers in your project's `Config/DefaultScalability.ini`. Check the stock values first: Low (`@0`) already sets `r.ShadowQuality=0` (no dynamic shadows), `r.Shadow.Virtual.MaxPhysicalPages=512` and `r.Streaming.MipBias=16`. Example for Medium:

```ini
[ShadowQuality@1]
r.Shadow.Virtual.ResolutionLodBiasDirectional=2.0

[PostProcessQuality@1]
r.MotionBlurQuality=0
r.DepthOfFieldQuality=0
```

- **`r.StaticMeshLODDistanceScale`** — scales the distance used for static mesh LOD selection (default 1). Values > 1 force lower LODs earlier. For skeletal meshes use `r.SkeletalMeshLODRadiusScale` (0.25–1, lower = earlier); `r.ViewDistanceScale` < 1 culls sooner.
- **Disable individual post-process passes**: `r.MotionBlurQuality 0`, `r.BloomQuality 0`, `r.SSR.Quality 0`, `r.AmbientOcclusionLevels 0`.
- **CPU physics simplification**: reduce physics substeps (`Max Substeps` in Project Settings > Physics), disable per-object physics below a velocity threshold.
- **AI perception budget** — cap AI Sight work per tick with `MaxTracesPerTick` and `MaxTimeSlicePerTick` under `[/Script/AIModule.AISense_Sight]` in `DefaultGame.ini`, and lengthen behavior tree service intervals.

**Scalability CVars quick reference by category:**

| Category | Key CVars | UE4 range | UE5 range |
|---|---|---|---|
| Resolution | `r.ScreenPercentage` | 50–100 | 50–100 (TSR supplements) |
| Nanite | `r.Nanite.MaxPixelsPerEdge` (code or device profile; scalability ini ignores it) | N/A | 1–8 |
| Lumen | `r.Lumen.ScreenProbeGather.DownsampleFactor` | N/A | 8–32 (higher = cheaper) |
| Shadows | `r.ShadowQuality` | 0–5 | 0–5 (VSM in UE5) |
| Streaming | `r.Streaming.MipBias` (the stock Low tier sets 16) | 0–3 | 0–3 |
| VFX | `fx.Niagara.QualityLevel` | 0–4 | 0–4 |
| PostProcess | `r.PostProcessAAQuality` **[UE4 only]**; in UE5 use `sg.AntiAliasingQuality` | 0–6 | 0–4 |

---

## Optimization Sweep Steps (Pre-Milestone Checklist)

### Map Objects

- [ ] All static meshes have correct Mobility (Static / Stationary / Moveable). Static is cheapest for lighting; avoid Moveable on props that never move.
- [ ] Unnecessary actors removed (debug helpers, placeholder volumes, unused triggers).
- [ ] Cull Distance Volumes placed in all densely-populated areas with distance/size arrays configured.
- [ ] Level Instances / Packed Level Actors used for repeated modular sets **[UE5 only]**.
- [ ] World Partition Runtime Grid Cell Size and Loading Range appropriate for world scale **[UE5 only]**.
- [ ] One-File-Per-Actor in source control: all actors committed, no missing references **[UE5 only]**.
- [ ] HLOD layers built and validated. No "Lowest Detail LOD" source policy for landscape HLOD (the default for new landscapes since UE5.4) **[UE5 only]**.
- [ ] Runtime Cell Transformers configured for decorative static meshes **[UE5.5+ only]**.

### Meshes / Models

- [ ] All non-Nanite static meshes have 3–4 LOD levels configured with `LODGroup = LargeProp / SmallProp / Deco` (the stock `Foliage` and `Vista` groups generate only 1 LOD — author foliage LODs by hand).
- [ ] Nanite meshes have Fallback Triangle Percent or Fallback Relative Error set (not at defaults for decorative props) **[UE5 only]**. `Fallback Target` decides which one is used **[UE5.3+]**.
- [ ] GPU Skin Cache enabled in Project Settings for all projects with skeletal meshes.
- [ ] Skeletal meshes have URO enabled for non-player characters.
- [ ] Collision meshes are simplified (not complex-as-simple for high-poly meshes).
- [ ] Distance Field generation confirmed for all Lumen-critical and AO-relevant meshes.
- [ ] No Nanite on meshes below ~300 triangles **[UE5 only]**.
- [ ] WPO Disable Distance set on foliage assets **[UE5.1+]**.
- [ ] Nanite WPO foliage: using opaque geometry leaves or Pivot Painter 2 approach **[UE5 only]**.
- [ ] Nanite Foliage evaluated for dense vegetation: Nanite Assemblies, distance voxels, and skinned wind instead of WPO **[UE5.7+, Experimental]**.
- [ ] No procedural foliage collision (use proximity sphere proxy instead).

### Lighting

- [ ] Shadow-casting light count audited. Only key lights cast shadows; fill lights do not.
- [ ] VSM Page Pool sized for the world: `r.Shadow.Virtual.MaxPhysicalPages` **[UE5 only]**.
- [ ] Lumen CVars tuned per scalability tier (DownsampleFactor, TracingOctahedronResolution) **[UE5 only]**.
- [ ] `Allow Static Lighting` on (off in new **[UE5.5+]** projects), Lightmass builds complete and lightmap resolution appropriate **[UE4 + UE5, baked lighting only]**.
- [ ] Stationary Light overlap count verified — no more than 4 overlapping Stationary lights **[UE4 + UE5, baked lighting only]**.
- [ ] Reflection Captures placed and built. RVT configured for landscape blending **[UE4 + UE5]**.
- [ ] Hardware vs Software Lumen choice confirmed and documented **[UE5 only]**.
- [ ] Lumen building meshes modular (separate walls, floors, ceilings for interior GI) **[UE5 only]**.
- [ ] Emissive light sources backed with Point/Spot Light for stable GI during cuts **[UE5 only]**.
- [ ] `r.LumenScene.FarField.OcclusionOnly=1` enabled for ~50% Far Field cost savings **[UE5.6+]**, if the look allows it: Far Field geometry then only blocks light and adds no bounce light or colour of its own.

### Volumetrics

- [ ] Volumetric Fog Grid Size tuned: `r.VolumetricFog.GridPixelSize`, `r.VolumetricFog.GridSizeZ`.
- [ ] Volumetric Clouds shadow map ray count reduced for non-hero shots.
- [ ] Height Fog disabled or simple on platforms where volumetrics are too expensive.
- [ ] Fog bounds correct — no fog volume covering zero actual player area.

### Post Processing

- [ ] Post Process Volume(s) with `Infinite Extent` — only one should exist at the project root.
- [ ] Motion Blur, Depth of Field, Screen Space Reflections disabled or quality-reduced per scalability tier.
- [ ] Bloom kernel type: Convolution Bloom is expensive. Gaussian Bloom default is fine for most titles.
- [ ] TSR / DLSS / FSR configured and tested at target render resolution **[UE5 only]**.
- [ ] Anti-aliasing set appropriately per platform: `r.PostProcessAAQuality` **[UE4 only]** (4 = TAA default, up to 6); `r.AntiAliasingMethod` **[UE5 only]** (0=off, 1=FXAA, 2=TAA, 3=MSAA, forward only, 4=TSR default, 5=SMAA **[UE5.7+, Experimental]**) plus `sg.AntiAliasingQuality`.
- [ ] Auto-Exposure metering mode correct; limits set in the right unit: `Min/Max EV100` with `Extend default luminance range` on (all new projects since UE5.1, only Blank-template ones before that), `Min/Max Brightness` in cd/m² with it off.

### Streaming and Memory

- [ ] Texture streaming pool sized correctly: `r.Streaming.PoolSize` (MB). Set by `sg.TextureQuality` (Low 400, Medium 600, High 800, Epic 1000, Cinematic 3000); open world PC typically 2048–4096 MB.
- [ ] Nanite streaming pool sized: `r.Nanite.Streaming.StreamingPoolSize` (MB).
- [ ] No synchronous asset loads (`LoadSynchronous` in Tick or hot paths). Audit with Insights loadtime channel.
- [ ] Soft references used for large assets loaded on demand. Hard references audited with Size Map.
- [ ] Level Streaming vs World Partition streaming: no mixing of old Level Streaming with World Partition in the same world **[UE5 only]**.
- [ ] VT pool size adequate (`r.VT.PoolSizeScale` and per-pool settings). Monitor with `r.VT.Residency.Show 1` **[UE5 only]**.

### Networking Sweep (Multiplayer Titles)

- [ ] Dormancy set on all static world actors (`DORM_DormantAll` + `FlushNetDormancy` before each state change).
- [ ] Push Model enabled for frequently-polled replicated properties.
- [ ] `FFastArraySerializer` used for all replicated TArrays with per-element changes.
- [ ] `NetUpdateFrequency` and `MinNetUpdateFrequency` configured with Adaptive Frequency enabled. **[UE5.5+]** In C++ use `SetNetUpdateFrequency()` / `SetMinNetUpdateFrequency()` — direct member access is deprecated.
- [ ] RPC reliability audit: `Unreliable` for cosmetics, `Reliable` only for critical gameplay events.
- [ ] Iris migration evaluated for projects shipping UE5.5+ (opt-in in every version; Beta since UE5.7, and the UE5.8 notes call it production-ready for licensees) **[UE5 only]**.

### Build and Cook Validation

- [ ] All maps cook clean with zero errors and minimal warnings.
- [ ] PSO cache captured from a gameplay playthrough and included in the cook **[PC / mobile shipping]**.
- [ ] Runtime PSO precaching left on (`r.PSOPrecaching`, default 1 **[UE5.3+]**, opt-in in UE5.1–5.2) and misses audited with `r.PSOPrecache.Validation`, a read-only CVar set in ini. The bundled cache then only has to cover what precaching misses.
- [ ] DDC populated on build servers (no cold DDC on CI).
- [ ] Test build profiling pass completed with Insights (`cpu,frame,gpu,bookmark`).
- [ ] Automation test suite green (Blueprint compilation, map opens, custom perf tests).
- [ ] Memory budget verified on target platform hardware (not developer workstation).

---

## Top 30 Most Common Mistakes

| # | Mistake | Why It Hurts | Fix | Engine |
|---|---|---|---|---|
| 1 | Profiling in Editor PIE | 2–4× Game Thread overhead; all numbers unreliable | Always profile in Test packaged build | UE4 + UE5 |
| 2 | Tick enabled on every actor | Per-frame tick dispatch for every actor that has Event Tick or a ticking parent class, even if it does nothing useful (UE5.6+ disables an empty Event Tick) | Delete unused Event Tick nodes; uncheck Start with Tick Enabled; enable per need | UE4 + UE5 |
| 3 | `Get All Actors Of Class` in Tick | O(n) gather of every instance of the class + TArray allocation every frame | Manager/subsystem registration pattern | UE4 + UE5 |
| 4 | Hard reference casts in UI Blueprints | Entire character class tree loads with every UI asset | Use interfaces; soft references; base type pins | UE4 + UE5 |
| 5 | Nanite on simple meshes (< 300 tri) | Cluster overhead > geometry savings; ~3 ms wasted for a handful of simple props | Use ISM batching for simple geometry | UE5 only |
| 6 | Nanite + Masked + WPO on foliage | Programmable Rasterizer = 2–4× Nanite cost; VSM shadow invalidation spike | Opaque geometry leaves; `Shadow Cache Invalidation Behavior = Rigid` **[UE5.3+]**; set WPO Disable Distance | UE5 only |
| 7 | VSM Page Pool left at the Epic-tier 4096 (High: 2048) in open world | Shadow stippling artifacts; overflow | `r.Shadow.Virtual.MaxPhysicalPages=8192` | UE5 only |
| 8 | Many Point Lights with Cast Shadows | Each VSM local light owns shadow pages; page pool overflow | Remove shadows from fill lights; use MegaLights for many dynamic lights (Experimental in UE5.5–5.6, Beta in UE5.7, production-ready from UE5.8) | UE5 only |
| 9 | Lumen at Epic scalability without tuning | Designed for benchmarking hardware; too expensive in production | Tune DownsampleFactor, OctahedronResolution, MaxRoughnessToTrace per tier; **[UE5.8+, Beta]** try Lumen Lite with `sg.GlobalIlluminationQuality 1` + `sg.ReflectionQuality 1` | UE5 only |
| 10 | Monolithic building mesh for Lumen | Interior gets no Lumen Cards: it bounces no light and is black in reflections (pink in the `Surface Cache` view) | Build modularly (walls, floor, ceiling separate) | UE5 only |
| 11 | Raw `UObject*` without `UPROPERTY` | GC collects object; dangling pointer | `UPROPERTY()` — in UE5 as `UPROPERTY() TObjectPtr<>`; a bare `TObjectPtr<>` does not keep the object alive | UE4 + UE5 |
| 12 | Pure Blueprint function wired to multiple nodes | Re-evaluates N times for N consumers | Convert to impure; cache in variable | UE4 + UE5 |
| 13 | `FName` constructed from string in hot path | Thread lock + table search every call | `static const FName` | UE4 + UE5 |
| 14 | Array `Empty()` instead of `Reset()` in per-frame use | Frees and reallocates heap every frame | `Reset()` preserves allocation | UE4 + UE5 |
| 15 | `RemoveAt()` instead of `RemoveAtSwap()` on unordered arrays | O(n) shift vs O(1) swap | Use `RemoveAtSwap` when order doesn't matter | UE4 + UE5 |
| 16 | Missing `Replicates = true` on networked actor | No variables replicate, no RPCs fire | Check Class Defaults → Replication → Replicates | UE4 + UE5 |
| 17 | Actor dormancy left at the default `DORM_Awake` on static world props | Per-frame replication polling on props that never change; 15 ms vs 0.13 ms in total | `DORM_DormantAll` + `FlushNetDormancy` before each change | UE4 + UE5 |
| 18 | Static Switch explosion in master material | 2ᴺ shader permutations; cook bloat; PSO stalls | Limit to < 6 switches; use Material Layering; Material Quality Switch | UE4 + UE5 |
| 19 | No URO on background NPCs | Full animation evaluation on all characters every frame | Enable URO per-component; use Animation Budget Allocator | UE4 + UE5 |
| 20 | UMG tick bindings for frequently-updated properties | Per-frame evaluation even when value unchanged | Event-driven updates via dispatchers | UE4 + UE5 |
| 21 | UMG `Hidden` used where `Collapsed` fits | `Hidden` still occupies layout space, so it is measured and laid out anyway (but neither painted nor ticked) | `Collapsed` skips layout and paint — but it changes the layout; consider Widget Switcher hierarchies instead | UE4 + UE5 |
| 22 | Sound Concurrency not configured | The only cap is the global `Max Channels` limit (32 voices by default), shared by every sound; audio thread overrun | Create Concurrency assets; assign them on the sound asset (`Concurrency Set`) or on the Audio Component | UE4 + UE5 |
| 23 | `std::shared_ptr<UObject>` | GC unaware; double-free / use-after-free | `UPROPERTY` / `TStrongObjectPtr` for UObjects | UE4 + UE5 |
| 24 | `this` captured raw in lambda delegates | Crash when actor is GC'd before lambda fires | `AddWeakLambda` or `MakeWeakObjectPtr` capture | UE4 + UE5 |
| 25 | Construction Script spawning actors | Blueprint: `Spawn Actor` is not available in that graph, and a spawn through a function fails with only a log warning. C++ `OnConstruction`: the spawn works and leaves an orphaned actor on every re-run | Child Actor Components or BeginPlay spawning | UE4 + UE5 |
| 26 | Fallback Mesh at `Fallback Relative Error = 0` in Nanite assets | Fallback copy = full source poly count; 100–400 MB VRAM bloat | Set `Fallback Target` to Percent Triangles with 1–5%, or to Relative Error with 1.0 or more; before UE5.3 there is no target, set the two values directly | UE5 only |
| 27 | Classic tessellation in UE5 project | Removed in UE5.0; material won't compile | Use Nanite Tessellation **[UE5.3+]** (on by default from UE5.5; Epic still labels it experimental) | UE5 only |
| 28 | Blueprint Nativization expected in UE5 | Removed in UE5.0 | C++ Blueprint Function Libraries for hot paths | UE5 only |
| 29 | World Composition for new UE5 open world | Not developed; lacks WP features | World Partition for all new UE5 open world projects | UE5 only |
| 30 | Landscape HLOD at "Lowest Detail LOD" (default for new landscapes since UE5.4) | Gray blob HLOD; visual regression and misleading perf data | On the Landscape actor (HLOD category) set `HLOD Mesh Source LOD Policy` **[UE5.4+]** to Specific LOD, 4–5 | UE5 only |

---

## CVars Quick Reference

### Nanite CVars **(UE5 only)**

| CVar | Default | Tuning Notes |
|---|---|---|
| `r.Nanite.MaxPixelsPerEdge` | 1 | Higher = fewer triangles. 1 (high), 2 (med), 4 (low); not a scalability CVar, so set it from code or a device profile |
| `r.Nanite.Streaming.StreamingPoolSize` | 512 | MB. Increase for large open worlds; reduce for memory-constrained |
| `r.Nanite.Tessellation` | 1 **[UE5.5+]**, 0 **[UE5.3–5.4]** | 1 = allow runtime Nanite tessellation/displacement; no plugin needed, enable it per material |
| `r.Nanite.DicingRate` | 2 | Micropolygon size in pixels (higher = coarser, cheaper). 1–2 for hero, 4–8 for background |
| `r.Nanite.AllowTessellation` **[UE5.3–5.4 only, removed in UE5.5]** | 0 | Project-wide, read-only switch next to `r.Nanite.Tessellation` (set both in `DefaultEngine.ini`, then restart) |

### Lumen CVars **(UE5 only)**

| CVar | Default | Tuning Notes |
|---|---|---|
| `r.Lumen.ScreenProbeGather.TracingOctahedronResolution` | 8 | Lower = faster, noisier. 4 is common for mid-range |
| `r.Lumen.ScreenProbeGather.DownsampleFactor` | 16 | Pixels per screen probe (clamped to 4–64). Higher = cheaper: Cinematic 8, Epic 16, High 32 |
| `r.Lumen.ScreenProbeGather.IntegrateDownsampleFactor` **[UE5.6+]** | 1 | 2 = ~3× faster integration pass, but it adds noise and softens normals. Opt in per title |
| `r.Lumen.Reflections.DownsampleFactor` | 1 | 2 saves ~1–2 ms |
| `r.Lumen.Reflections.MaxRoughnessToTrace` | -1 **[UE5.4+]**, 0.4 before | -1 = use the Post Process Volume value (0.4); ≥ 0 overrides it. Lower = fewer surfaces get RT reflections |
| `r.LumenScene.FarField` | 0 | 1 = enable Far Field (from Max Trace Distance, 200 m by default, out to 10 km; needs HLOD1) |
| `r.LumenScene.FarField.OcclusionOnly` **[UE5.6+]** | 0 | 1 = ~50% cheaper Far Field, but its geometry then only blocks light: no bounce light or colour from it |
| `r.LumenScene.SurfaceCache.MeshCardsMinSize` | 10 | cm. Lower = more small meshes in Surface Cache |
| `r.LumenScene.SurfaceCache.CardMinResolution` | 4 | Global, not per prop: smallest card kept in the Surface Cache; higher = more small cards culled. Since UE5.8 the stock tiers set 2 (High: 4) |
| `r.Lumen.ScreenProbeGather.MaxRayIntensity` | 10 **[UE5.6+]**, 40 **[UE5.1–5.5]** | Firefly suppression; lower = more aggressive clamping |

### Virtual Shadow Maps CVars **(UE5 only)**

| CVar | Default | Tuning Notes |
|---|---|---|
| `r.Shadow.Virtual.MaxPhysicalPages` | 2048 | Tiers: Low/Medium 512, High 2048, Epic 4096, Cinematic 8192. Use 8192 for open world PC/PS5/XSX |
| `r.Nanite.AsyncRasterization.ShadowDepths` | 0 **[UE5.4+]**, 1 **[UE5.1–5.3]** | 1 = rasterize Nanite shadows on async compute (where supported) |
| `r.Shadow.Virtual.AsyncProjection` **[UE5.9+]** | 0 | 1 = run VSM projection on the async compute queue |
| `r.Shadow.Virtual.ProjectionResolutionScale` **[UE5.9+]** | 1.0 | 0.1–1. Below 1 projects shadows at reduced resolution, then upsamples |
| `r.Shadow.Virtual.ResolutionLodBiasDirectional` | 0 **[UE5.7+]**, -0.5 before | Epic/Cinematic tiers set -1.5, Low/Medium 0. -1.0 doubles resolution, 1.0 halves it (1.0 for Steam Deck / low-end) |
| `r.Shadow.Virtual.Clipmap.LastLevel` | 22 | Reduce to 20 if distant fog covers shadow range |
| `r.Shadow.Virtual.ResolutionLodBiasDirectionalMoving` **[UE5.3+]** | 0 **[UE5.7+]**, 0.5 before | Applies while the directional light itself moves (e.g. time of day), not the camera. Epic/Cinematic tiers set -1.5; 0.5 = cheaper pages for a moving sun |
| `r.Shadow.Virtual.NonNanite.IncludeInCoarsePages` | 1 | 0 = large gains for foliage-heavy scenes |
| `r.Shadow.Virtual.Cache.MaxPageAgeSinceLastRequest` **[UE5.4+]** | 1000 **[UE5.5+]**, 3 **[UE5.4]** | Frames an unrequested cached page may live (0 = disabled). 1000 is close to unlimited on purpose; lower it only if a profile shows a gain during fast WP streaming |
| `r.Shadow.Virtual.Clipmap.WPODisableDistance` **[UE5.4+]** | 1 | Stops WPO shadow animation in clipmap levels beyond the primitive's `World Position Offset Disable Distance`; set that distance to limit WPO invalidation |
| `r.Shadow.Virtual.Cache.DrawInvalidatingBounds` **[UE5.0–5.6]** | 0 | Debug: boxes around VSM cache invalidators, heat-mapped by page count (1 = all, 2 = static pages only, 3 = dynamic only) |
| `r.Shadow.Virtual.UseReceiverMaskDirectional` **[UE5.6+]** | 1 **[UE5.7+]**, 0 **[UE5.6]** | Receiver page masks: more effective shadow culling for directional lights, helps dense scenes |
| `r.Shadow.Virtual.Nanite.AllowTessellationDirectional`, `r.Shadow.Virtual.Nanite.AllowTessellationLocal` **[UE5.8+]** | 1 | 0 = drop Nanite displacement from directional / local light shadows |

### Streaming CVars **(UE4 + UE5)**

| CVar | Default | Tuning Notes |
|---|---|---|
| `r.Streaming.PoolSize` | -1 | MB; -1 = engine default. `sg.TextureQuality` sets 400–3000 (High 800, Epic 1000). Open world PC: 2048–4096; NEVER 0 |
| `r.Streaming.MipBias` | 0 | 1–2 reduces texture quality to save memory |
| `r.Streaming.LimitPoolSizeToVRAM` | 0 (code); `sg.TextureQuality` sets 1 on Low to High, 0 on Epic | 1 = auto-cap pool to available VRAM |
| `r.Streaming.MaxTempMemoryAllowed` | 50 | MB temporary upload budget |

### Niagara CVars **(UE5 primarily; some UE4)**

| CVar | Default | Tuning Notes |
|---|---|---|
| `fx.Niagara.QualityLevel` | 3 | 0=Low, 1=Medium, 2=High, 3=Epic, 4=Cinematic. Set by `sg.EffectsQuality` |
| `fx.Niagara.SystemSimulation.TickBatchSize` | 4 | System instances ticked per async CPU task |
| `fx.Niagara.Emitter.MaxGPUBufferElements` **[UE5 only]** | 0 | Max elements per GPU emitter buffer (0 = RHI limit). Cap instance counts in the Effect Type instead |
| `fx.MaxNiagaraGPUParticlesSpawnPerFrame` | 2000000 | Cap on GPU spawns per emitter per frame; an emitter can override it |

### Replication CVars **(UE4 + UE5)**

| CVar | Default | Tuning Notes |
|---|---|---|
| `net.UseAdaptiveNetUpdateFrequency` | 0 | 1 = enable adaptive frequency |
| `TotalNetBandwidth` (config, not a CVar) | 32000 | Bytes/sec, listen servers only: `[/Script/Engine.GameNetworkManager]` in `DefaultGame.ini`. On dedicated servers raise `MaxClientRate` / `MaxInternetClientRate` (default 100000) in `[/Script/OnlineSubsystemUtils.IpNetDriver]` in `DefaultEngine.ini` |
| `net.Iris.UseIrisReplication` | 0 | 1 = Iris; opt-in in every version, Beta since UE5.7 |
| `NetServerMaxTickRate` (config, not a CVar) | 30 | Dedicated server tick rate cap, `[/Script/OnlineSubsystemUtils.IpNetDriver]` in `DefaultEngine.ini`. `MaxNetTickRate` (120) in the same section caps the replication tick |

### Animation CVars **(UE4 + UE5)**

| CVar | Default | Tuning Notes |
|---|---|---|
| `a.URO.Enable` | 1 | Per-component opt-in still required |
| `r.SkinCache.Mode` | 1 | 0=off, 1=on. Needs `r.SkinCache.CompileShaders=1` (project setting); tangents are controlled by `r.SkinCache.RecomputeTangents` (default 2 = per-mesh opt-in) |
| `r.SkeletalMeshLODBias` | 0 | +1 = all meshes one LOD lower globally |
| `r.MorphTarget.Mode` | 1 | 1 = GPU morph targets, 0 = CPU. Read-only: set it in ini and restart |
| `a.Budget.Enabled` | 0 | 1 = Animation Budget Allocator on. Enable the plugin first; it stays off until you set this |
| `tick.AllowBatchedTicks` | 0 | 1 = batch similar tick functions (UE5.5+) |

### Materials and Post-Process CVars **(UE4 + UE5)**

| CVar | Default | Tuning Notes |
|---|---|---|
| `r.MaterialQualityLevel` | 1 | 0=Low, **1=High, 2=Medium**, 3=Epic (not in order; the stock Epic tier uses 1) |
| `r.MaxAnisotropy` | 4 (code); `sg.TextureQuality` sets 4 on High, 8 on Epic | Texture filter quality |
| `r.BloomQuality` | 5 | 0=off, 5=best (default). Convolution is the Bloom `Method` in the Post Process Volume, not a value here |
| `r.MotionBlurQuality` | 4 | 0=off, 4=max |
| `r.DepthOfFieldQuality` | 2 | 0=off, 2=high (default); 3–4 are meant for non-realtime cinematics |
| `r.EyeAdaptation.MethodOverride` | -1 | -1=none, 1=histogram, 2=basic, 3=manual |
| `r.PSOPrecaching` | 1 **[UE5.3+]**, 0 **[UE5.1–5.2]** | Compiles likely PSOs in the background before first use; complements the bundled cache below |
| `r.ShaderPipelineCache.Enabled` | 1 **[UE5.1+]** | Bundled PSO cache usage (non-editor builds). In UE4 and UE5.0 it is on by default only on Mac, so set it in ini |

### GC and Code CVars **(UE4 + UE5)**

| CVar | Default | Tuning Notes |
|---|---|---|
| `gc.TimeBetweenPurgingPendingKillObjects` | 61.1 (`BaseEngine.ini`; 60 in code) | Seconds between GC passes |
| `gc.MaxObjectsNotConsideredByGC` | 1 (`BaseEngine.ini`) | Cooked builds: non-zero turns on the pool of startup objects that GC never scans (it grows as needed), 0 turns it off. Read from ini at startup; changing the CVar at runtime does nothing |
| `gc.AssetClustreringEnabled` (sic) | 0 in UE5, 1 in UE4 | GC clustering for assets, cooked builds only. The misspelling is the real name; the correct spelling is ignored |
| `gc.AllowIncrementalReachability` **[UE5.4+, Experimental]** | 0 | 1 = spread GC marking over frames. Needs `TObjectPtr` in every `UPROPERTY`; Epic recommends it only for single-threaded builds such as dedicated servers. **[UE5.9+]** Non-Editor targets also need `bWithGCBarrier = true` in `Target.cs` (source-built engine), or it has no effect |
| `gc.IncrementalReachabilityTimeLimit` **[UE5.4+, Experimental]** | 0.005 | Seconds per frame; Epic's example uses 0.002 |

### Occlusion, Volumetrics, and Environment CVars **(UE4 + UE5)**

| CVar | Default | Tuning Notes |
|---|---|---|
| `r.HZBOcclusion` | 0 | 0 = hardware occlusion queries, 1 = HZB (more conservative), 2 = force HZB. If you turned HZB on, set 0 to debug its culling artifacts |
| `r.VolumetricFog.GridPixelSize` | 16 (code); `sg.ShadowQuality` sets 16 on High, 8 on Epic, 4 on Cinematic | Tile size per froxel (8 = high quality) |
| `r.VolumetricFog.GridSizeZ` | 64 (code); `sg.ShadowQuality` sets 64 on High, 128 on Epic and Cinematic | Z slices (128 = smoother light shafts) |
| `r.VT.PoolSizeScale` | 1.0 | Scale multiplier for all VT pool sizes |
| `r.VT.Residency.Show` **[UE5 only]** | 0 | Pool occupancy HUD |
| `foliage.DensityScale` | 1.0 | Scale foliage instance counts per scalability. Only affects Foliage Types with `Enable Density Scaling` ticked |
| `r.AmbientOcclusionLevels` | -1 | SSAO: -1 = auto, 0 = off (e.g. with Lumen GI). Intensity itself is a Post Process setting |
| `r.ReflectionCaptureResolution` | 128 | Global: one resolution for all reflection captures (power of 2). 64 cuts their memory to a quarter |

---

## UE4 vs UE5 Feature Mapping

### Render Feature Equivalence Table

| UE4 Feature | UE5 Equivalent | Notes |
|---|---|---|
| Cascaded Shadow Maps (CSM) | Virtual Shadow Maps (VSM) | VSM is on by default only in new UE5 projects; a project upgraded from UE4 keeps CSM until you set `r.Shadow.Virtual.Enable=1` |
| Lightmass CPU/GPU | CPU Lightmass (default) or GPU Lightmass (plugin) | GPU Lightmass is a Beta plugin, off by default (Win64, DXR) |
| TAA / TAAU | TSR | TSR default in UE5; TAA still available |
| Screen Space Reflections (SSR) | Lumen Reflections | Lumen is default only in new UE5 projects; an upgraded one stays on SSR (`r.ReflectionMethod=2`, 1 = Lumen) |
| Screen Space AO (SSAO) | Lumen GI / Distance Field AO | SSAO still available; often disabled with Lumen |
| Cascade Particles | Niagara | Cascade available but deprecated |
| Hot Reload | Live Coding | Live Coding is default in UE5 |
| World Composition | World Partition | WP is default for new open world projects |
| Blueprint Nativization | C++ Blueprint Function Libraries | Nativization removed in UE5.0 |
| Classic Tessellation | Nanite Tessellation (UE5.3+) | Classic removed in UE5.0 |
| Sound Cues (primary) | MetaSounds (primary) | Sound Cues still work in UE5 |
| Reflection Captures (only) | Lumen Reflections + Captures | Lumen handles dynamic; captures for static |
| Replication Net Driver (legacy) | Iris | Opt-in in every version (`net.Iris.UseIrisReplication=1`): Experimental up to UE5.6, Beta since UE5.7; the UE5.8 notes call it production-ready for licensees |

### Key UPROPERTY Changes UE4 to UE5

| UE4 Pattern | UE5 Recommended Pattern | Notes |
|---|---|---|
| `T* MyPtr;` (raw with UPROPERTY) | `TObjectPtr<T> MyPtr;` | TObjectPtr required for incremental GC in 5.4+ |
| `MarkPendingKill()` | `MarkAsGarbage()` | API renamed in UE5 |
| `IsPendingKill()` | `!IsValid(Obj)` | Deprecated in UE5.0, removed in UE5.4; `UObject` has no public `IsGarbage()` |
| `GC.TimeBetweenPurgingPendingKillObjects` | Same, but with incremental GC option **[UE5.4+]** | `gc.AllowIncrementalReachability=1`, experimental and off by default |
| `CreateDefaultSubobject` (same) | Same — but requires full restart on name changes | Unchanged; Live Coding unsafe for name changes |

### Upgrading: Removed, Renamed, Deprecated

Check this list when you move a project to a newer engine version.

| Feature / CVar | Change | Version |
|---|---|---|
| `r.PostProcessAAQuality` | Removed; use `r.AntiAliasingMethod` and `sg.AntiAliasingQuality` | UE5.0 |
| `r.Nanite.AllowTessellation` | Removed; `r.Nanite.Tessellation` is on by default | UE5.5 |
| Lumen mesh SDF detail traces | Deprecated and off by default; use hardware Lumen for quality beyond global SDF traces | UE5.6 |
| `r.UseClusteredDeferredShading` | Deprecated, removal announced | UE5.7 |
| `r.VT.Support16BitPageTable` | Renamed to `r.VT.PageTableMode` | UE5.7 |
| Non-edit-layer landscapes | Creation disabled; converted to edit layers on load | UE5.7 |
| Screen Space Global Illumination (SSGI) | Deprecated in favour of Lumen GI | UE5.8 |
| Light Weight Instances | Deprecated | UE5.8 |
| `r.MegaLights.MinSampleWeight`, `r.MegaLights.LightAttenuationFalloff` | Renamed to `r.LightCulling.MinSampleWeight`, `r.LightCulling.LightAttenuationFalloff` | UE5.9 |
| Per-subsystem Lumen toggles, e.g. `r.Lumen.Reflections.HardwareRayTracing` | Removed; use `r.Lumen.HardwareRayTracing` (short-range AO keeps its own toggle) | UE5.9 |
| Legacy ray-traced shadows | Deprecated in favour of MegaLights | UE5.9 |
| Legacy ray-traced AO, translucency and sky light | Not compiled unless you set e.g. `r.RayTracing.AmbientOcclusion.Supported=1` | UE5.9 |
| FileSystem DDC | Deprecated and removed from the default graphs; move to Zen Storage Server or Cloud DDC | UE5.9 |

- **Re-baseline after every engine upgrade.** Defaults move between versions: **[UE5.7+]** Game, Render and RHI threads run at AboveNormal priority on Windows; **[UE5.8+]** MallocBinned3 is the default Windows allocator and `Mask material only in early Z-pass` is on by default.

---

Last revised: December 2026. Guide version: 3.0 (Merged Edition). This is a living document — verify CVars and version notes against current engine source for your specific UE version. CVar defaults may differ between minor versions.

---

## Profiling Patterns

### Common Frame Spike Patterns and Solutions **(UE4 + UE5)**

| Spike Type | Symptom in Insights | Likely Cause | Fix |
|---|---|---|---|
| GC hitch | `CollectGarbageInternal` / `CollectGarbageFull` spike every N seconds | Too many UObjects, no GC clusters | Enable clustering; reduce transient UObject creation |
| Streaming hitch | `FlushAsyncLoading` stall in Game Thread | Synchronous asset load in hot path | Async loading; pre-warm content bundles |
| Shader compile stall | First-time draw of a unique material | PSO cache miss | Keep `r.PSOPrecaching` on **[UE5.3+]**; pre-warm what it misses from a captured PSO cache |
| Physics spike | `SyncBodies` wide bar (Chaos) | Overconstrained physics, too many substeps | Simplify collision; reduce substeps |
| GPU spike | `Nanite::VisBuffer` wide in the GPU track | Nanite overdraw from dense overlapping geometry | Reduce overlap; adjust MaxPixelsPerEdge |
| Level streaming hitch | `UWorldPartitionSubsystem::UpdateStreamingState` / `UWorld::UpdateLevelStreaming` spike | Cell size too small; too many actors per cell | Increase Cell Size; use Runtime Cell Transformers |

### TRACE_BOOKMARK Workflow for Automated Regression **(UE5.3+)**

Trace bookmarks + Regions enable automated regression comparison across builds:

```cpp
// Mark gameplay events for later correlation:
TRACE_BOOKMARK(TEXT("PlayerEnteredCombatZone"));
TRACE_BOOKMARK(TEXT("BossSpawned::%s"), *BossName.ToString());

// Tag a region for automated timer export. _WITH_ID needs UE5.5+;
// in UE5.3-5.4 use TRACE_BEGIN_REGION(TEXT("Wave3")) and TRACE_END_REGION(TEXT("Wave3")):
uint64 RegionId = TRACE_BEGIN_REGION_WITH_ID(TEXT("Wave3"));
// ... wave 3 gameplay ...
TRACE_END_REGION_WITH_ID(RegionId);
```

Automated CLI export after trace capture:
```bash
UnrealInsights.exe -AutoQuit -NoUI -OpenTraceFile="capture.utrace" \
  -ExecOnAnalysisCompleteCmd="TimingInsights.ExportTimerStatistics results.csv -region=Wave3 -threads=GPU*"
```

In this command `-threads` filters only CPU threads: GPU timers are always exported, so `GPU*` just leaves the CPU timers out. `TimingInsights.ExportTimingEvents` does filter GPU tracks, so keep the `*` there: **[UE5.6+]** they are named per queue (e.g. `GPU0-Graphics0`), and plain `GPU` matches only the old profiler's track.

This enables build-over-build regression tracking in CI: capture a standard trace, export GPU timers for a known scenario, compare against a baseline CSV. Frame time budgets can silently erode week-over-week without automated detection.

### Identifying the Frame Budget Breakdown **(UE4 + UE5)**

The three threads run in parallel — the effective frame time is the maximum of all three, not the sum. A project with 7 ms Game Thread, 9 ms Render Thread, and 14 ms GPU is GPU-bound at 14 ms effective frame time. You cannot fix a GPU-bound scene by optimizing C++ code.

**Profiling channel selection guide:**

| Goal | Command-line / CVar |
|---|---|
| CPU + default | `-trace=default` |
| Memory allocations | `-trace=memory_light` **[UE5.5+]**; `-trace=memtag,memalloc` **[UE5.1–5.4]** |
| Full memory + asset metadata | `-trace=memory,metadata,assetmetadata` **[UE5.1+]** |
| Named events (class/actor detail) | `-statnamedevents` (~20% overhead — targeted use only) |
| Asset load timing | `loadtime,assetloadtime` |
| Network analysis | `-NetTrace=1 -trace=net` |

Hitch snapshot: `Trace.SnapshotFile` **[UE5.1+]** saves the last few seconds of the running trace to a `.utrace`; for a memory snapshot use `Memreport -full`. For the best asset breakdown, define `LLM_ALLOW_ASSETS_TAGS=1` in `.target.cs` (deprecated and always on in **[UE5.8+]**) and launch with `-LLM -LLMTagSets=Assets`.

---

## Networking Deep Dive

### Conditional Replication Patterns **(UE4 + UE5)**

```cpp
void AMyActor::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);
    
    // Only replicate to the owning connection (private per-player data):
    DOREPLIFETIME_CONDITION(AMyActor, PrivateInventory, COND_OwnerOnly);
    
    // Skip replication to the owner (they already know this from input):
    DOREPLIFETIME_CONDITION(AMyActor, ServerSimulatedPosition, COND_SkipOwner);
    
    // Only replicate once after spawn (immutable setup data):
    DOREPLIFETIME_CONDITION(AMyActor, CharacterClass, COND_InitialOnly);
    
    // Push model (only replicate when marked dirty):
    FDoRepLifetimeParams PushParams;
    PushParams.bIsPushBased = true;
    DOREPLIFETIME_WITH_PARAMS_FAST(AMyActor, Health, PushParams);
}
```

`COND_OwnerOnly` is the single most impactful replication condition for private per-player state (inventory, ability cooldowns, local UI state). Without it, private data replicates to all clients — a bandwidth waste and a security concern in competitive games.

### Replication Graph Spatial Grid Setup **(UE4.20+ / UE5)**

For large player counts (50+), the Replication Graph plugin replaces the default Net Driver's per-actor relevancy O(n) check with spatial grids:

```cpp
// In your ReplicationGraph subclass:
UReplicationGraphNode_GridSpatialization2D* GridNode = CreateNewNode<UReplicationGraphNode_GridSpatialization2D>();
GridNode->CellSize = 10000.0f;    // 100m spatial cells
GridNode->SpatialBias = FVector2D(-500000.0f, -500000.0f);  // world offset
AddGlobalGraphNode(GridNode);
```

Actors whose cull-distance cells do not cover the client's position stop being gathered for it automatically (distance only — view direction is ignored). For Fortnite-scale projects this is essential; for 8-player co-op it is overkill.

### Server-Side Move Validation **(UE4 + UE5)**

For physics-based movement with `CharacterMovementComponent`, the server always re-simulates the move from the client's inputs. Do not disable this. However, the tolerance threshold for position reconciliation (`MAXPOSITIONERRORSQUARED`, default 3.0 cm², in `[/Script/Engine.GameNetworkManager]`) controls when the server forces a correction; `MaxClientSmoothingDeltaTime` and `NetworkMaxSmoothUpdateDistance` only smooth how proxies look on clients. Tune these per-game: a tight platformer needs strict correction; an exploration game may tolerate larger position divergence.

---

## Build, Cook, and Iteration

### Derived Data Cache (DDC) Strategy **(UE4 + UE5)**

The DDC stores compiled shaders and other derived data (compressed textures, built meshes; not the cooked packages themselves), keyed by source asset hash + build settings. Cold DDC on a fresh checkout forces full shader recompilation, which can take many hours.

CI/CD best practices:
- Run a nightly full cook on a build server and push results to a shared DDC (environment variable `UE-SharedDataCachePath`, or the `Shared` node below).
- Developer machines pull from shared DDC, only recompiling assets they have changed.
- **[UE5.4+]** The local DDC runs on Unreal Zen Storage by default, and a shared Zen server (`UE-ZenSharedDataCacheHost`) can serve the team instead of, or next to, the file share. Recommended for teams larger than 5 developers. **[UE5.9+]** The file-system DDC store is deprecated and gone from the default graphs, so `UE-SharedDataCachePath` does nothing unless you add the store back.
- **[UE5.8+]** Zen Server is also the default cooked output store for new projects. For team use, set `LimitProcessLifetime=false` under `[Zen.AutoLaunch]` in `DefaultEngine.ini` so it does not start and stop with every process. **Incremental Cooking [UE5.7+, Beta]** builds on that store and recooks only changed assets.

```ini
; DefaultEngine.ini (developer workstation). Override only the Shared node; the rest of the stock graph (local Zen cache, paks) stays intact.
; Launcher builds read [InstalledDerivedDataBackendGraph], source builds [DerivedDataBackendGraph].
; UE5.8+: the section is [DerivedDataCacheStores]. UE5.9+: also add Shared to the graph in [DerivedDataCacheGraphs], or move to Zen.
[InstalledDerivedDataBackendGraph]
Shared=(Type=FileSystem, UnusedFileAge=10, FoldersToClean=10, ConsiderSlowAt=70, Path=\\BuildServer\DDC, EnvPathOverride=UE-SharedDataCachePath, EditorOverrideSetting=SharedDerivedDataCache, CommandLineOverride=SharedDataCachePath)
```

### Live Coding Safe Practices **(UE4.22+ / UE5 default)**

Live Coding (`Ctrl+Alt+F11` by default) hot-patches function bodies in the running editor. Safe for:
- Logic changes inside `.cpp` function bodies
- Adding new local variables within functions
- Changing constants and literals

Unsafe (restart the editor; in UE5 object reinstancing, on by default, can patch class and struct changes, but it is still risky):
- Adding/removing `UPROPERTY` or `UFUNCTION` declarations
- Changing struct layouts (replicated or not)
- Adding/removing virtual functions or virtual overrides
- Changing `CreateDefaultSubobject` names
- Modifying `GENERATED_BODY()` or `GENERATED_UCLASS_BODY()` macros

**[Deprecated in UE5]**: Hot Reload (the legacy recompile-and-reload mechanism in UE4) was superseded by Live Coding, which arrived as an experimental opt-in in UE4.22 and is on by default in UE5. Keep reinstancing enabled (Editor Preferences → Live Coding, on by default in UE5) to reduce Blueprint corruption risk during Live Coding of classes that Blueprints derive from:
```ini
; Config/DefaultEditorPerProjectUserSettings.ini
[/Script/LiveCoding.LiveCodingSettings]
bEnableReinstancing=True
```

### Module Organization for Large Projects **(UE4 + UE5)**

- Keep `Public/` headers minimal and stable; put implementation in `Private/`.
- `PublicDependencyModuleNames` transitively exposes headers to dependents. Use `PrivateDependencyModuleNames` for everything not in your public API.
- `PrivateIncludePaths` prevents internal headers from leaking transitively.
- Prefer a plugin over a module when the code ships as optional or has its own versioning lifecycle.
- Target a clean build time under 3 minutes for your most-changed module — if it exceeds this, split it further.
- Setting `bUseUnity = false` (older UE4: `bFasterWithoutUnity = true`, removed in UE5) in a specific module's `Build.cs` disables unity batching only for that module — useful for modules in constant flux without penalizing the entire build.

---

## GC, Memory, and Container Patterns

### GC Clusters **(UE4 + UE5)**

GC clusters reduce the marking phase cost by grouping objects with the same lifetime. Once grouped, GC traverses the cluster root rather than each member individually. Enabling asset clustering in Project Settings > Engine > Garbage Collection (`gc.AssetClustreringEnabled=1` — sic, the engine's own spelling; off by default since UE5.0) saves 50%+ of marking time for clustered objects. It works only in cooked builds, so measure it there. The separate Blueprint clustering option was **[removed in UE5.3]**.

```cpp
// UMyDataAsset.h — opt in; the loader calls CreateCluster() after PostLoad for you:
virtual bool CanBeClusterRoot() const override { return true; }
```

### UObject Allocation Patterns **(UE4 + UE5)**

```cpp
// Always provide the correct Outer — it sets the path, the world context and what gets saved with it.
// It does NOT keep the object alive: without a UPROPERTY reference, GC collects it.
Data = NewObject<UMyData>(this);          // Data is a UPROPERTY() member of this class
UMyData* Transient = NewObject<UMyData>(GetTransientPackage()); // no owner: collected at the next GC unless referenced

// NEVER use NewObject inside a constructor — use CreateDefaultSubobject:
MyComponent = CreateDefaultSubobject<UStaticMeshComponent>(TEXT("MeshComp"));

// Runtime (after construction). Use a new name: with the name of an existing subobject, NewObject adds nothing new. It returns the existing component (made with CreateDefaultSubobject) or rebuilds it in place (made with NewObject).
MyComponent = NewObject<UStaticMeshComponent>(this, TEXT("RuntimeMeshComp"));
MyComponent->SetupAttachment(GetRootComponent()); // without it, the component sits at the world origin and does not follow the actor
MyComponent->RegisterComponent();
```

The Class Default Object (CDO) is created once per class, when the class is loaded (native classes: when their module loads, mostly at engine startup). The native constructor runs for the CDO and again for every instance, then property values are copied from the CDO/archetype. This means:
- Never put runtime logic in constructors (map lookups, asset loads, actor queries).
- Renaming a `CreateDefaultSubobject` component between hot reloads corrupts Blueprint assets derived from that class.

### Container Performance Patterns **(UE4 + UE5)**

```cpp
// Pre-allocate before bulk inserts:
TArray<FHitResult> Hits;
Hits.Reserve(64);

// Emplace instead of Add — constructs in-place (avoids copies):
Hits.Emplace(/* constructor args */);

// Reset (keeps allocation) vs Empty (frees it):
Hits.Reset(); // faster when reused each frame
```

`TInlineAllocator` — small fixed-count arrays on the stack:
```cpp
// Elements stored inline with the TArray object (on the stack if TArray is local):
TArray<FVector, TInlineAllocator<8>> LocalPoints;
// When count exceeds 8, falls back to heap; all elements are copied
// Pass to functions via TArrayView:
void ProcessPoints(TArrayView<FVector> Points);
```

FName pitfalls:
- The name table is NEVER GC'd — every unique string added at runtime grows it forever. With procedurally generated names in long sessions, the table can consume significant memory. A trailing `_123` (no leading zero) is stored in the `FName` itself, so `Enemy_1` and `Enemy_2` share one entry: number names that way.
- Constructing an `FName` from a string literal in a hot path is expensive — it acquires a thread lock and searches the name table.

```cpp
// BAD: constructs FName from string on every call:
void MyFunc() { GetBoneRotation(TEXT("spine_01")); }

// GOOD: static local initialized once:
void MyFunc() {
    static const FName SpineBone(TEXT("spine_01"));
    GetBoneRotation(SpineBone);
}
```

`FStringView` (UE4.27 + UE5): a non-owning view over an existing string buffer. Use it as the parameter type in functions to prevent implicit `FString` copies.

| Type | Storage | Comparison | When to Use |
|---|---|---|---|
| `FString` | Heap-allocated `TArray<TCHAR>` | O(n) | Dynamic text construction, I/O |
| `FName` | Global name table index | O(1) integer | Asset names, identifiers, map keys |
| `FText` | Immutable + localization metadata | O(n), culture-aware (`EqualTo` / `CompareTo`) | User-facing UI strings, localization |

---

## Extended Reference: Materials and Shaders — Advanced Patterns

### Dynamic Switch vs Static Switch — A Critical Distinction **(UE4 + UE5)**

A dynamic switch (an `If` or `Lerp` node driven by a scalar parameter, or the `Switch` node **[UE5.2+]**) and a `Static Switch Parameter` node behave fundamentally differently at the GPU level (careful: the graph caption `Switch Param` belongs to the *static* one):

- **Static Switch**: The dead branch is eliminated by the shader compiler. Zero runtime cost for the discarded path. But generates additional shader permutations (one per unique combination of static switch values in instances). Two switches = 4 permutations; eight switches = 256 permutations.
- **Dynamic Switch**: Both branches are compiled into the shader. Both branches consume instruction budget even when not taken. The upside: a dynamic switch keeps a single PSO, while every static permutation in use adds PSO changes (on AMD GPUs, pipeline state changes are what can trigger context rolls).

Rule: use Static Switches for quality tier variations and features that differ per Material Instance. They cannot change Blend Mode or Two Sided: for opaque vs. masked or one-sided vs. two-sided, use `Material Property Overrides` in the Material Instance (also a separate permutation). Use dynamic switches only when the change happens at runtime per-instance (e.g., an actor going wet vs. dry). From [community testing](https://www.reddit.com/r/unrealengine/comments/1hvldzb/so_i_was_always_told_that_switch_params_on/), the Shader Complexity view clearly shows dynamic switch branches burning instructions even when disabled.

A dynamic switch does NOT eliminate branches — both sides are compiled and evaluated. In Shader Complexity view you can clearly see that a disabled dynamic switch branch still burns instructions. Rule: keep static switches below ~5 per master material. Use Material Layering or Material Functions to break up complexity instead of cramming everything into one monolithic graph.

### Custom HLSL Node Reference **(UE4 + UE5)**

The `Custom` node allows raw HLSL inline — essential for packed texture decoding, raymarching, complex math, and reducing node-graph spaghetti ([Ben Cloward's HLSL tutorial](https://www.youtube.com/watch?v=qaNPY4alhQs)).

Complete pitfall list:
- **Limited preview**: the node thumbnail does compile your HLSL, but draws it on a flat tile, so code that depends on scene textures, depth or world position looks black or wrong there. Test by applying to a mesh in the viewport.
- **TEXCOORD overflow**: limit of 8 UV interpolators (16 scalars, shared between TexCoords and `VertexInterpolator` nodes; same in UE5). Use the `Customized UVs` panel to pre-pack data into UV slots.
- **Texture sampling syntax**: use `Texture2DSample(Tex, TexSampler, UV)` where `Tex` is a Texture Object input pin; the matching `TexSampler` is generated automatically from the pin name. Cannot use `tex2D()` directly in SM5 pixel shaders.
- **Loop unrolling**: the HLSL compiler aggressively unrolls loops. Add `[loop]` for dynamic loop counts that must not be unrolled.
- **Helper functions**: can be wrapped in a struct declaration, or kept in your own `.ush` listed in the node's `Include File Paths` (map its folder with `AddShaderSourceDirectoryMapping`). `/Engine/Private/Common.ush` is already included in every material shader.
- **View uniforms**: Custom nodes can read `View.ViewToClip`, `View.TranslatedWorldToView`, and other view-uniform data. Document what uniforms you reference so future artists know the dependency.

### WPO Performance — Complete Guide **(UE5 only)**

WPO was unsupported in early Nanite (UE5.0). Available from UE5.1, with per-cluster culling by maximum WPO displacement since UE5.2 and a distance cut-off for WPO in VSM clipmaps since UE5.4.

Key setting **[UE5.2+]**: `Max World Position Offset Displacement` in the material. Nanite uses this value to cull clusters that cannot be affected by WPO. Setting it too high inflates culling bounds; 0 (the default) means *no maximum* — WPO still runs, offsets are not clamped, and the bounds are not extended, so large offsets can be culled or self-occlude. To switch WPO off, use `World Position Offset Disable Distance` or `Evaluate World Position Offset` on the component. This is the single most impactful WPO knob in production.

Velocity buffer: materials with WPO must write per-vertex velocity for correct TSR/motion blur. This is automatic for opaque WPO materials (`r.Velocity.EnableVertexDeformation`, default 2 = on unless `r.VelocityOutputPass=2`); translucent materials need the `Output Depth and Velocity` checkbox.

PDO + Lumen ghosting: when PDO is active and Lumen's temporal GI is accumulating, displaced pixels cause smearing during camera movement. Mitigation: keep PDO displacement short-range, or disable Lumen screen traces — a per-view switch, not per material: `r.Lumen.ScreenProbeGather.ScreenTraces 0`, or untick `Screen Traces` in a Post Process Volume **[UE5.4+]**.

### Runtime Virtual Texture (RVT) — Complete Setup **(UE4.23+ / UE5)**

RVT is a cached virtual texture: the landscape renders into its pages on demand (when a page becomes visible or is invalidated, not every frame), and objects sample from it for context-sensitive shading. Primary use cases: landscape blending at object bases, footprint/decal stamping, terrain-conforming roads.

Setup checklist:
1. **[UE5.5 and older]** Turn on `Enable virtual texture support` in Project Settings (`r.VirtualTextures`, off by default until UE5.6). Then create a `Runtime Virtual Texture` asset.
2. Place a `Runtime Virtual Texture Volume` over the landscape.
3. Assign the RVT asset to the volume; set bounds from the landscape.
4. Add the RVT to the landscape's Virtual Textures array.
5. Modify the landscape material: add `Runtime Virtual Texture Output` node.
6. Modify prop materials: add `Runtime Virtual Texture Sample` node.

VT thrashing signs: visible resolution flickering, the red Page Residency line of `r.VT.Residency.Show` **[UE5 only]** staying near the top. Causes: undersized pool, negative mip bias on VT Sample nodes, zero-gradient UV sampling (requests mip 0 for entire surface). Monitor with `r.VT.Residency.Show 1` — if the green (mip bias applied) value is non-zero, the engine is degrading texture resolution.

---

## Niagara VFX Advanced Patterns

### Niagara Scalability and Effect Types **(UE4.25+ / UE5)**

The `Niagara Effect Type` asset **[UE4.25+]** is the global control center for scalability: cull distances, max instances, spawn count scales, and budget limits. Every Niagara system should have an Effect Type assigned.

Per-system scalability settings to configure per quality level:

| Setting | Purpose |
|---|---|
| `Spawn Count Scale` | Reduce particle count at lower quality |
| `Max Distance` | Hard kill beyond world-space distance |
| `Max Effect Type Instances` / `Max System Instances` | Cap on live instances of all systems sharing the Effect Type / of one system |
| `Update Frequency` | How often scalability/culling is re-evaluated (Spawn Only, Low 1 s, Medium 0.5 s, High 0.25 s, Continuous) — not the simulation tick rate |

The Significance Handler within the Effect Type determines which systems survive budget pressure: `Distance` (closest wins), `Age` (newest wins), or your own C++ `UNiagaraSignificanceHandler`. For bullet impacts with max 100 instances, Distance ensures only the nearest impacts render.

### Niagara Data Channels (NDC) — Deep Dive **(UE5.3+)**

NDC allows different Niagara systems to communicate asynchronously — one system writes data, another reads it, by default one frame later. `Read Current Frame` on the reader removes that delay, but then the reader must tick after the writer or it misses the data. It replaces the older event system for cross-emitter spawning patterns and global VFX state.

Architecture: NDC data is transient — the channel holds the current frame and, with `Keep Previous Frame Data` (on by default), the previous one. After that the data is gone. Use for:
- Bullet impacts spawning multiple effect types from one location
- Rain writing wetness data read by puddle splashes
- Global wind direction affecting all outdoor particle systems without Blueprint overhead
- Crowd systems publishing density data read by ground-disturbance effects

Key limitation: NDC cannot be used to pass persistent state between frames. For persistent shared state, use a Render Target, a Texture2D written per frame, or a C++ Data Asset.

### GPU Simulation — Fixed Bounds and Distance Fields **(UE4 + UE5)**

GPU simulations require fixed bounds. Dynamic bounds are not supported for GPU emitters: without fixed bounds the engine falls back to a small default box (±100 units), and the effect disappears silently once that box is off-screen. Use `Fix Bounds` in Niagara Editor after tuning the effect. For traveling effects (projectile trails), expand bounds generously.

GPU particle Distance Field collision uses the Global Distance Field — a coarse, scene-wide approximation with an effective range of 20,000 units (200 m) from the camera by default (`Global Distance Field View Distance` in World Settings). Beyond that range, collisions become unreliable. `Particle Radius Scale` default 0.1 is often too small for reliable collision detection; increase to 1.0–5.0 for visible effects.

GPU readback (UE4.26+): GPU particles can export data back to CPU/Blueprint at a measurable cost. Always profile with `stat Niagara` before relying on GPU readback in production.

---

## Audio Advanced Patterns

### Sound Concurrency Deep Dive **(UE4 + UE5)**

Sound Concurrency assets define how the engine handles budget overruns for a sound category.

| Parameter | Effect |
|---|---|
| `MaxCount` | Maximum simultaneous active sounds |
| `ResolutionRule` | `StopFarthestThenOldest` (default). `StopQuietest`: kill the quietest active sound. `PreventNew`: reject new sounds when at cap. Also `StopOldest`, `StopLowestPriority` and others |
| `RetriggerTime` | Minimum seconds between new instances (prevents rapid-fire spam) |
| `bLimitToOwner` | Count the cap per owning actor instead of globally |
| `VolumeScale` / `VolumeScaleMode` | Duck group members by `VolumeScale`; the mode picks who is ducked most (older, more distant, or lower-priority sounds) |

Concurrency is not inherited through Sound Classes: assign it on each sound asset (`Concurrency Set`, which can hold several assets) or override it on the Audio Component. Use separate assets for special cases (player footsteps need more budget than enemy footsteps).

### Stream Caching **(UE4.24+ / UE5)**

Streaming audio only makes sense for long files (typically > 5–10 seconds). Short sounds benefit from loading into memory — random-access memory playback is faster than stream-on-demand.

```ini
au.streamcaching.TrimCacheWhenOverBudget=1       ; default
au.streamcaching.StreamCacheSizeOverrideMB=64    ; 0 = use Project Settings > Platforms > (platform) > Max Cache Size (KB)
```

For music and long ambient, streaming is essential. For SFX, evaluate each sound: streaming adds I/O latency and CPU overhead for seek. Short gunshots, footsteps, and UI sounds should be loaded into memory. **[UE5.0+]** You no longer opt in to streaming: every Sound Wave goes through the stream cache unless it is procedural or its `Loading Behavior Override` is `Force Inline` (whole sound in memory). `Retain on Load` keeps only the first chunk resident.

### Audio Mixer and Submix Architecture **(UE4.24+ / UE5)**

The Audio Mixer architecture (default since UE4.24) enables per-source submix routing, plugin DSP effects, and MetaSound's Quartz integration. Each source can route to one or more Submixes (SFX Bus, Music Bus, Voice Bus). Add effects (EQ, reverb, compressor) at the submix level rather than per-sound for efficient processing — one reverb instance on the Environment submix versus one per environmental sound.

For HRTF spatialization: set `Spatialization Method = Binaural` in Sound Attenuation settings and select a spatialization plugin per platform in Project Settings. HRTF adds CPU cost per virtualized source. Budget carefully — HRTF is not free.


---

## Extended Reference: World Partition Internals

### Runtime Streaming Grid Architecture **(UE5 only)**

The World Partition runtime streaming grid divides the world into a spatial grid of cells. Each cell has a size (in centimeters) and a loading range. When a Streaming Source (typically the Player Controller) enters the loading range of a cell, that cell begins async streaming. When the source moves outside the range, the cell begins unloading.

Grid configuration:
```
World Settings → World Partition Setup → Runtime Settings   (per map, not an ini key or CVar)
  Cell Size     = 12800   ; 128 meters (value in cm!)
  Loading Range = 25600   ; 256 meters = 2x Cell Size
```

**[UE5.4+]** New maps use the Runtime Hash Set: the same values sit under Runtime Partitions → Main Layer.

The default 128 m (12800 cm) works for most cases:
- Dense urban environments: use 64 m cells for finer-grained streaming
- Sparse terrain/landscapes: use 256 m cells to reduce cell count and streaming overhead

For fast vehicles or flight: add a predictive streaming source based on the player's velocity vector to pre-load 1–2 cells ahead. The default Streaming Source (player controller) is purely reactive — it only triggers streaming after the player is already in the area.

Watch out for large actors that span more than one cell size (churches, bridges) — they are "promoted" to a higher grid level and may load independently of normal cells. Design hero structures to fit within cell boundaries, or be prepared for them to have different load behavior.

### HLOD in World Partition — Practical Setup **(UE5 only)**

HLOD in World Partition consists of meshes or impostors rendered for distant streaming cells. **[UE5.4+]** The default landscape setting (`HLOD Mesh Source LOD Policy` = Lowest Detail LOD) makes HLODs look like grey blobs at distance.

Key configurations:
```ini
; [UE5.4+] World Settings → Runtime Partitions → HLOD Setups (shown as "HLOD Partitions" from UE5.7).
; Older maps on the spatial hash grid: set Loading Range in the HLOD Layer asset itself.
; INDEX [0] — HLODLayer_Instanced: set Loading Range to cover mountains
; INDEX [1] — HLOD Merged: in the HLOD Layer merge settings use a specific LOD level, not the lowest-detail one
; Landscape actor → HLOD → HLOD Mesh Source LOD Policy = Specific LOD (4-5)
```

HLOD Instancing type: for Nanite meshes, set HLOD Layer Type = Instancing (no decimation). Nanite handles detail, and instancing streams faster. This prevents the "grey blob" problem for medium-distance Nanite content.

HLOD1 serves double duty: it is also consumed by Lumen's Far Field pass for GI beyond Max Trace Distance (200 m by default) — hardware ray tracing only, off by default (`r.LumenScene.FarField=1`). If you skip building HLOD, Lumen Far Field will have no geometry to illuminate. Always build HLOD before evaluating Lumen quality in open worlds.

### OFPA Source Control Workflow **(UE5 only)**

One-File-Per-Actor (OFPA) stores each actor as a separate file in the `__ExternalActors__` folder. With non-Perforce VCS (Git LFS, SVN), this creates some specific workflow considerations:

- New actors create only their own file under `__ExternalActors__`; the `.umap` changes only for level-owned data (World Settings, Level Blueprint and similar)
- Auto-Save writes backups to `Saved/Autosaves`, not to `__ExternalActors__`. Only the `Backup and Overwrite` method **[UE5.2+, Beta]** saves in place and can flood source control with actor files — avoid it for large WP scenes
- Conflicts in actor files are usually binary (they are serialized UAssets) — resolve by taking one version entirely
- Before renaming folders containing OFPA data: check and update all references first with the Reference Viewer

Diagnostic command:
```
wp.Editor.DumpStreamingGenerationLog
; Output in: Saved/Logs/WorldPartition/
```

This logs which actors ended up in which streaming cells, their load ranges, and their HLOD assignments. Essential for debugging unexpected streaming behavior or cell count explosions.

---

## Blueprint Anti-Patterns

### `Get All Actors Of Class` — Detailed Analysis **(UE4 + UE5)**

`Get All Actors Of Class` gathers every instance of the class (and its subclasses) through the engine's per-class object hash and builds a new TArray on every call. In packaged builds the cost scales with the number of matching actors, not with world size (**[UE5.5+]** editor and PIE builds also intersect the result with the world's actor lists, so they look worse):

- A rare class is cheap to gather; `Actor`, `Pawn`, or another broad base class approaches a full world scan
- Called in Tick at 60 fps: the gather and the array fill repeat 60 times per second, for every caller
- On a server the cost multiplies with the number of actors calling it, not with the number of connected clients

Of the whole `Get All Actors...` family, **`Get All Actors With Interface` is the worst offender** — besides iterating every actor in the world, it also iterates all classes each actor inherits from to check whether it implements the interface. *(contributed by [Urszula Kustra](https://www.linkedin.com/in/urszula-kustra/))*

Correct alternatives:
- **Manager/Subsystem registration**: actors register themselves in GameMode or GameState in BeginPlay and unregister in EndPlay. The manager holds a typed TArray. Zero lookup cost.
- **Octree (spatial partitioning)**: for spatial "what is near X" queries, an octree beats any world scan. See e.g. the [UE-DynamicOctree plugin](https://github.com/BenVlodgi/UE-DynamicOctree) — written for UE5, but since it contains no Content it is relatively easy to port to UE4. *(contributed by [Urszula Kustra](https://www.linkedin.com/in/urszula-kustra/))*
- **Overlap/collision events**: for "all enemies within radius," use `Sphere Overlap Actors`, or `GetOverlappingActors` on a collision component — spatially accelerated, no world scan. (A multi trace by channel stops at the first blocking hit, so it can miss enemies.)
- **Gameplay Tag queries**: for heterogeneous actor types, store a `TMap<FGameplayTag, FActorList>` in a Subsystem and query by tag (`FActorList` = a USTRUCT wrapping `TArray<TWeakObjectPtr<AActor>>`; nested containers cannot be `UPROPERTY`).

### Pure Functions — Execution Model Explained **(UE4 + UE5)**

A "Pure" Blueprint node (green, no execution pins) is re-evaluated every time its output is consumed by a downstream node. If you wire a costly pure function's output into three nodes, the function executes three times.

This is architecturally correct in functional programming terms — pure functions have no side effects, so re-evaluation is safe. But in Blueprints, "pure" only means no exec pin, not that it is truly free to call. A pure function that iterates an array will iterate it once per downstream consumer.

Fix: call the function once as an impure (non-pure) call, cache the output in a local variable, then consume the variable. Cast nodes have a right-click `Convert to impure cast`; for a function, untick `Pure` in its details or wrap it in a non-pure function.

**[UE5.5+]** UE5.5 makes this easier: right-click the pure function node in the Event Graph and choose **Show Exec Pins** — only that single call site converts to an impure call. The option is available on most `CallFunction` nodes, unless they override `UK2Node_CallFunction::CanToggleNodePurity`. *(contributed by [Urszula Kustra](https://www.linkedin.com/in/urszula-kustra/))*

### Soft Reference Memory Escape Patterns **(UE4 + UE5)**

The memory leak from hard references in Blueprints can be traced systematically:

1. Open the suspect Blueprint in the editor
2. Right-click the asset in the Content Browser → `Size Map`
3. The Size Map shows a tree of all directly and transitively hard-referenced assets
4. Any class referenced via `Cast To` appears as a hard reference

The escape pattern:
- Change casts to `Cast To Actor` (or another lightweight base class) — the specific derived class is no longer a hard reference
- Use Blueprint Interfaces instead of direct casts for cross-Blueprint communication
- For assets (meshes, textures, sounds) that should only load on demand: use `TSoftObjectPtr<T>` and `Async Load Asset`

When direct casting is acceptable: within the same module (e.g., a Component casting to its owning actor), or when the reference cost has already been paid and the result is cached in a variable (cast once in BeginPlay, store the result).

### Blueprint VM Optimization Cheat Sheet **(UE4 + UE5)**

| Anti-Pattern | Cost | Fix | Engine |
|---|---|---|---|
| Event Tick left in every actor | Per-frame VM dispatch | Delete unused Event Tick nodes; uncheck Start with Tick Enabled | UE4 + UE5 |
| `Get All Actors Of Class` in Tick | O(instances) gather + allocation every frame | Manager/subsystem registration | UE4 + UE5 |
| Cast To BP_X in UI Blueprint | BP_X fully loaded in memory | BPI or base-class cast | UE4 + UE5 |
| Pure node wired to 3 consumers | Executes 3 times | Convert to impure + cache | UE4 + UE5 |
| `ForEachLoop` without break | Full array always traversed | ForEachLoopWithBreak + Break pin | UE4 + UE5 |
| Spawn actor in Construction Script | Blueprint: refused, the spawn returns None with a log warning. C++ `OnConstruction`: the spawn works and orphans an actor on every rerun | Child Actor Component | UE4 + UE5 |
| `Make Array` in Tick | Heap alloc every frame | Member variable array | UE4 + UE5 |
| `Delay` for cancellable logic | Cannot be cancelled from Blueprint (only dropped when the owner is destroyed) | Set Timer by Event | UE4 + UE5 |
| `Sequence` to spread work over time | All pins fire in same frame | Set Timer by Event chain | UE4 + UE5 |
| `Set Timer by Event` without handle | Cannot cancel | Store handle, use Clear Timer | UE4 + UE5 |
| Polling `Is Valid` in Tick | Unnecessary GC lookups | Event/delegate on destroy | UE4 + UE5 |
| Direct cast in UI widget to player | Character class in memory always | Blueprint Interface | UE4 + UE5 |
| `Set Actor Tick Enabled` in Tick | Recursive overhead | Call only on state transitions | UE4 + UE5 |
| Hard ref in GameInstance variable | Asset loaded for entire session | Soft reference + lazy load | UE4 + UE5 |

---

## Tech Art Tricks

### Foliage Nanite — Practical Decision Matrix **(UE5 only)**

The correct approach to foliage rendering in UE5 depends on several interacting factors:

| Foliage Type | Recommended Approach | Reason |
|---|---|---|
| Dense grass, short ground cover | Non-Nanite HISM with LODs | < 300 triangles per instance; Nanite overhead not worth it |
| Small bushes, flowers | Non-Nanite HISM with LODs | Masked material would force the slower programmable raster path |
| Medium shrubs with alpha-card leaves | Opaque geometry leaves + Nanite | Eliminates masked material overhead |
| Trees with wind animation | Nanite + WPO with `World Position Offset Disable Distance`; **[UE5.7+, Experimental]** Nanite Foliage with skinned wind | WPO runs only close up; Nanite is per mesh, so "LOD0 classic, LOD1+ Nanite" cannot be built on one mesh |
| Rocky ground clutter | Nanite + ISM | Simple opaque material, enough triangles, instance batching |
| Cliff faces, large rocks | Nanite | Hero assets, benefits most from Nanite's micro-polygon rendering |

**Nanite Foliage [UE5.7+, Experimental, off by default]** changes this matrix: fully modelled leaves instead of masked cards, Assemblies for repeated parts, Voxels for the distant canopy (Static Mesh → Nanite Settings → Shape Preservation = `Voxelize`), and bone-driven Dynamic Wind instead of WPO. Enable it in Project Settings > Rendering. It is still Experimental in 5.9, so for 5.6 and older, or a project close to shipping, keep the table above.

The procedural foliage spawner creates thousands of instances. For collision: use a proximity sphere around the player instead of per-instance physics collision. The engine cannot efficiently process physics on 50,000 foliage instances.

### Custom Depth Stencil — Stencil Value Strategy **(UE4 + UE5)**

The 8-bit stencil (values 0–255) should be allocated as a shared resource across systems:

- Values 0: unused / default
- Values 1–15: outline system (character selection, interaction highlights)
- Values 16–31: hit-flash system (enemy hit indicator)
- Values 32–47: decal masking (footprints on stencil == 32 surfaces only)
- Values 48–63: see-through walls (X-ray mode for walls with stencil == 48)

This allows a single Custom Depth pass to serve multiple systems simultaneously, rather than adding a separate render pass per feature. The cost: one extra depth-only pass for all actors with Custom Depth enabled.

Performance note: the Custom Depth pass adds a separate batch of draw calls for all marked actors. For systems that activate/deactivate frequently (hit flash), toggle `Render Custom Depth Pass` on the component rather than enabling it permanently. Permanent enablement on hundreds of actors defeats the purpose of the selective pass.

### Render Targets for Procedural Workflows **(UE4 + UE5)**

Render Targets let you run material evaluation and store the result as a texture for subsequent frames. Production uses:
- Procedural terrain masks (snow accumulation, wetness spreading)
- Ripple simulations (water surface disturbed by rain or movement)
- Trail/history effects (footprints in snow, tire tracks in mud)
- Decal accumulation (permanent damage decals composited into a surface mask)

Performance rules:
- GPU readback is expensive: `ReadPixels` (C++) and the `Read Render Target Pixel` nodes are synchronous and stall the CPU-GPU pipeline (the engine header calls the nodes an "incredibly inefficient and slow operation"). Use `FRHIGPUTextureReadback::EnqueueCopy` (non-blocking async readback) for gameplay data and read the result only once `IsReady()` returns true, usually 1–3 frames later.
- `Begin/EndDrawCanvasToRenderTarget` when performing multiple draws per frame — this reuses the FCanvas object. `DrawMaterialToRenderTarget` recreates the FCanvas each call, leading to O(N) allocations for N draws per frame.
- Render Targets that update every frame contribute to GPU memory bandwidth. Size them appropriately — a 1024×1024 RGBA8 Render Target updating at 60 fps = ~252 MB/s of write bandwidth.

### Lumen Surface Cache — Advanced Tuning **(UE5 only)**

The Lumen Surface Cache is a set of cards (Lumen Cards) generated for each mesh. Understanding what determines card quality:

- Object must be at least ~10 cm in size (`r.LumenScene.SurfaceCache.MeshCardsMinSize`)
- Up to 12 cards per mesh by default — enough for simple shapes
- Interior-critical meshes (rooms, corridors) may need more than 12 (`Max Lumen Mesh Cards` in Static Mesh Editor → Build Settings), but splitting them into modules works better
- Thin objects (walls, fences) may need `Two-Sided Distance Field Generation` enabled in mesh settings

Pink artifacts in the Surface Cache visualization mean:
- The card is not yet updated (normal during load)
- The mesh is too complex for its cards (one-piece interiors, deep cavities) — split it or raise `Max Lumen Mesh Cards`

Yellow areas = no valid cards: the mesh is culled (too distant or too small) or is not generating cards (check `Generate Mesh Distance Fields` is enabled). For culled meshes, lower `r.LumenScene.SurfaceCache.MeshCardsMinSize` or check `Emissive Light Source` on the actor to prevent culling for emissive sources.

---

## ISPC — Shaders for the CPU **(UE4 + UE5)**

Based on my talks *ISPC: the shaders for CPU* (GIC 2025) and *ISPC: The Next Chapter* (GIC 2026). A written companion to the first talk is available as an article: [ISPC — the shaders of CPU (Pixelant Games blog)](https://pixelantgames.com/blog/ispc-the-shaders-of-cpu/).

[ISPC](https://ispc.github.io/) (Intel Implicit SPMD Program Compiler) is an open-source (BSD) compiler and C-like language that turns scalar-looking code into SIMD code for SSE2/SSE4, AVX/AVX2, AVX-512, and ARM NEON. The mental model is exactly a shader: you write the code for **one element** — like a pixel shader is written for one pixel — and the compiler runs it across a *gang* of SIMD lanes. Unreal has shipped ISPC since **UE 4.23** (introduced for Chaos), and it is the reason big chunks of animation, cloth, and audio code in the engine come with an `.ISPC` console variable next to them.

Why care? Most games use their CPU's SIMD units at a fraction of their potential: auto-vectorization is conservative and breaks easily, and intrinsics are platform-specific and painful to maintain. ISPC sits in the sweet spot:

| Approach | Performance | Portability | Ease of Use | Maintenance |
|---|---|---|---|---|
| Scalar C++ | Low | Excellent | Easy | Easy |
| Compiler auto-vectorization | Medium (fragile) | Excellent | Easy | Easy |
| SIMD intrinsics | High | Poor | Hard | Hard |
| **ISPC** | **High** | **Good** | **Medium** | **Medium** |
| Assembly | Highest | Very poor | Very hard | Very hard |

Intel's own guidance and the ISPC site claim roughly **3× over scalar on 4-wide SSE and 5–6× on 8-wide AVX2** for suitable kernels ([ispc.github.io](https://ispc.github.io/), [Intel — SIMD Made Easy with ISPC](https://www.intel.com/content/dam/develop/external/us/en/documents/simd-made-easy-with-intel-ispc.pdf)). In my experience the cost side matters just as much: a typical kernel takes **3–5 hours in ISPC vs 8–12 hours in intrinsics** — and you get one codebase for SSE, AVX, and NEON instead of three.

The same loop, in intrinsics and in ISPC:

```cpp
// SSE intrinsics (x86 only, manual tail handling not shown)
void Add_SSE(float* a, float* b, float* out, int count)
{
    for (int i = 0; i < count; i += 4)
    {
        __m128 va = _mm_load_ps(&a[i]);
        __m128 vb = _mm_load_ps(&b[i]);
        _mm_store_ps(&out[i], _mm_add_ps(va, vb));
    }
}
```

```c
// ISPC — cross-platform, tail handled automatically
export void Add_ISPC(uniform float a[], uniform float b[],
                     uniform float out[], uniform int count)
{
    foreach (i = 0 ... count)
    {
        out[i] = a[i] + b[i];
    }
}
```

### What Is ISPC and the SPMD Model

**SPMD** (Single Program, Multiple Data) is the programming model; SIMD is the hardware it compiles to. You write one program; a **gang** of *program instances* executes it in lockstep, one instance per SIMD lane:

| Term | Meaning | AVX2 example |
|---|---|---|
| Program instance (lane) | One "copy" of your code executing | 8 instances |
| `programCount` | Instances running in parallel (gang width) | 8 |
| `programIndex` | ID of the current instance, 0-based | 0–7 |
| Gang | All program instances executing together | "the gang of 8" |

Gang width depends on the target: 4 on SSE and NEON, 8 on AVX2, 16 on AVX-512 (but Unreal builds its AVX-512 variant as `avx512skx-i32x8`, so in the engine it stays 8). `foreach` maps loop iterations onto lanes and **handles the tail automatically** — 99 iterations on AVX2 run as 12 full chunks plus one final chunk with 3 active and 5 masked-off lanes.

```c
export void ShowProgramIndex(uniform float output[])
{
    foreach (i = 0 ... 32)
    {
        output[i] = programIndex;
    }
}
// On AVX2 (8-wide): output[] = {0,1,2,3,4,5,6,7, 0,1,2,3,4,5,6,7, ...}
```

**`uniform` vs `varying` — the most important concept in the language:**

- `uniform` = one value shared by the whole gang, stored as a scalar. Loop bounds, base pointers, constants, configuration.
- `varying` = one value **per lane**, stored in a SIMD register (8 floats = 32 bytes on AVX2). **This is the default** — which is gotcha #1: write `uniform` on every scalar explicitly.
- `uniform float data[]` means the *pointer* is uniform, not the contents — each lane reads a different `data[i]`.
- uniform → varying converts implicitly (a broadcast). **varying → uniform is a compile error** — which of the 8 values would it take? Use a reduction instead: `reduce_add`, `reduce_min`, `reduce_max`.
- Varying "infects" everything it touches: `uniform + varying = varying`.

The classic beginner bug and its fix:

```c
// WRONG — compiles without a single warning and undercounts: `total` is uniform,
// so each gang adds 1 at most (124 instead of 527 on 1000 random floats)
export uniform int CountAboveThreshold(uniform float data[],
                                       uniform int count, uniform float threshold)
{
    uniform int total = 0;
    foreach (i = 0 ... count)
    {
        if (data[i] > threshold)
            total += 1;   // bug: +1 per gang when any lane passes, not +1 per lane
    }
    return total;
}

// CORRECT — per-lane accumulator + one reduction at the end
export uniform int CountAboveThreshold(uniform float data[],
                                       uniform int count, uniform float threshold)
{
    varying int laneCount = 0;
    foreach (i = 0 ... count)
    {
        if (data[i] > threshold)
            laneCount += 1;
    }
    return reduce_add(laneCount);
}
```

The same two-phase pattern gives you dot products and statistics:

```c
export uniform float DotProduct(uniform float A[], uniform float B[], uniform int Count)
{
    float Sum = 0.0f;                    // varying accumulator
    foreach (i = 0 ... Count)
        Sum += A[i] * B[i];
    return reduce_add(Sum);              // one reduction at the end, never per iteration
}

export void ComputeStats(uniform float data[], uniform int count,
                         uniform float * uniform outMin,
                         uniform float * uniform outMax,
                         uniform float * uniform outAvg)
{
    varying float vMin = 1e30f, vMax = -1e30f, vSum = 0.0f;
    foreach (i = 0 ... count)
    {
        float val = data[i];
        vMin = min(vMin, val);
        vMax = max(vMax, val);
        vSum += val;
    }
    *outMin = reduce_min(vMin);
    *outMax = reduce_max(vMax);
    *outAvg = reduce_add(vSum) / count;
}
```

**Masking:** an `if` on a varying condition does not branch per lane — the whole gang runs every side that at least one lane takes, and only the active lanes commit results. Worst case (50/50 split) costs time(A) + time(B). If lanes usually agree, the cost is minimal. This is identical to divergence on a GPU, and the remedies are the same (see Patterns below).

**Memory layout — SoA is the rule, not a tip.** A varying index into an Array-of-Structures is a **gather**, and gathers are brutally expensive on the CPUs you ship to. Throughput of `vpgatherdd ymm` per instruction ([uops.info](https://uops.info/html-instr/VPGATHERDD_YMM_VSIB_YMM_YMM.html)):

| CPU | Cycles per gather instruction |
|---|---|
| Arrow Lake P-core | 3.1 |
| Zen 5 | 5.7 |
| Zen 4 / Zen 3 | 8.0 |
| **Zen 2 (PS5 / Xbox Series)** | **16.0** |
| Contiguous 256-bit load (comparison) | 0.5 (0.33 on Arrow Lake P-core) |

On these CPUs a gather is ~9–32× slower than a contiguous load (~50× on Rocket Lake and Kaby Lake) — and ~3× more expensive on current consoles than on desktop Zen 5. Structure-of-Arrays turns those gathers into contiguous vector loads:

```c
// AoS — vectorizes, but every field access is strided
struct Particle { float x, y, z, vx, vy, vz; };
export void UpdateParticles_AOS(uniform Particle particles[],
                                uniform float dt, uniform int count)
{
    foreach (i = 0 ... count)
    {
        particles[i].x += particles[i].vx * dt;
        particles[i].y += particles[i].vy * dt;
        particles[i].z += particles[i].vz * dt;
    }
}

// SoA — contiguous loads, optimal SIMD
export void UpdateParticles_SOA(uniform float x[],  uniform float y[],  uniform float z[],
                                uniform float vx[], uniform float vy[], uniform float vz[],
                                uniform float dt, uniform int count)
{
    foreach (i = 0 ... count)
    {
        x[i] += vx[i] * dt;
        y[i] += vy[i] * dt;
        z[i] += vz[i] * dt;
    }
}
```

Unreal's `FVector` arrays are AoS — sometimes it pays to convert to SoA for processing and back afterwards. The stdlib helps: `aos_to_soa3()` / `aos_to_soa4()` / `soa_to_aos3()` unpack packed vectors without gathers (Epic's engine kernels use `Math/Aossoa.isph` for exactly this), and `soa<8>` types plus AoSoA layouts (chunks of `float x[8]; float y[8]; ...`) give cache locality *and* SIMD-friendly access.

**Language correctness notes** (things commonly gotten wrong in online material, including AI-generated tutorials):

- The coherent-branch keyword is **`cif`** (plus `cwhile`/`cfor`/`cdo`), not "coherent if".
- **Nested `foreach` is illegal.** For 2D iteration use the multi-dimensional form: `foreach (y = 0 ... h, x = 0 ... w)`.
- `print()` uses **`%` for every type** — there is no `%d`/`%f`: `print("count = %\n", programCount);`
- **`const` is supported.** Declare `uniform const float data[]` and the generated header emits `const float*` — no `const_cast` wrappers needed on the C++ side.
- `export` functions can only take `uniform` parameters and return `uniform` values; return multiple results through out-pointers.

### Compiling and Integrating ISPC with UE **(UE4.23+ / UE5)**

**Standalone pipeline:** the ISPC compiler takes a `.ispc` file and emits an object file plus a C/C++ header declaring the exported functions in `namespace ispc`. With multiple targets (`--target=sse4,avx2,avx512skx-x16`) it emits one object per ISA plus a small dispatcher that checks CPUID on the first call, caches the result, and routes every call to the best version — you ship one binary that uses AVX-512 where it exists and falls back to SSE4 where it doesn't. Useful flags: `-O2`, `--pic` (non-Windows), `--emit-asm` (inspect codegen), `-h header.h`. You can also explore codegen interactively at [ispc.godbolt.org](https://ispc.godbolt.org/).

**In Unreal, UBT does almost everything for you:**

1. Add the module dependency in `Build.cs`: `PublicDependencyModuleNames.Add("IntelISPC");` (or Private).
2. Drop `Foo.ispc` into the module's `Private/` folder — UBT detects `.ispc` files automatically; there is no file list to maintain.
3. Call it from C++:

```cpp
#if INTEL_ISPC
#include "Foo.ispc.generated.h"
#endif

void FMySystem::Update()
{
#if INTEL_ISPC
    if (bMySystem_ISPC_Enabled)   // gate behind a CVar, Epic-style
    {
        ispc::FooUpdate(X, Y, Z, Count);
        return;
    }
#endif
    FooUpdate_Scalar(X, Y, Z, Count);  // always keep the scalar fallback
}
```

4. Keep a scalar C++ path for `!INTEL_ISPC` platforms and for A/B testing. Epic's convention is a `bX_ISPC_Enabled` bool paired with a `X_ISPC_ENABLED_DEFAULT` define per kernel.

**Struct layout must match bit-for-bit** between ISPC and C++ (use fixed-width types, mind padding). Do what Epic does and enforce it at compile time:

```cpp
static_assert(sizeof(ispc::FVector) == sizeof(Chaos::FVec3), "sizeof(ispc::FVector) != sizeof(Chaos::FVec3)");
```

**Build settings:**

| Setting | Where | Notes |
|---|---|---|
| `bCompileISPC` | TargetRules (`.Target.cs`) | Master toggle; on by default on Windows and Linux (already in UE4.27), and on Android **[UE5.5+]**. iOS and, since UE5.1, Mac get no default: without `bCompileISPC = true` in your target they run the non-ISPC paths. Changing it needs a unique build environment |
| `INTEL_ISPC` | Public define of the `IntelISPC` module | `1/0`, follows `bCompileISPC` — guard your includes and calls with it |
| `MinCpuArchX64` | TargetRules / ModuleRules | None/AVX/AVX2/AVX512 minimum CPU target for the **C++** code; replaced `bUseAVX` in UE 5.3. Does not change the ISPC targets below |
| UBT x64 targets | fixed; TargetRules `ISPCTargetsX64` **[UE5.9+]** | `avx512skx-i32x8, avx2, avx, sse4` (multi-target + dispatcher); Android x64 builds `sse4` only. **[UE5.9+]** `ISPCBaselineOnlyFiles` builds rarely used kernels for one ISA; `ISPCStubFiles` emits empty bodies, so list only kernels your target never calls |
| UBT arm64 targets | fixed | `neon` |

The generated header lands in `Intermediate/Build/<Platform>/<Arch>/<Target>/<Config>/<Module>/Foo.ispc.generated.h`; it is generated before the C++ compiles. Objects are built per ISA (e.g. `Foo.ispc_avx2.obj`, `.o` outside Windows) and are never part of unity builds.

**Engine/compiler version history:**

| UE | Bundled ISPC | Notes |
|---|---|---|
| 4.23 (2019) | — | ISPC introduced for Chaos |
| 4.25 | — | Console support (PS4/Xbox) |
| 5.1–5.3 | 1.18.0 | |
| 5.4 | 1.21.0 | |
| 5.5 | 1.24.0 | ISPC on by default on Android; multi-arch builds (Mac universal, Win arm64+x64) |
| 5.6 | 1.24.0 (LTO rebuild) | `.ispc` compilation ~40% faster |
| 5.7 | 1.24.0 or 1.25.3 (sources conflict) | Run `Engine/Source/ThirdParty/Intel/ISPC/bin/<Platform>/ispc --version` to see which one you have. Consoles keep using the ISPC from the platform SDK (e.g. `prospero-ispc` on PS5) |
| 5.8 | see 5.7 | ISPC texture-compression fallback codecs deprecated in favor of Oodle Texture |
| 5.9 (Dec 2026) | see 5.7 | Configurable x64 target list (`ISPCTargetsX64`); FMA disabled for Editor and Program targets; engine source is public on GitHub, so you can read every kernel without a linked Epic account |

Note the engine trails upstream ISPC ([releases](https://github.com/ispc/ispc/releases)) by several versions (1.32.0 upstream, October 2026) — recent compilers added VNNI/AVX-512 targets, big shuffle/masked-load speedups, and (1.30+) AMX support, none of which UE uses out of the box yet. If you bring your own compiler: skip 1.31 (it miscompiles some AVX-512 code at `-O1`/`-O2`), avoid 1.26–1.29 on ARM (up to 30% slower), and from 1.31 cast int8/int16 to int32 before `reduce_add()`, which now returns the input type.

**Known build pains:**

- Unreal Build Accelerator on Linux can fail to generate `.ispc.generated.h` ([FORT-920749 / forums](https://forums.unrealengine.com/t/unreal-build-accelerator-fails-to-generate-ispc-headers-on-linux/2535786)) — turn UBA off for the whole build (there is no per-module switch): `-NoUBA` / `bAllowUBAExecutor=false` **[UE5.6+]**, `-NoUBALocal` / `bAllowUBALocalExecutor=false` **[UE5.5]**, or set `bCompileISPC=false` as a workaround.
- ccache ([#847](https://github.com/ccache/ccache/issues/847)) and FASTBuild ([#759](https://github.com/fastbuild/fastbuild/issues/759)) do not support `.ispc` — plan your build cache accordingly.
- Antivirus quarantining intermediates manifests as `'FVector3f' is not a member of 'ispc'`.
- **[UE5.8]** The Launcher build of 5.8.3 on macOS is reported to ship without `ThirdParty/Intel/ISPC/bin`, so every build regenerates the makefile ([forums](https://forums.unrealengine.com/t/ue-5-8-3-build-every-build-regenerates-its-makefile-invalidating-makefile-ispc-deleted-because-ubt-depends-on-an-ispc-compiler-the-installed-engine-does-not-ship/2840456)).

A minimal, working UE5 integration sample: [UnrealISPCIntegrationSample (GitHub)](https://github.com/sebastianploch/UnrealISPCIntegrationSample).

### Where UE Already Uses ISPC (and How to A/B Test It)

The engine ships roughly **50 ISPC-gated code paths**, each with its own CVar — which makes them free A/B tests on *your* content (in non-Shipping builds; Shipping compiles the defaults in). The names below are from UE 5.5: the pose-blending and audio toggles need **[UE5.1+]** (UE5.0 has one coarse `a.Runtime.ISPC`, UE4.27 has toggles for cloth but none for animation or audio), and the geometry-cache one needs **[UE5.5+]**. For cloth, the console command `p.ChaosCloth.Ispc 0|1` flips most kernels at once:

| Area | CVars (selection) | Source |
|---|---|---|
| Animation — pose blending | `a.BlendPoseAccumulate.ISPC`, `a.BlendPoseOverwrite.ISPC`, `a.BlendPosesPerBoneFilter.ISPC`, `a.AccumulateLocalSpaceAdditivePose.ISPC`, `a.LerpBoneTransforms.ISPC` | `AnimationRuntime.ispc`, `BonePose.ispc` |
| Animation — curves & pose conversion | `a.BlendCurves.ISPC`, `a.BonePose.ISPC`, `a.ConvertPoseToAdditive.ISPC`, `a.ConvertPoseToMeshRotation.ISPC`, `a.ConvertMeshRotationPoseToLocalSpace.ISPC` | |
| Animation — decompression (legacy codecs only) | `a.ConstantKeyLerp.ISPC`, `a.VariableKeyLerp.ISPC`, `a.PerTrackCompression.ISPC` | `AnimEncoding_*.ispc`. **[UE5.3+]** The default codec is ACL, which has no ISPC — on default settings these toggles change nothing |
| Skinning | `a.SkinnedAsset.ISPC` (`a.SkeletalMesh.ISPC` deprecated); `r.GPUSkin.CopyBones.ISPC` (default **false**) | `SkinnedAsset.ispc` **[UE5.1+]** (`SkeletalMeshComponent.ispc` before): local → component-space bone transforms; `GPUSkinVertexFactory.ispc`: bone upload |
| Chaos rigid & destruction | `p.Chaos.AABBTransform.ISPC`, `p.Chaos.TriangleMesh.ISPC`, `p.AggregateGeom.ISPC`; geometry collections: `p.Chaos.BoxCalcBounds.ISPC`, `r.GeometryCollectionSetDynamicData.ISPC` | `p.Chaos.Joint.ISPC` defaults to **false** — for joints Epic went with hand-written SIMD instead (`p.Chaos.Solver.Joint.UseSimd`, "up to 15%" in 5.5) |
| Chaos Cloth | 20 toggles in UE 5.5, all on by default and named after the kernel, **without** "Cloth" in the prefix: `p.Chaos.Spring.ISPC`, `p.Chaos.XPBDSpring.ISPC`, `p.Chaos.PerParticleCollision.ISPC`, … Same pattern for Bending, XPBDBending, AxialSpring, LongRange, Spherical, VelocityField, DampVelocity, SkinPhysicsMesh, CalculateBounds, PreSimulationTransforms, … CollisionSpring is **[UE5.5 and older]**, replaced by `p.Chaos.KinematicTriangleMeshCollisions.ISPC` and `p.Chaos.Planar.ISPC` **[UE5.6+]** | Batch-size CVars like `p.Chaos.PerParticleCollision.ISPC.ParallelBatchSize=128` reveal Epic's threading model: an ISPC kernel inside `ParallelFor` |
| Audio | `au.FloatArrayMath.ISPC`; `au.ConvertDeinterleave.ISPC` **[UE5.9+]** | 57 kernels (5.5) in `SignalProcessing/Private/FloatArrayMath.ispc`: ArraySum, Mean, Multiply, ComplexMultiply, MultiplyAddInPlace, LerpAddInPlace, Clamp, MinMaxNormalize, … |
| Geometry Cache | `r.GeometryCacheSceneProxy.ISPC` | `GeometryCacheSceneProxy.ispc`: interpolation of positions/tangents/colors/UVs/motion vectors |
| ML | `NNERuntimeBasicCpu.ispc` (ML Deformer, Learning Agents policies), `Learning.ispc` (Adam, CMA-ES, PSO, k-means, random sampling), `DetailPoseModelPoseSearch.ispc` **[UE5.6+]**, `AnimDatabase.ispc` **[UE5.8+]** | This is where Epic writes *new* ISPC today |
| Niagara | `fx.NiagaraVectorFieldUseIspc` — vector-field sampling only | The CPU particle VM (VectorVM) is **not** ISPC |

**What is *not* ISPC** (common myths): Nanite, Mass/MassCrowd, PCG, Recast navmesh, Lumen, Niagara's VectorVM. There is no umbrella `p.Chaos.ISPC` toggle, no `r.Nanite.ISPC`, and no `stat ISPC` — treat any source claiming otherwise with suspicion.

**The easiest A/B tests in the engine:** spawn 100 characters, run `stat anim`, then flip `a.BlendPoseAccumulate.ISPC 0/1` and compare. For audio, `stat audio` plus `au.FloatArrayMath.ISPC 0/1`. Same data, same frame, one variable.

### ISPC Use-Case Scenarios

Where ISPC actually pays off in a game, scenario by scenario. The recurring theme: **latency and ownership first, FLOPS last** — the GPU has more FLOPS than your CPU will ever have, but if gameplay needs the result *this frame*, a GPU round trip (dispatch + 1–3 frames of readback latency) disqualifies it.

**Animation.** Pose blending, additive conversion, curve blending, and animation decompression are dense, independent per-bone math over contiguous arrays — and the results feed IK, physics, and replicated state in the same frame, so the GPU is ruled out. Epic's measured gains in Fortnite (100 characters in Battle Royale): **pose blending ~2×, decompression 1.5–2×** depending on codec (UE4-era codecs — ACL, the default since 5.3, does not use ISPC) ([Intel ISPC in UE4 — GDC 2020](https://media.gdcvault.com/gdc2020/presentations/ISPC_in_Unreal_Engine_4-rous-jeff.pdf)). Epic's honest cost assessment from the same talk: existing systems need data rearranged, branching removed, random access eliminated — and you maintain duplicate ISPC + vanilla paths. **Motion matching is the open opportunity**: UE's Pose Search runs on the CPU (brute force, PCA KD-tree, or an experimental VP-tree) with a cost function already hand-vectorized 4-wide (`VectorRegister4Float`), and no public ISPC port exists. The closest engine code is the pose-distance kernel in `DetailPoseModelPoseSearch.ispc` **[UE5.6+]**. The kernel is a natural fit — an SoA feature database, `foreach` over poses, squared distance accumulated over features, `reduce_min` for the best cost:

```c
foreach (p = 0 ... numPoses)
{
    float d = 0;
    for (uniform int k = 0; k < K; ++k)
    {
        float t = feat[k][p] - q[k];
        d += t * t;
    }
    if (d < best) { best = d; bestIdx = p; }
}
uniform float b = reduce_min(best);  // recover index via reduce_equal / packed_store_active
```

**Rigid skinning.** Neighbouring vertices reference the same bone, so a per-lane transform load is a gather of mostly-identical data. `foreach_unique` over the bone indices in the gang loads each transform **once as uniform** — part of Epic's **+15–20%** on a character skin with rigid chains ("no cost compared to native intrinsics", GDC 2020). Pattern 2 below shows the code.

**Physics and cloth (Chaos).** Constraint solving, bounds computation, per-particle collision, velocity fields. Why CPU at all? Gameplay needs the result this frame; rollback/prediction needs CPU-resident state; fixed-timestep determinism is required; and dedicated servers have no GPU. Chaos, Unity Physics, Havok, and Box2D are all CPU engines for these reasons. Epic's cloth solver is the single biggest ISPC surface in the engine (20 toggles in the table above, 80+ kernels in UE 5.5).

**Audio DSP.** Audio has a hard real-time deadline: one Wwise audio frame is 1024 samples at 48 kHz = **21.333 ms**, and the guidance is to stay well under half of it ([Wwise CPU guidelines](https://blog.audiokinetic.com/wwise-cpu-optimizations-general-guidelines/)). A GPU round trip of 1–3 frames is an audible click — audio must stay on the CPU. Good ISPC targets: per-voice gain/mix/fades, resampling by voice, and biquad filters **laid out SoA across voices** (a single biquad has a loop-carried dependency along time and cannot vectorize — but 8 voices side by side can). Poor ISPC targets: FFT, convolution reverb, HRTF — there is no mature ISPC FFT library; Steam Audio uses IPP/PFFFT plus hand-written AVX for those. Rule of thumb: *ISPC for the shader-like part of audio (rays, per-voice math); libraries for the transforms.*

**Acoustic ray tracing.** Steam Audio's reflection simulator is a production open-source ISPC kernel worth reading: a gang of rays traced through Embree (`rtcIntersectV` — Embree's ISPC API traces a whole gang per call), energy accumulated into time bins with `atomic_add_local`, `foreach_tiled` over the image of ray directions ([embree_reflection_simulator.ispc](https://github.com/ValveSoftware/steam-audio/blob/master/core/src/core/embree_reflection_simulator.ispc)). Valve's published result: **4–6× during real-time simulation and baking** ([announcement](https://store.steampowered.com/news/app/596420/view/1589135317218082633)). The same "gang of rays in, histogram out" shape fits AI line-of-sight batches, decal projection, and light baking.

**Culling and stream compaction.** CPU visibility results feed draw submission in the same frame (a GPU occlusion query is at least one frame late — the classic HZB pop-in artifact). The prior art predates ISPC: Frostbite's *Culling the Battlefield* (GDC 2011) replaced tree traversal with linear arrays + SIMD — 15,000 spheres in **1.55 ms on 1 job, 0.52 ms on 4 jobs** on Xbox 360-era hardware ([slides](https://www.gamedevs.org/uploads/culling-the-battlefield-battlefield3.pdf)). Intel's ISPC deferred-shading example implements tile light culling with `packed_store_active` — the CPU equivalent of a GPU append buffer, no atomics needed (Pattern 1 below).

**Texture compression and streaming.** The most successful public ISPC codebases are texture encoders: [ISPCTextureCompressor](https://github.com/GameTechDev/ISPCTextureCompressor) (BC1 ~654 Mpix/s — fastest in [Aras Pranckevičius's 2020 survey](https://aras-p.info/blog/2020/12/08/Texture-Compression-in-2020/)) and [bc7e](https://github.com/BinomialLLC/bc7e) (BC7, 2–3× faster than ispc_texcomp at equal quality; open-sourcing enabled by Activision). Use them for cook-time encoding, runtime virtual-texture streaming, and user-generated content. Three caveats worth knowing:
  1. Both repos are now archived (2024 and 2026 respectively), and **UE 5.8 deprecates its ISPC fallback texture codecs in favor of Oodle Texture** — the engine has moved on.
  2. AVX2-tuned ISPC does not automatically translate to ARM: on an Apple M1 (4-wide NEON) ispc_texcomp ran ~1.5× slower single-threaded than an AVX2 laptop (~2× all-core, but the laptop also had twice the threads) ([Aras — M1 tests](https://aras-p.info/blog/2021/01/18/Texture-Compression-on-Apple-M1/)). Write for the *gang*, not for AVX2.
  3. In January 2026 [bc7f](https://richg42.blogspot.com/2026/01/bc7f-new-real-time-analytical-bc7.html) — a portable, non-SIMD analytical encoder — was reported by its author as significantly faster than bc7e.ispc Level 1. **ISPC does not rescue a bad algorithm**; a better algorithm beats a wider register.

**ML on the CPU.** Epic's newest ISPC lives here: `NNERuntimeBasicCpu.ispc` runs ML Deformer's neural morph models and Learning Agents policies. The NNE docs themselves explain why: GPU inference "will compete with the rendering pipeline for GPU resources", while the CPU runtime "is suited for use cases when there is no budget on the GPU" ([NNE overview](https://dev.epicgames.com/documentation/en-us/unreal-engine/neural-network-engine-overview-in-unreal-engine)). Small per-character/per-agent networks are far too small to amortize a GPU dispatch. Independent datapoint: the GeNN neural-simulation ISPC backend measured **3.05–3.1× on AVX2 and 9.49× on AVX-512** vs scalar for dense connectivity (~40% and ~60% of theoretical SIMD peak; sparse networks reached only 1.4× on AVX2) ([GeNN blog](https://genn-team.github.io/posts/developing-an-ispc-backend-for-genn-bridging-gpu-and-cpu-performance-for-neural-network-simulations.html)). Recent ISPC adds VNNI int8 `dot` targets and (1.30+) AMX tiles for exactly this workload.

**Procedural generation and data passes.** The official ISPC Perlin-noise example — permutation-table gather and all — runs **5.37× over scalar on one AVX core** ([ispc perf data](https://ispc.github.io/perf.html)). Noise fields, terrain masks, mip generation, mesh quantization, image passes, radix sort over draw keys: all good. Bad candidates: LZ decompression (every symbol depends on the previous one), hashing, string/JSON parsing, prefix sums within one gang. The rule: **a dependency across elements kills the gang — independence across elements is the whole contract.**

**Dedicated servers and headless sims.** Servers have no GPU, but still run physics, navmesh queries, hit registration, and steering for dozens of clients. ISPC makes that mandatory CPU path SIMD — including on ARM servers (Graviton) via the NEON targets. No public industry case study exists yet; treat this one as my thesis, not established practice.

### Advanced ISPC Patterns

Six patterns that show up in production ISPC code (Epic's engine kernels, Steam Audio, Intel's examples):

**Pattern 1 — Stream compaction with `packed_store_active`.** Building a compacted list of survivors (visible lights, hit indices, LOD buckets) without atomics — from Intel's [deferred shading example](https://github.com/ispc/ispc/tree/main/examples/cpu/deferred):

```c
uniform int32 tileNumLights = 0;
foreach (lightIndex = 0 ... numLights)
{
    bool inFrustum = /* plane tests */;
    if (any(inFrustum))              // skip the whole block when no lane hit
    {
        cif (inFrustum)              // coherent branch: real jump when the gang agrees
        {
            tileNumLights += packed_store_active(&tileLightIndices[tileNumLights], lightIndex);
        }
    }
}
```

`packed_store_active()` writes only the active lanes, contiguously, and returns how many — the CPU equivalent of an append buffer. The tempting alternative — `output[outIndex++]` inside varying control flow — is a race across lanes; don't.

**Pattern 2 — `foreach_unique` and `foreach_active`.** When lanes hold *mostly duplicate* indices (bone indices across neighbouring vertices), `foreach_unique` executes once per distinct value with that value as `uniform` — a uniform load instead of a gather (Epic's rigid-skinning trick, GDC 2020):

```c
foreach (v = 0 ... numVerts)
{
    int bone = boneIndex[v];              // varying
    foreach_unique (b in bone)            // once per distinct bone in the gang
    {
        uniform FTransform T = bones[b];  // uniform load, no gather
        outPos[v] = transform(T, inPos[v]);
    }
}
```

`foreach_active` iterates the active lanes serially — Epic uses it with a `uniform` accumulate for bounding boxes, because a lane that never met a valid box still holds a zero-initialised one, and a plain `reduce_min/max` would pull the result towards the origin.

**Pattern 3 — Coherence is the budget.** Effective SIMD width = gang width × fraction of active lanes; at 45% active lanes, AVX-512 behaves like 7 lanes and AVX2 like 3.6. Remedies:
- `foreach_tiled` maps the gang onto compact 2D tiles instead of a row — neighbouring lanes share cache lines and branch decisions. Worth **+20%** on the official ISPC ray tracer example from one keyword.
- `cif`/`cwhile`/`cfor` test `all()`/`any()` before branching — they pay when lanes usually agree and *hurt* on incoherent data. Measure.
- Fix divergence *outside* the kernel: sort or bucket by type/material/LOD in C++, then call the kernel per homogeneous batch. A varying `switch` or varying function pointer serializes over every distinct value — 8 materials in a gang means 8 sequential passes.
- Use `select()` for small branch bodies; hoist cheap work out of branches.

**Pattern 4 — Atomics and two-phase reductions.** Keep a varying accumulator in the loop and reduce **once** at the end (Pattern in `DotProduct` above). For histograms and shared bins, `atomic_add_local` handles lane collisions inside the gang and `atomic_add_global` works across tasks (Steam Audio accumulates its energy field this way) — both far slower than a reduction, so reserve them for genuinely shared outputs.

**Pattern 5 — The C++ bridge.** Export ABI rules that save hours of debugging:

| Rule | Detail |
|---|---|
| `export` parameters must be `uniform` | Exception: `varying T * uniform` pointers (`void*` in a multi-target header — the UE case on desktop x64 — and `float (*)[8]`-style in a single-target one) |
| Never pass NULL | The compiler may read the first element speculatively |
| Pointers must not alias | `f(x, x)` is undefined behavior |
| `bool` in memory is 1 byte with value 1 | Changed in ISPC 1.23 — Unity's ASTC encoder hit exactly this (0/255 vs 0/1) |
| Struct layout must match bit-for-bit | Fixed-width types, mind padding, `static_assert(sizeof)` on both sides |
| No exceptions, no C++ types | Out-pointers or result structs; error codes |
| Linkage | Everything lands in `namespace ispc`; declare C functions you call *from* ISPC as `extern "C"` |

When a lane needs to call back into scalar C++ (Steam Audio's per-lane directivity callback; Epic's scene queries), serialize just the callback with `extract`/`insert` over `programCount` and keep the rest of the kernel vectorized.

**Pattern 6 — Tasks: the Epic way vs the `launch` way.** ISPC has built-in task parallelism (`task` functions, `launch[N]`, `sync`) — but it requires you to link a task runtime implementing `ISPCLaunch`/`ISPCAlloc`/`ISPCSync` (the reference `tasksys.cpp` ships in the ISPC examples). **Epic doesn't use `launch` at all**: engine kernels are plain `export` functions called per-batch from `ParallelFor` in C++ — that's what all the `p.Chaos.*.ISPC.ParallelBatchSize` CVars configure. In UE, do it Epic's way: it's simpler to debug and shows up cleanly in Unreal Insights. If you do use `launch`, map the three hooks onto `ParallelFor`/TaskGraph.

**Hybrid dispatch:** below a size threshold the call overhead beats the SIMD gain. A reasonable heuristic is N ≥ ~10 × `programCount` (≥ 80 elements on AVX2) — below that, run the scalar path:

```cpp
if (Count < Threshold) { UpdateScalar(Data, Count); }
else                   { ispc::Update(Data, Count); }
```

### CPU vs ISPC vs GPU — Decision Matrix

The 2026 hardware reality on Steam ([Hardware Survey](https://store.steampowered.com/hwsurvey/), Aug 2026): **AVX2 in 95.4%** of machines, AVX-512 in 23.9%, median 8 physical cores — and in GPU-bound games most of those cores sit idle. Meanwhile AVX-512 on Zen 5 delivered **+56% at effectively zero extra power** in Phoronix's 90-benchmark geomean ([review](https://www.phoronix.com/review/amd-zen5-avx-512-9950x)). There is real headroom on the CPU you already require in your min spec.

**Latency decides, not FLOPS.** A GPU kernel launch costs ~5 µs on a discrete GPU and up to ~90 µs on some integrated/Arc parts, and *reading the result back* costs 1–3 frames (Unity's `AsyncGPUReadback` "adds a few frames of latency"; UE's render thread runs "a frame or two behind the game thread"; Niagara GPU collisions are a frame behind). An ISPC call costs ~0.01–0.05 µs. For once-per-frame gameplay work under ~10⁵–10⁶ elements, the CPU has finished before the GPU dispatch even starts. And in a GPU-bound game the GPU is the *contended* resource — every ms moved off it shortens the frame.

| Question | If yes → |
|---|---|
| Is the consumer of the result the GPU (raster, post-processing, screen-space)? | GPU compute — never read back what the GPU consumes |
| Does gameplay, audio, or netcode need the result *this frame*? | CPU; ISPC if N ≥ ~10³ and the data can be SoA |
| Dedicated server, headless, or mobile without thermal headroom? | CPU; ISPC |
| N > ~10⁶ uniform elements and 1–3 frames of latency is fine? | GPU |
| Pointer chasing, AoS you can't change, N < ~100, strings? | Scalar C++ |
| Does the compiler already auto-vectorize it? (check `clang -Rpass=loop-vectorize` / MSVC `/Qvec-report:2`) | Leave it — ISPC is for the loops that *don't*: early exits, indirect indexing, function calls, multi-target dispatch |
| Is the frame GPU-bound at target resolution? | Move work *off* the GPU — the median 8 cores are idle |

On that auto-vectorization point: a 2025 study across the TSVC2 loop suite found GCC vectorizes ~54%, ICX ~50%, and Clang ~46% of loops on x86 ([arXiv 2502.11906](https://arxiv.org/abs/2502.11906)). ISPC exists for the other half.

**Where NOT to use ISPC:** pointer-heavy structures; N below ~10× gang width; long divergent branches; strings/parsing/scripting; loop-carried dependencies (`data[i] += data[i-1]`); work that is already fine on the GPU. And remember Amdahl: 20% scalar setup caps an 8-wide gang at 3.3× no matter how good the kernel is.

### Determinism, Profiling, and Gotchas

**Determinism is a design decision you make before the first kernel, not a flag you add before ship.** Three separate sources make ISPC output drift:

1. **FMA contraction** changes results vs scalar C++, and all engine `.ispc` files build with the same settings — you cannot opt out per file ([ispc issue #2141](https://github.com/ispc/ispc/issues/2141), filed by Intel for Unreal, still open). **[UE5.9+]** UBT passes `--opt=disable-fma` for Editor and Program targets but not for Game, Client or Server, so the same kernel can return different bits in the editor or cooker and in the packaged game — record golden outputs from the target you ship.
2. **Multi-target dispatch** means different machines run different code: different FMA availability, gang width, and `reduce_add` summation order → different bits per CPU.
3. **`rcp()`/`rsqrt()`** map to approximation instructions whose results differ between Intel and AMD ([O'Callahan](https://robert.ocallahan.org/2021/09/emulating-amd-rsqrtss-etc-on-intel.html)) — and compiler upgrades change math results too (1.24 unified `round()`, 1.31 changed `asin/acos/atan/log`), so a UE upgrade that changes the bundled ISPC is a numeric change (compare `ispc --version` before and after).

Recipes: for lockstep multiplayer, compile the deterministic kernels with `--opt=disable-fma`, `--math-lib=system`, no fast-math, no `rcp`/`rsqrt`, and pin one target (bc7e's README gives the short version for Intel/AMD determinism: SSE targets only, no fast-math, no `rcp`/`rsqrt`); pin the compiler version per shipped title; keep golden-output tests in CI. Or split the problem: fixed-point/scalar for the simulation core, ISPC for everything allowed to drift (render prep, audio, cosmetics). Background: [Gaffer On Games — Floating Point Determinism](https://gafferongames.com/post/floating_point_determinism/), [Box2D v3 determinism](https://box2d.org/posts/2024/08/determinism/).

**Is it even running, and is it actually vectorized?**

- `print("programCount = %\n", programCount);` — prints 8 on AVX2, 4 on SSE4/NEON.
- Look for per-ISA object files (`*_avx2.obj`) in `Intermediate/Build`.
- `--emit-asm` (or [ispc.godbolt.org](https://ispc.godbolt.org/)) and grep for `vgatherdps` — a single innocent-looking pointer deref can hide a very expensive gather.
- `--instrument` makes the compiler report active-lane masks per function/branch (in the official `aobench_instrumented` example one function drops to 45% active lanes while the others stay above 95% — that's your divergence number). Cheaper alternative: `popcnt(lanemask())` counters.
- Wrap the scalar and ISPC paths in the same Unreal Insights scopes (`TRACE_CPUPROFILER_EVENT_SCOPE`, `-trace=cpu`; `SCOPE_CYCLE_COUNTER` needs `-statnamedevents` too) and compare on identical data.
- Correctness: keep the scalar reference and diff against it with a tolerance of 1e-5…1e-3 (FMA!), fuzz with a fixed seed, and test NaN/Inf/−0/denormal inputs. Masked-off lanes can still raise floating-point exceptions — guard divides with `select`.

**Top 10 gotchas:**

| # | Trap | Fix |
|---|---|---|
| 1 | `varying` is the default | Write `uniform` on every scalar, especially loop counters and constants |
| 2 | A varying index = gather; AVX2 has no scatter at all | SoA layout; `foreach_unique`; `aos_to_soa3/4` |
| 3 | `--addressing=64` roughly doubles addressing cost | Stay 32-bit unless one kernel really touches > 4 GB |
| 4 | int8/int16 arithmetic is slower than int32 | Compute in int32, store narrow |
| 5 | Integer division/modulo have no SIMD instruction | Avoid; precompute reciprocals; shift for powers of two |
| 6 | `new`/`delete` in ISPC allocate per lane | Prefer caller-owned buffers or `alloca()`; never mix with C++ `free` |
| 7 | NULL or aliasing pointers into an `export` function | Undefined behavior — pass real, distinct buffers |
| 8 | A varying function pointer runs the gang once per distinct target; recursion runs as deep as the deepest lane | Bucket by type in C++; use tables; flatten recursion |
| 9 | UBA on Linux drops generated headers; ccache/FASTBuild ignore `.ispc` | Turn UBA off for the whole build on Linux (`-NoUBA` **[UE5.6+]**, `-NoUBALocal` **[UE5.5]**); plan the build cache |
| 10 | `--opt=fast-masked-vload` may read past the end of a buffer | Pad allocations by one gang width |

Two hard-won porting rules to close with (they echo [Rich Geldreich's notes](http://richg42.blogspot.com/2018/04/a-few-intels-spmd-compiler-ispc-cc.html) and my own experience): a first port lands around 2×, and the rest comes from data layout, not from more keywords; and prefer `select`/min/max over `if`, float over int, int32 over int8/int64 — early-outs that help scalar code can *hurt* a gang.

---

## Bibliography and Further Reading

### Talks (Unreal Fest, GDC)

- [Optimizing the Game Thread — Unreal Fest 2024 (Jake Simpson)](https://www.youtube.com/watch?v=KxREK-DYu70)
- [Nanite for Artists — GDC 2024](https://www.youtube.com/watch?v=eoxYceDfKEM)
- [An Artist's Guide to Nanite Tessellation — Unreal Fest 2024](https://www.youtube.com/watch?v=6igUsOp8FdA)
- [The Future of Nanite Foliage — Unreal Fest Stockholm 2025](https://www.youtube.com/watch?v=aZr-mWAzoTg)
- [TSR/Nanite/Lumen/VSM Insights — Unreal Fest Gold Coast 2024](https://www.youtube.com/watch?v=szgnZx2b0Zg)
- [Scaling for Quality and Performance — Unreal Fest Bali 2025](https://www.youtube.com/watch?v=Q1whHlGJB_o)
- [Lumen with Immortalis — Arm/Epic Unreal Fest 2023](https://www.slideshare.net/slideshow/unreal-fest-2023-lumen-with-immortalis/266167635)
- [Culling & Occlusion in Unreal (2025)](https://www.youtube.com/watch?v=wOdpF4WMckE)
- [How to Start Your Project at 60 FPS and Keep It There — Unreal Fest Chicago 2026](https://dev.epicgames.com/community/learning/tutorials/mXm61/unreal-engine-how-to-start-your-project-at-60-fps-and-keep-it-there-unreal-fest-chicago-2026)
- [Systemic Shader Reduction: How We Cut Fortnite's Shaders by 68% — Unreal Fest Chicago 2026](https://dev.epicgames.com/community/learning/tutorials/p4YLG/unreal-engine-systemic-shader-reduction-how-we-cut-fortnite-s-shaders-by-68-unreal-fest-chicago-2026)
- [Breaking Performance Barriers: Lessons from Optimizing Chaos — Unreal Fest Chicago 2026](https://dev.epicgames.com/community/learning/tutorials/7xOd9/unreal-engine-breaking-performance-barriers-lessons-from-optimizing-chaos-unreal-fest-chicago-2026)
- [UI Performance & Invalidation Debugging — Unreal Fest Chicago 2026](https://dev.epicgames.com/community/learning/tutorials/OPxZ8/unreal-engine-ui-performance-invalidation-debugging-unreal-fest-chicago-2026)
- [Lessons Learned from Building a Very Large Open World Game in UE5 — Unreal Fest Chicago 2026](https://dev.epicgames.com/community/learning/tutorials/bLEZ0/unreal-engine-lessons-learned-from-building-a-very-large-open-world-game-in-ue5-unreal-fest-chicago-2026)

### Blogs and Articles

**Tom Looman:**
- [Tom Looman — UE5.8 Performance Highlights](https://tomlooman.com/unreal-engine-5-8-performance-highlights/)
- [Tom Looman — UE5.7 Performance Highlights](https://tomlooman.com/unreal-engine-5-7-performance-highlights/)
- [Tom Looman — UE5.6 Performance Highlights](https://tomlooman.com/unreal-engine-5-6-performance-highlights/)
- [Tom Looman — UE5.5 Performance Highlights](https://tomlooman.com/unreal-engine-5-5-performance-highlights/)
- [Tom Looman — Adding Counters and Traces](https://tomlooman.com/unreal-engine-profiling-stat-commands/)
- [Tom Looman — Asset Manager and Async Loading](https://tomlooman.com/unreal-engine-asset-manager-async-loading/)
- [Tom Looman — Optimization Talk](https://tomlooman.com/unreal-engine-optimization-talk/)

**Ben Cloward:**
- [Ben Cloward — HLSL Tutorial (YouTube)](https://www.youtube.com/watch?v=qaNPY4alhQs)

**William Faucher:**
- [William Faucher YouTube Channel](https://www.youtube.com/@WilliamFaucher) — Lumen, lighting, cinematic rendering

**Alex Forsythe:**
- [Alex Forsythe — Blueprints vs C++](http://awforsythe.com/unreal/blueprints_vs_cpp/)
- [Alex Forsythe YouTube Channel](https://www.youtube.com/@AlexForsythe)

**StraySpark:**
- [StraySpark — World Partition Deep Dive](https://www.strayspark.studio/blog/ue5-world-partition-deep-dive-streaming-hlod)
- [StraySpark — VSM Optimization for Open Worlds](https://www.strayspark.studio/blog/virtual-shadow-map-optimization-open-worlds-ue5-7)
- [StraySpark — Lumen 60fps Guide](https://www.strayspark.studio/blog/ue5-lumen-optimization-60fps)
- [StraySpark — Nanite Foliage Guide](https://www.strayspark.studio/blog/nanite-foliage-ue5-complete-guide)

**Intel:**
- [Intel — UE5 Optimization Guide Chapter 2](https://www.intel.com/content/www/us/en/developer/articles/technical/unreal-engine-optimization-chapter-2.html)
- [Intel — UE5 Profiling Fundamentals](https://www.intel.com/content/www/us/en/developer/articles/technical/unreal-engine-optimization-profiling-fundamentals.html)

**AMD GPUOpen:**
- [AMD GPUOpen — Unreal Engine Performance Guide](https://gpuopen.com/learn/unreal-engine-performance-guide/)

**NVIDIA:**
- [NVIDIA — UE5.4 Raytracing Guide (PDF)](https://dlss.download.nvidia.com/uebinarypackages/Documentation/UE5+Raytracing+Guideline+v5.4.pdf)

**Other Technical References:**
- [Intax — Blueprint VM Performance Guide](https://intaxwashere.github.io/blueprint-performance/)
- [George Prosser — Optimizing TWeakObjectPtr (archived)](https://web.archive.org/web/20260606044449/https://prosser.io/optimizing-tweakobjectptr-usage/)
- [xbloom.io — World Partition Internals](https://xbloom.io/2025/10/24/unreals-world-partition-internals/)
- [Chris McCole — Culling in UE4/UE5](https://www.chrismccole.com/blog/culling-in-ue4ue5)
- [Matt Gibson — Unreal Replication Settings](https://www.mattgibson.dev/blog/unreal-replication-settings)
- [Kieran Newland — Replication Graph Tutorial (archived)](https://web.archive.org/web/20260905143315/https://www.kierannewland.co.uk/replication-graph-how-to-reduce-network-bandwidth-in-unreal/)
- [ikrima.dev — Fast TArray Replication](https://ikrima.dev/ue4guide/networking/network-replication/fast-tarray-replication/)
- [rick.me.uk — C++ Profiling in Unreal Engine 5](https://www.rick.me.uk/posts/2024/12/cpp-profiling-in-unreal-engine-5/)
- [kantandev.com — UE4 Includes, PCH, and IWYU (archived)](https://web.archive.org/web/20230206193348/http://kantandev.com/articles/ue4-includes-precompiled-headers-and-iwyu-include-what-you-use)
- [unrealcommunity.wiki — Memory Management](https://unrealcommunity.wiki/memory-management-6rlf3v4i)
- [unrealcommunity.wiki — Hot Reload and Live Coding](https://unrealcommunity.wiki/live-compiling-in-unreal-projects-tp14jcgs)
- [unrealcommunity.wiki — Profiling with Unreal Insights](https://unrealcommunity.wiki/profiling-with-unreal-insights-ilad24y4)
- [Simplygon — HLOD Builder for World Partition](https://www.simplygon.com/blog/54162a3d-390c-47f0-bb55-6fed2f626bd8)
- [Robert Lewicki — Lambda Weak Pointer Captures](https://unreal.robertlewicki.games/p/daily-unreal-column-50-capture-weak)
- [voithos.io — Fancier Ticking in Unreal](https://voithos.io/articles/fancier-ticking-in-unreal/)
- [Tech-Artists.Org — Draw Call Optimization in UE5](https://www.tech-artists.org/t/draw-call-optimization-in-ue5/18217)
- [Kokku Games — Blueprint Diff with Git](https://kokkugames.com/tutorial-stop-guessing-what-changed-in-your-blueprintsgit-blueprint-diff-inside-unreal-engine/)
- [Rév O'Conner — Texture Compression and BCn (archived)](https://web.archive.org/web/20260118132839/https://www.revoconner.com/post/texture-compression-for-unreal-engine-bcn-and-texture-packing)
- [TechArtHub — Texture Streaming Pool](https://techarthub.com/fixing-texture-streaming-pool-over-budget-in-unreal/)
- [Froyok — Render Target Performance Analysis](https://www.froyok.fr/blog/2020-06-render-target-performances/)
- [KitBash3D — Level Instances and Packed Level Actors](https://help.kitbash3d.com/en/articles/12038349-a-quick-guide-packed-level-actors-level-instancing-in-unreal-engine-with-kitbash3d)
- [Gameplay Timers (Unreal Engine Documentation)](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-timers-in-unreal-engine)
- [CBgameDev — UE4/UE5 Optimising Tick Rate](https://www.cbgamedev.com/blog/quick-dev-tip-74-ue4-ue5-optimising-tick-rate)
- [Brushify — RVT Bootcamp (YouTube)](https://www.youtube.com/watch?v=0-xXIMjlmqE)
- [Georgy's Tech Blog — How to Use Mutex in UE](https://georgy.dev/posts/mutex/)
- [Coconut Lizard — Strings and Other Things](https://www.coconutlizard.co.uk/blog/strings-and-other-things/)
- [Daanmeysman ArtStation — Quad Overdraw and Triangles](https://daanmeysman.artstation.com/blog/7goy/keeping-your-games-optimized-part-1-triangles)
- [MoreVFX Academy — Niagara Optimization Guide](https://morevfxacademy.com/complete-guide-to-niagara-vfx-optimization-in-unreal-engine/)

### Official Documentation (dev.epicgames.com)

- [Unreal Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-insights-in-unreal-engine)
- [Memory Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/memory-insights-in-unreal-engine)
- [Networking Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-insights-in-unreal-engine)
- [Visibility and Occlusion Culling](https://dev.epicgames.com/documentation/unreal-engine/visibility-and-occlusion-culling-in-unreal-engine)
- [Tasks System in Unreal Engine](https://dev.epicgames.com/documentation/unreal-engine/tasks-systems-in-unreal-engine)
- [Developer Guide to Tracing](https://dev.epicgames.com/documentation/en-us/unreal-engine/developer-guide-to-tracing-in-unreal-engine)
- [Getting Started with Editor Utility Blueprints](https://dev.epicgames.com/community/learning/tutorials/owYv/unreal-engine-getting-started-with-editor-utility-blueprints)

### YouTube Channels

- [Ben Cloward](https://www.youtube.com/@BenCloward) — materials, HLSL, shader development
- [William Faucher](https://www.youtube.com/@WilliamFaucher) — Lumen, lighting, cinematic rendering
- [Tom Looman](https://www.youtube.com/@TomLooman) — C++, AI, gameplay systems in UE5
- [Alex Forsythe](https://www.youtube.com/@AlexForsythe) — Blueprint vs C++, architecture

### Repositories and Community References

- [Unreal Engine source (GitHub)](https://github.com/UnrealEngine/UnrealEngine) — **[UE5.9+]** public, readable without a linked Epic account; older versions stay in the gated `EpicGames/UnrealEngine` repository
- [Awesome Unreal (GitHub)](https://github.com/insthync/awesome-unreal) — curated list of UE resources
- [unrealcommunity.wiki](https://unrealcommunity.wiki) — community-maintained wiki with deep dives
- [Epic Developer Community](https://dev.epicgames.com/community/) — official tutorials and Knowledge Base
- [r/unrealengine](https://www.reddit.com/r/unrealengine/) — community Q&A and real-world experience sharing

### Epic Forums and Knowledge Base

- [Epic Forums — Garbage Collector Internals](https://forums.unrealengine.com/t/knowledge-base-garbage-collector-internals/501800)
- [Epic Forums — Why Use TObjectPtr?](https://forums.unrealengine.com/t/why-should-i-replace-raw-pointers-with-tobjectptr/232781)
- [Epic Forums — Blueprint Nativization Removed](https://forums.unrealengine.com/t/why-was-blueprint-nativization-removed-no-code-preaching/232490)
- [Epic Forums — Nanite VRAM Fallback Thread](https://forums.unrealengine.com/t/nanite-fallback-mesh-buffers-vram-residence/2563974)
- [Epic Forums — When to Use Level Instance/PLA/ISM/HISM](https://forums.unrealengine.com/t/when-to-use-level-instance-packed-level-actor-or-ism-hism-in-ue5/2681508)
- [Epic Forums — Iris Bandwidth Control (UE5.5)](https://forums.unrealengine.com/t/how-is-server-to-client-bandwidth-controlled-in-iris-in-ue-5-5/2675046)
- [Epic Forums — Shader Permutations Knowledge Base](https://forums.unrealengine.com/t/knowledge-base-understanding-shader-permutations/264928)
- [Epic Forums — OFPA Best Practices](https://forums.unrealengine.com/t/tips-and-best-practices-for-one-file-per-actor/837886)
- [Epic Forums — Lumen Surface Cache Scale](https://forums.unrealengine.com/t/lumen-surface-cache-scale-woes/2669365)

### ISPC

- [ISPC home](https://ispc.github.io/) — [User's Guide](https://ispc.github.io/ispc.html), [Performance Guide](https://ispc.github.io/perfguide.html), [official performance data](https://ispc.github.io/perf.html)
- [ISPC releases and release notes](https://github.com/ispc/ispc/releases)
- [ISPC CPU examples (deferred shading, noise, sort, ray tracer, aobench)](https://github.com/ispc/ispc/tree/main/examples/cpu)
- [ISPC Compiler Explorer](https://ispc.godbolt.org/)
- [Intel — ISPC in Unreal Engine 4 (GDC 2020, PDF)](https://media.gdcvault.com/gdc2020/presentations/ISPC_in_Unreal_Engine_4-rous-jeff.pdf)
- [Intel — Unreal Engine's Chaos physics with ISPC (PDF)](https://www.intel.com/content/dam/develop/external/us/en/documents/unreal-engines-new-chaos-physics-system-screams-with-in-depth-intel-cpu-optimizations.pdf)
- [Intel — SIMD Made Easy with Intel ISPC (PDF)](https://www.intel.com/content/dam/develop/external/us/en/documents/simd-made-easy-with-intel-ispc.pdf)
- [Grzegorz Wątroba — ISPC: the shaders of CPU (Pixelant Games)](https://pixelantgames.com/blog/ispc-the-shaders-of-cpu/)
- [Matt Pharr — The story of ispc](https://pharr.org/matt/blog/2018/04/18/ispc-origins) and the [original ispc paper (PDF)](https://pharr.org/matt/assets/ispc.pdf)
- [Rich Geldreich — Notes on Intel's ISPC](http://richg42.blogspot.com/2018/04/a-few-intels-spmd-compiler-ispc-cc.html)
- [Steam Audio — Embree reflection simulator kernel (production ISPC)](https://github.com/ValveSoftware/steam-audio/blob/master/core/src/core/embree_reflection_simulator.ispc)
- [bc7e — ISPC BC7 encoder](https://github.com/BinomialLLC/bc7e) and [ISPCTextureCompressor](https://github.com/GameTechDev/ISPCTextureCompressor)
- [Aras Pranckevičius — Texture Compression in 2020](https://aras-p.info/blog/2020/12/08/Texture-Compression-in-2020/) and [on Apple M1](https://aras-p.info/blog/2021/01/18/Texture-Compression-on-Apple-M1/)
- [UnrealISPCIntegrationSample — minimal UE5 integration](https://github.com/sebastianploch/UnrealISPCIntegrationSample)
- [JetBrains Rider — ISPC language support](https://www.jetbrains.com/help/rider/Unreal_Engine__ISPC.html)
