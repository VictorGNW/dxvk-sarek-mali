# DXVK-Sarek-Mali

**A mobile-focused fork of DXVK-Sarek, optimized for ARM Mali GPUs on Android, with Winlator as the primary deployment target.**

[![Build Winlator WCP](https://github.com/VictorGNW/dxvk-sarek-mali/actions/workflows/build-wcp.yml/badge.svg)](https://github.com/VictorGNW/dxvk-sarek-mali/actions/workflows/build-wcp.yml)

[Releases](https://github.com/VictorGNW/dxvk-sarek-mali/releases) · [Development builds](https://github.com/VictorGNW/dxvk-sarek-mali/actions/workflows/build-wcp.yml) · [Report an issue](https://github.com/VictorGNW/dxvk-sarek-mali/issues)

## Project goals

DXVK translates Direct3D calls into Vulkan. Desktop-oriented rendering patterns can incur unnecessary memory traffic, synchronization overhead and render-pass interruptions on mobile tile-based GPUs. This fork aims to address those costs while preserving Direct3D semantics and the broad Vulkan compatibility inherited from Sarek.

The main objectives are higher sustained performance, smoother frame times, lower RAM consumption, reduced memory bandwidth and power consumption, and better rendering correctness and stability on Mali.

> [!IMPORTANT]
> Early development. The current base is DXVK-Sarek 1.14.1. WCP build automation has been added; Mali-specific performance improvements listed below are planned, not benchmarked or implemented by this README. No FPS uplift is claimed.

## Target platforms

| Category | Target |
|---|---|
| Primary platform | Android / Winlator |
| Minimum GPU target | Mali-G57 (Valhall) |
| Additional GPU families | Newer Mali Valhall and Arm GPU generations |
| Reference device | Motorola Edge 60, Dimensity 7300, Mali-G615 MC2 |
| Reference driver | Arm proprietary r44 series |
| Additional driver | Mesa PanVK, where supported |
| Vulkan | 1.1 compatibility target; optional newer features when available |
| CPU translation | Box64 / FEX environments |
| Windows binaries | x86 and x86-64 |

These are development targets, not a verified compatibility matrix. Individual games may require Vulkan features unavailable on a particular driver. Adreno, Xclipse and desktop behavior should not regress as a result of Mali-specific changes.

## Optimization roadmap

See the [Mali optimization engineering plan](docs/mali/optimization-plan.md) for the detailed hardware/software backlog, code areas, compatibility gates and validation protocol.

| Area | Planned work |
|---|---|
| Diagnostics | Measure frame times, render-pass interruptions, submissions, allocations and synchronization stalls |
| Tile-based rendering | Reduce avoidable render-pass breaks; preserve tile-local work where Vulkan and D3D semantics permit |
| Attachment operations | Optimize load/store, clears, transient resources and resolves when resource lifetime and usage allow |
| Synchronization | Identify redundant barriers and waits; preserve all required execution and memory dependencies |
| Bandwidth | Reduce unnecessary copies, resolves, layout transitions and attachment round trips |
| Transaction Elimination | Preserve compatible image layouts and avoid unnecessary invalidation on supporting Arm drivers |
| Memory | Review staging buffers, allocation churn, cache budgets and resource lifetime on unified-memory devices |
| Textures | Evaluate BCn-to-ASTC integration or interoperability with external Vulkan layers, with correct format and quality handling |
| Shaders | Investigate register pressure, precision, pipeline variants and compilation overhead without changing required numerical semantics |
| CPU and power | Reduce submission overhead, busy-waiting and shader compiler contention under ARM translation |
| Compatibility | Add capability-based fallbacks and targeted driver workarounds; avoid requiring Vulkan 1.2/1.3 globally |

Mali already performs tile-based rendering in hardware. The goal is to supply Vulkan workloads that allow the driver to use that architecture efficiently, not to implement a new tile renderer in DXVK. Hardware compression and tile scheduling remain driver-controlled.

### Development principles

- Measure before optimizing; compare against an unmodified Sarek baseline with identical game settings.
- Keep experimental changes individually reversible and gate device-specific behavior by driver, feature support or explicit configuration.
- Preserve resource hazards, ordering, format semantics and visual correctness. Never remove synchronization solely to improve benchmark numbers.
- Prefer universal improvements where safe; preserve existing non-Mali paths.
- Treat Vulkan validation and missing-extension fallbacks as correctness checks, not evidence of performance gains.

## Download and install (Winlator)

This project provides a workflow for generating WCP packages for Winlator variants that support importing DXVK content.

1. Open [Releases](https://github.com/VictorGNW/dxvk-sarek-mali/releases) for tagged packages, or [GitHub Actions](https://github.com/VictorGNW/dxvk-sarek-mali/actions/workflows/build-wcp.yml) for development builds.
2. For an Actions build, download the `winlator-wcp` artifact and extract its outer ZIP archive.
3. Import the resulting `.wcp` file using the DXVK content installer in your Winlator variant.
4. Select the installed DXVK version in your container settings.

The exact menu names and WCP support depend on the Winlator variant. Installation and runtime compatibility have not yet been validated on the reference device.

### Automated builds

The `Build Winlator WCP` workflow builds both architectures using the upstream Makefile, generates `profile.json`, checks PE architecture, verifies archive integrity and produces a SHA-256 checksum. Pushes to main and manual runs generate artifacts; tags matching `v*` also trigger prerelease publication.

The original Sarek workflows remain available. The WCP format follows the conventions documented by [Winlator-WCP-Toolkit](https://github.com/Nick088Official/Winlator-WCP-Toolkit).

## Build from source

Requirements: GNU Make 4.3+, Meson, Ninja, MinGW-w64 with POSIX threading, glslang and Git. See the upstream Sarek documentation for additional requirements.

```sh
git clone --recurse-submodules https://github.com/VictorGNW/dxvk-sarek-mali.git
cd dxvk-sarek-mali
make
```

| Command | Output |
|---|---|
| `make` | Both DLL architectures |
| `make x64` | `build/x64/` |
| `make x32` | `build/x32/` |
| `make dist` | Distribution tree |
| `make release` | Standard tar.gz release |
| `make clean` | Remove build output |

Use the GitHub Actions workflow for WCP packaging.

## Testing and reporting issues

Mali performance and graphical reports are welcome in this fork. Include:

- Device, SoC, GPU, Vulkan version and driver version.
- Winlator variant/version, Wine and CPU translator versions, DXVK commit or WCP version.
- Game, Direct3D version, resolution and graphics settings.
- Reproduction steps, screenshots of rendering issues and DXVK logs at the default info level.
- Where possible, comparable baseline and experimental FPS, frame-time percentiles, memory use and sustained performance after warm-up.

Useful inherited settings:

```sh
DXVK_HUD=devinfo,fps,frametimes,drawcalls,submissions,memory,compiler
DXVK_LOG_LEVEL=info
```

The `drawcalls` HUD shows averages per present over its sampling window. Render passes include internal work including copies, resolves and mip generation. The line below reports why active drawing passes ended, as totals for the sampling window. FB means framebuffer changes, Copy includes transfers and resolves, CS means compute, and Submit means command list completion. Descriptor updates count Vulkan update calls. Staged upload bytes cover backend staging copies and exclude direct-mapped writes and staging done by the D3D frontends.

For visual regressions, compare with `dxvk.shaderCompilationMethod = none` in dxvk.conf. Async compilation modes can introduce temporary rendering inaccuracies. `DXVK_SAREK_STRICT=1` is an optional diagnostic for missing Vulkan extensions, not a recommended gameplay setting. GPU memory counters are not equivalent to total Android process RAM usage.

## Upstream and credits

This is an independent fork of [DXVK-Sarek](https://github.com/pythonlover02/DXVK-Sarek), based on [DXVK](https://github.com/doitsujin/dxvk) by Philip Rebohle and contributors. Full credit belongs to the original authors and all upstream contributors, including those responsible for Sarek's mobile compatibility fixes.

For inherited configuration options, shader compilation modes, degraded features, troubleshooting and general Wine installation, consult the [upstream Sarek README](https://github.com/pythonlover02/DXVK-Sarek#readme).

This project is not affiliated with Arm, Winlator, or the upstream DXVK maintainers. See [LICENSE](LICENSE) for licensing terms.
