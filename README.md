# Tong Liu · 刘通

Ph.D. Student, Chinese Academy of Sciences · M.Eng., Tsinghua University  
Focus: **AI Agents & Multi-Machine Scheduling** · **LLM Inference Systems (vLLM / LMCache / NVIDIA NIXL)** · **Hardware & Formal Co-Design (EDA / Lean 4)**  
Email: `tongliu6556@gmail.com` · `lt20@tsinghua.org.cn`

I build tools for running AI agents across machines. I want to be able to go for a swim, come back, and see which branches of an investigation actually advanced the original question—without running out of memory or drifting off the main trunk.

---

## Merged Upstream Contributions (5 Projects · 12 PRs)

| Repository | PR | Summary |
|---|---|---|
| **vllm-project/vllm** | [#73405](https://github.com/vllm-project/vllm/pull/73405) | `[Bugfix][Core]` Evict uncomputed cached blocks on same-step priority preemption (independently reproduced on H200, resolving silent output corruption & cross-request KV leakage) |
| **vllm-project/vllm** | [#72328](https://github.com/vllm-project/vllm/pull/72328) | Multi-owner shared-prefix running-T1 eviction ordering, DFS cycle isolation & `O(1)` resume in `ARCCachePolicy` |
| **vllm-project/vllm** | [#72419](https://github.com/vllm-project/vllm/pull/72419) | Partial-tail & unconfirmed bridge-chunk `HIT_PENDING` KV event residency in `OffloadingEventsTracker` |
| **vllm-project/vllm** | [#73333](https://github.com/vllm-project/vllm/pull/73333) | Release NIXL `OBJ` handles and fail job on `submit_transfer` exception |
| **vllm-project/vllm** | [#73351](https://github.com/vllm-project/vllm/pull/73351) | Consolidate `_release_plan` on zero-hit lookup & dropped-hit `update_state_after_alloc` |
| **ai-dynamo/nixl** | [#2919](https://github.com/ai-dynamo/nixl/pull/2919) | `[Store]` Add per-item copy callback failure test coverage for `upsert_many` (NVIDIA Dynamo NIXL) |
| **LMCache/LMCache** | [#7236](https://github.com/LMCache/LMCache/pull/7236) | Promote `B1`/`B2` ghost-hit keys to `T2` on reservation in `ARCEvictionPolicy` |
| **leanprover-community/physlib** | [#2325](https://github.com/leanprover-community/physlib/pull/2325) | Formalize bundled `StokesVector` and polarization cone properties (26 lemmas) in Lean 4's international physics library |
| **leanprover-community/physlib** | [#2374](https://github.com/leanprover-community/physlib/pull/2374) | Remove 21 redundant imports across 18 files reported by the import linter |
| **MisaZhu/ewokos.hardwares** | [#41](https://github.com/MisaZhu/ewokos.hardwares/pull/41) · [#43](https://github.com/MisaZhu/ewokos.hardwares/pull/43) | Harden `gpud` VA bounds, compute payload checks, SSBO snapshotting, and host test shims |
| **MisaZhu/ewokos.projects** | [#21](https://github.com/MisaZhu/ewokos.projects/pull/21) | Add KUDA host M0 46-API conformance test suite |

---

## Upstream Design RFCs & Peer Reviews

- **vLLM RFC [`#74139`](https://github.com/vllm-project/vllm/issues/74139)** — *Unified KV Offload Lifecycle Contract & Parameterized Conformance Suite*. Cited in [`#73356`](https://github.com/vllm-project/vllm/pull/73356) and [`#73380`](https://github.com/vllm-project/vllm/pull/73380); Phase 1 pure-CPU conformance harness open at [`#74929`](https://github.com/vllm-project/vllm/pull/74929).
- **vLLM RFC [`#74140`](https://github.com/vllm-project/vllm/issues/74140)** — *Tree-Aware Prefix Pinning and Fast Abort Drain for Branching Agent/RL Rollouts*.
- **Upstream Code Reviews (13 confirmed fixes across 4 authors)** — [`vllm#73380`](https://github.com/vllm-project/vllm/pull/73380#issuecomment-7624155399) (7 fixes: double-free on reset, hold double-subtraction, silent transfer-failure drops, exit-signal races), [`vllm#73499`](https://github.com/vllm-project/vllm/pull/73499#issuecomment-7713451994) (2 fixes: cross-version KV reuse on weight update), [`LMCache#7409`](https://github.com/LMCache/LMCache/pull/7409#issuecomment-7654733674) (2 fixes: premature session end & prefetch lock release), [`LMCache#7414`](https://github.com/LMCache/LMCache/pull/7414#issuecomment-7654536470) (2 fixes).

<details>
<summary>Active Open PRs (vLLM · LMCache · Physlib · OpenEnv · SGLang · Mooncake · Mathlib4)</summary>

| Repository | PR | Summary |
|---|---|---|
| **vllm-project/vllm** | [#74929](https://github.com/vllm-project/vllm/pull/74929) | `[Test][KV Offload]` Phase 1 CPU lifecycle conformance harness (`#74139`) |
| **vllm-project/vllm** | [#74239](https://github.com/vllm-project/vllm/pull/74239) | `[Test][KV Offload]` Check shared reader pins and stale store reports across resets |
| **vllm-project/vllm** | [#73298](https://github.com/vllm-project/vllm/pull/73298) | Flush pending P2P server store results on close and abort drain |
| **LMCache/LMCache** | [#7235](https://github.com/LMCache/LMCache/pull/7235) · [#7529](https://github.com/LMCache/LMCache/pull/7529) | Skip locked keys in `NativeConnectorL2Adapter.delete`; sweep expired pending SHM transfer records after L1 lease TTL |
| **LMCache/LMCache** | [#7358](https://github.com/LMCache/LMCache/pull/7358) · [#7405](https://github.com/LMCache/LMCache/pull/7405) | Reclaim L1 staging on serde write-to-read failure; release unused lookup read locks before ending session |
| **leanprover-community/physlib** | [#2375](https://github.com/leanprover-community/physlib/pull/2375) · [#2376](https://github.com/leanprover-community/physlib/pull/2376) · [#2377](https://github.com/leanprover-community/physlib/pull/2377) | Unpolarized sums of polarized Stokes vectors, Jones vectors/matrices, and Fresnel scattering reciprocity |
| **openenv/OpenEnv** | [#1867](https://github.com/openenv/OpenEnv/pull/1867) · [#1868](https://github.com/openenv/OpenEnv/pull/1868) · [#1871](https://github.com/openenv/OpenEnv/pull/1871) · [#1876](https://github.com/openenv/OpenEnv/pull/1876) | Multi-server Harbor rollout spreading, concurrent task lookup fix, capacity hints & MCP error details |
| **sgl-project/sglang** | [#55857](https://github.com/sgl-project/sglang/pull/55857) · [#56886](https://github.com/sgl-project/sglang/pull/56886) | HiCache `batch_exists_v2` restorable-prefix intersection & EIC RPC error handling |
| **kvcache-ai/Mooncake** | [#6308](https://github.com/kvcache-ai/Mooncake/pull/6308) | Guard `MooncakeConnectorWorker` send lifecycle against missing `SendBlockMeta` & write lockups |
| **leanprover-community/mathlib4** | [#47228](https://github.com/leanprover-community/mathlib4/pull/47228) | Push-through lemmas for `1 - A * B` in `LinearAlgebra/Matrix/SchurComplement` |

</details>

---

## Ongoing Research (Private Prototypes)

- **TreeSteer & Borrow Storage** — Task-tree goal governance, offline drift auditing, hot-steer recovery, and cross-machine memory/storage borrowing for long-horizon multi-agent workflows.
- **ai4chip & Tree-KV CIM** — Digital compute-in-memory physical design (8×8 INT4 place-and-route evaluation) and prefix-sharing 4-tile 64-branch Verilog RTL + `ngspice` compact-model co-design for branching LLM inference (simulation & synthesis stage; pre-silicon).
- **Optical Pulse Tokenization & Frontend Co-Verification** — Discrete optical-pulse semantics verified in Lean 4 (22 core theorems, 0 `sorry`) coupled with a behavioral `ngspice` TIA → Python ADC → Verilog RTL three-layer verification loop.

---

## Selected Publications

- Yang, J., Pan, T., **Liu, T.**, et al. *Angular-Inertia Regulated Stable and Nanoscale Sensing of Single Molecules Using Nanopore-In-A-Tube.* **Advanced Materials**, 2025, 37(2), 2400018 (Back Cover). [DOI](https://doi.org/10.1002/adma.202400018)
- **Liu, T.**, Yu, S., Zhu, X., et al. *In-situ Detection Method for Microplastics in Water by Polarized Light Scattering.* **Frontiers in Marine Science**, 2021, 8, 739683 (First Author, 51 citations). [DOI](https://doi.org/10.3389/fmars.2021.739683)
- **Liu, T.** *Simultaneous Measurement of Polarization and Excitation-Emission Spectrum of Suspended Particles in Water.* **arXiv:2410.22786**, 2024. [arXiv](https://arxiv.org/abs/2410.22786)
