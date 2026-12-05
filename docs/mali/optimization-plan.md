# Mali optimization engineering plan

Status: implementation is in progress. Device benchmarks are pending. Baseline: DXVK-Sarek 1.14.1; Android/Winlator; Mali-G57 and newer; reference G615 MC2, Arm r44. Preserve Vulkan 1.1 baseline and non-Mali behavior. Paths below were checked against the repository tree; specific function-level changes require inspection before implementation.

## 1. Hardware model and limits

Valhall GPUs bin geometry before fragment shading and use on-chip tile storage. External LPDDR traffic competes with CPU and other clients, costs energy, and can dominate sustained performance. Render-pass splits, attachment reloads, large MRT footprints, excessive samples and copies can defeat tile-local reuse. Shader register pressure can reduce occupancy; texture, arithmetic, varying and load/store bottlenecks need independent measurement. Cache and tile sizes, compression eligibility and throughput vary by GPU/driver: never hardcode assumed capacities or scale desktop VRAM budgets directly to UMA. G57/G77, G68/G78, G610/G615/G710/G715 and newer designs must be capability tested individually. Newer GPUs can have different fragment scheduling behavior. AFBC, physical tile scheduling, cache replacement and transaction hash generation are driver/hardware responsibilities, not features DXVK can directly implement.

Use vendor ID 0x13B5 together with driver properties (where available), enabled Vulkan features, format capabilities and device limits. Distinguish proprietary and PanVK; avoid device-name-only matching. Treat missing extensions as potentially observable D3D incompatibilities, not automatic permission to omit semantics.

## 2. Work register

Priority P0 = instrumentation/correctness; P1 = first optimization wave; P2 = advanced after evidence; P3 = research. Risk L/M/H describes regression risk. The register lists implementation targets. See the implementation status below before selecting work. VK11 means feasible without raising Vulkan 1.1 minimum, not that all optional features are guaranteed.

| ID | Priority / risk | Optimization and implementation hypothesis | Primary code area | Gate / acceptance |
|---|---|---|---|---|
| D01 | P0 L | Log GPU, driver, enabled features, heap types and active workaround set once | dxvk_adapter, dxvk_device, dxvk_options | VK11; no per-frame logging |
| D02 | P0 L | Count render-pass begin/end and reasons: attachment change, barrier, copy, clear, query, readback, submit | dxvk_context, dxvk_renderpass | opt-in counters; no allocations in hot path |
| D03 | P0 L | Count attachment load/store bytes estimates, copies, resolves, uploads, barriers by stage, submits, waits and allocation peaks | dxvk_context, dxvk_barrier, dxvk_cmdlist, dxvk_allocator | distinguish estimated bytes from hardware counters |
| D04 | P0 M | GPU timestamps where queue supports them, delayed query reads; CPU phase and shader queue timing | dxvk_cmdlist, dxvk_device, dxvk_asynccompiler | no synchronous polling; account for valid timestamp bits |
| R01 | P1 M | Audit existing render-pass suspension/spill logic; avoid splits for redundant state binds and identical attachment sets | dxvk_context, dxvk_framebuffer, dxvk_renderpass | VK11; matching render area, samples, hazards and queries |
| R02 | P1 M | Fold full attachment clears before first use into loadOp CLEAR; avoid previous-content load only when proven dead | dxvk_context, dxvk_renderpass | partial clear, masks, layers, depth/stencil aspects and scissor preserved |
| R03 | P1 M | Use DONT_CARE load/store only for undefined/dead contents proven by API discard or lifetime analysis | dxvk_image, dxvk_context, dxvk_renderpass | never discard persistent D3D targets on speculation |
| R04 | P2 H | Identify internal render-only attachments eligible for TRANSIENT_ATTACHMENT and lazily allocated memory | dxvk_image, dxvk_memory, dxvk_allocator | feature/memory type check; no sampled/storage/copy escape; normal memory fallback |
| R05 | P2 H | Use render-pass MSAA resolves for eligible color targets rather than separate passes | dxvk_context, dxvk_renderpass, dxvk/shaders | preserve explicit resolve timing, formats, sample semantics; depth resolve optional |
| R06 | P2 H | Fuse compatible internal passes using input attachments/subpasses only when same-pixel semantics and dependency/lifetime proofs hold | dxvk_renderpass, dxvk_context, dxbc_compiler | no arbitrary game pass fusion or feedback loop rewriting |
| R07 | P2 M | Reduce internally generated attachment footprint and redundant MRT bindings where proven unused | dxvk_framebuffer, dxvk_renderpass | never reduce game requested format/MSAA/target count silently |
| R08 | P2 H | Prefer early depth where generated shader semantics allow; inspect discard, sample mask, depth writes and UAV side effects | dxbc_compiler, dxvk/shaders | no forced early tests that alter D3D ordering |
| B01 | P1 M | Merge compatible pending barriers; narrow stage/access masks to actual producer/consumer | dxvk_barrier, dxvk_context | RAW/WAW/WAR, host accesses, image layouts, ownership and aliases preserved |
| B02 | P1 M | Eliminate redundant transitions to identical layout only when no memory dependency is lost | dxvk_barrier, dxvk_image | layout equality is not synchronization equality |
| B03 | P1 M | Track valid image layouts per subresource; avoid unnecessary UNDEFINED transitions to preserve transaction elimination where eligible | dxvk_image, dxvk_context | new/discarded resources still allowed UNDEFINED; no stale contents |
| B04 | P2 H | Use framebuffer-local BY_REGION dependencies where legal; avoid global barriers inside passes | dxvk_renderpass, dxvk_barrier | no cross-pixel or global hazard substitution |
| B05 | P2 H | Evaluate transfer batching and async queues; prefer single queue when ownership transfers cost more | dxvk_cmdlist, dxvk_device | queue capabilities; no blanket async transfer/compute |
| B06 | P3 H | Evaluate synchronization2 backport for maintainability and finer representation | dxvk_barrier | VK_KHR_synchronization2 feature or 1.3; maintain legacy path; not guaranteed speedup |
| M01 | P1 M | Reuse staging chunks and command resources after completion, cap idle pools | dxvk_staging, dxvk_allocator, dxvk_cmdlist | no in-flight reuse; track peak and steady RAM |
| M02 | P1 M | Audit allocation fragmentation, dedicated allocation rules, alignment and memory-type selection | dxvk_allocator, dxvk_memory | honor memory requirements and dedicated requirements |
| M03 | P1 M | Budget caches and allocations using VK_EXT_memory_budget when available, conservative fallback otherwise | dxvk_allocator, dxvk_memory | shared heap budget is dynamic; no fixed VRAM assumption |
| M04 | P2 H | Evaluate UMA direct mapping versus staging for dynamic resources | dxvk_buffer, dxvk_memory, d3d11_buffer, d3d9_buffer | host coherence, flush/invalidate alignment, visibility and fence lifetime |
| M05 | P1 M | Coalesce dirty-range uploads and eliminate identical/redundant internal copies when proven | dxvk_staging, d3d11_context, d3d9_device | preserve Map/Unmap, DISCARD, NO_OVERWRITE and readback |
| M06 | P2 H | Evict only rebuildable caches and retired resources; tune pressure-triggered trimming | dxvk_allocator, dxvk_pipecompiler | never evict live guest resource contents without valid backing |
| M07 | P2 H | Assess image usage flags and optimal tiling for internal images to enable driver compression | dxvk_image, dxvk_context | do not remove required usage; AFBC eligibility is driver-specific |
| M08 | P3 H | Investigate safe aliasing of internal temporaries with disjoint lifetimes | dxvk_allocator, dxvk_image | alignment, alias barriers, memory requirements, no live overlap |
| T01 | P0 L | Log BC1–BC7 sampling/transfer support and exact missing format features | dxvk_adapter, dxvk_image | query per-format and image usage |
| T02 | P2 H | Evaluate external BCn-to-ASTC layer interoperability before integrating a second transcoder | dxvk_image, external integration | preserve sRGB, signed BC4/5, BC6H HDR, mip/layer/region updates |
| T03 | P2 H | Benchmark CPU decode, compute transcode and uncompressed fallback separately; cache only valid source versions | dxvk_staging, external integration | ASTC/ETC2 features checked; format semantics and alpha preserved |
| T04 | P3 H | Optimize transcode dispatch, scratch reuse, incremental mip upload and cache limits | external layer or dedicated module | do not silently drop mips, lower texture quality or duplicate VRAM |
| S01 | P1 M | Audit generated internal shaders with Mali Offline Compiler; remove redundant conversions, dead instructions and unnecessary varyings | dxvk/shaders, dxbc_compiler | compare SPIR-V and output; driver may already optimize |
| S02 | P2 H | Preserve explicit D3D minimum precision hints; evaluate RelaxedPrecision and optional native FP16 on eligible operations | dxbc_compiler, spirv | float16 feature and storage features independently checked; no global FP32 downgrade |
| S03 | P2 H | Investigate register pressure, temporary lifetimes, scalarization and excessive unrolling | dxbc_compiler, spirv | compare spills/occupancy and real GPU time; preserve NaN/rounding/derivatives |
| S04 | P2 M | Tune internal compute workgroup sizes using device limits and measurements; coalesced accesses | dxvk/shaders | no fixed subgroup width assumption; bounds checks retained |
| S05 | P1 M | Remove redundant descriptor writes and reuse identical binding state where legal | dxvk_descriptor, dxvk_context | descriptor lifetime, dynamic offsets and resource versioning |
| S06 | P2 H | Evaluate small internal constants via push constants rather than frequent tiny uploads | dxvk_context, dxvk/shaders | maxPushConstantsSize, pipeline compatibility; not arbitrary guest constant buffers |
| S07 | P2 H | Improve pipeline key canonicalization only for demonstrably equivalent states; persist cache with valid driver identity | dxvk_pipecompiler, dxvk_shader_key | no collisions/incorrect state reuse; cold and warm tests |
| S08 | P2 M | Evaluate bounded async compile queues, worker count and priorities for heterogeneous ARM CPU | dxvk_asynccompiler, dxvk_pipecompiler | compare none/dyasync/async separately; no new missing draws |
| S09 | P3 H | Investigate graphics pipeline library only when supported and useful | dxvk_pipecompiler | VK_EXT_graphics_pipeline_library and dependencies; legacy monolithic fallback |
| C01 | P1 L | Benchmark inherited sliced/sleep frame limiter modes vs precise with identical FPS cap | framepacer, inherited limiter | no unconditional affinity or busy spin; power and pacing |
| C02 | P1 M | Skip redundant D3D state translation and Vulkan binds; batch command recording where legal | d3d9_device, d3d11_context, dxvk_context | preserve deferred contexts, queries and resource hazard ordering |
| C03 | P2 M | Reduce command submission count and waits; use bounded frames in flight | dxvk_cmdlist, dxvk_device, framepacer | no latency regression, deadlock or premature resource reuse |
| C04 | P2 M | Audit presentation copies and scaling paths; choose supported present modes and formats | dxvk_context, presentation code | preserve WSI ownership, color space, synchronization; no forced resolution change |
| C05 | P2 M | Profile lock contention, small allocations, hot-path logging and CPU translation overhead | dxvk_context, dxvk_descriptor, util | optimize measured bottlenecks; no unsafe locking removal |
| X01 | P2 H | Investigate geometry/tessellation and transform-feedback fallbacks where feature missing | dxbc_compiler, d3d11_device | correctness first; unsupported features reported explicitly |
| X02 | P3 H | Evaluate newer optional local-read, attachment feedback loop, store-op-none and image compression controls | dxvk_renderpass, dxvk_image | exact feature/extension gates; no global Vulkan version bump |
| X03 | P3 H | Evaluate newer driver workarounds and PanVK-specific issues independently | dxvk_adapter, dxvk_options | match confirmed driver/version and reproduce issue |
 
## 3. D3D semantic constraints

D3D9 state blocks, render target changes, depth/stencil clears, StretchRect, LockRect and reset must remain correct. D3D11 immediate/deferred contexts, SRV/RTV/UAV alias handling, Map modes, UpdateSubresource, CopySubresourceRegion, GenerateMips, predication, stream output and queries constrain reordering. Guest formats, typeless views, sRGB conversions and depth/stencil aspects cannot be changed simply to improve bandwidth. Preserve robust access or equivalent guaranteed bounds behavior; never globally disable robustness as a performance shortcut. Do not force anisotropy, LOD bias, MSAA, resolution, reduced precision or texture formats to claim FPS gains. Optional quality tradeoffs must be explicit and outside the default optimization baseline.

## 4. Vulkan feature policy

Core 1.1 path: conventional render passes, attachment load/store, legacy barriers, queries, descriptor reuse, memory suballocation; optional features and memory types still queried. Optional paths: memory_budget, shader_float16_int8, 16bit storage feature bits, depth_stencil_resolve, timeline semaphores, synchronization2, dynamic rendering, local read, pipeline libraries, image compression control, store-op-none. Check extension availability, API promotion version, enabled features, format support and limits individually. Dynamic rendering alone does not ensure tile-local behavior. Do not assume newer extensions on r44. Preserve old code path and log chosen path. No requirement for a modern Vulkan version merely because the headers support it.

## 5. Validation protocol

1. Baseline WCP: unchanged Sarek rendering behavior, record commit, Winlator/Wine/Box64 or FEX versions, driver, device, settings and cache state.
2. Synthetic tests: full/partial clears, depth/stencil, MRT, MSAA resolve, copy/readback, subresource hazards, dynamic buffers, texture formats and mip updates, D3D9 resets, D3D11 deferred contexts, queries and descriptor lifetime. Use Wine/DXVK tests where available and validation layers on supported host environments.
3. Game matrix: at least D3D9 and D3D11 workloads, CPU-limited and GPU-limited, texture-heavy and multipass; include non-Mali reference and additional Mali hardware when available.
4. Run repeated identical scenes with cold and warm caches; use at least three repeats, controlled resolution/FPS cap and thermal conditions. Record median FPS, median/p95/p99 frametime, CPU/GPU timing, RSS/PSS, heap usage, stalls, pass counts, uploads and thermal trend. Record power only when measurable; separate estimated GPU bytes from hardware counters.
5. Use Arm Performance Studio/Streamline where supported for external read/write traffic, tile writes, GPU activity, shader utilization; Mali Offline Compiler for shader hypotheses. Counters may be unavailable on retail Android devices; document missing data.
6. Compare screenshots and deterministic readback hashes where appropriate, allowing known nondeterminism. Run Vulkan validation and check logs for device loss, leaks and corruption. Performance alone is not an acceptance criterion.
7. Proposed merge gate: no new correctness failures; no reproducible material regression in baseline/non-Mali paths; measurable benefit above test noise on target workload. Suggested investigation threshold: >3% median or >5% p95 regression, not a promise or universal pass/fail rule. Keep experimental paths disabled by default until device evidence supports enabling.

## 6. Implementation sequence

- Phase A: D01–D04 and T01; produce baseline WCP and test matrix.
- Phase B: R01–R03, B01–B03, M01–M03, M05, S05, C01–C02; one independently reversible patch at a time.
- Phase C: R04–R08, B04–B05, M04/M06/M07, T02–T03, S01–S08, C03–C05 after profiling.
- Phase D: high-risk architectural research (remaining P3 items) only with supporting hardware evidence.
- Each patch must state observed bottleneck, preconditions, fallback, affected files, test coverage, measurements and rollback. Separate correctness fixes from tuning. Build and upload WCP via existing workflow; tagged builds are prereleases until validated.

### Implementation status

- Graphics state (R01, C02): skip redundant state updates and keep the CPU framebuffer description across command buffers. Pending target changes still rebuild it. Existing deferred full clears already use attachment load operations when the active framebuffer and writable aspects allow it (R02, R03).
- Diagnostics (D01–D03, T01): the HUD counts internal render passes, reasons for ending active drawing passes, descriptor updates and backend staging bytes. Adapter logs report driver identity, reported heap budgets where available and exposed BC1–BC7 optimal-tiling format features. These format flags describe the Vulkan stack, which can include emulation.
- Staging and submission (M01, S05): reuse staging chunks after ownership ends, skip identical buffer and sampler bindings, and handle failed submissions and unusable descriptor pools.
- Next changes to rendering should use a running D3D9/D3D11 reference and Mali traces. Check partial clears, depth/stencil, aliases and readback before changing attachment layouts or combining passes. Select work on barriers, resolves, transient attachments, shader precision, memory policies and BCn transcode based on the measured bottleneck.

## 7. Scope boundaries

DXVK: Direct3D translation, Vulkan resource management and generated shaders. Driver: actual tiling, AFBC, tile signatures, scheduling, hardware compiler and cache management. Winlator/Wine: WSI integration, container, display and configuration. Box64/FEX: CPU translation and host scheduling. External texture layer: optional BC emulation. VKD3D-Proton is a separate D3D12 project. Do not modify those external components without separate review.

## 8. References

- [Arm Vulkan best practices](https://developer.arm.com/mobile-graphics-and-gaming/vulkan-api-best-practices-on-arm-gpus)
- [Arm: synchronization and Mali hardware](https://developer.arm.com/community/arm-community-blogs/b/mobile-graphics-and-gaming-blog/posts/vulkan-synchronization-how-pipeline-barriers-map-to-mali-gpu-hardware)
- [Khronos tile-based rendering guide](https://docs.vulkan.org/guide/latest/tile_based_rendering_best_practices.html)
- [Khronos layout transitions and transaction elimination](https://docs.vulkan.org/samples/latest/samples/performance/layout_transitions/README.html)
- [Khronos attachment operations](https://docs.vulkan.org/samples/latest/samples/performance/render_passes/README.html)
- [Khronos performance samples](https://docs.vulkan.org/samples/latest/samples/performance/README.html)
- [Khronos pipeline barriers](https://github.com/KhronosGroup/Vulkan-Samples/blob/main/samples/performance/pipeline_barriers/README.adoc)
- [Arm Performance Studio](https://developer.arm.com/Tools%20and%20Software/Arm%20Performance%20Studio)
- [Arm Valhall shader pipelines](https://support.arm.com/documentation/101863/0703/Mali-GPU-pipelines/Mali-Valhall-architecture)
- [Upstream Sarek](https://github.com/pythonlover02/DXVK-Sarek)
