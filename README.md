# Tong Liu (刘通)

Ph.D. Student, Chinese Academy of Sciences (CAS) · M.Eng., Tsinghua University  
Homepage: [`tongliu678.github.io`](https://tongliu678.github.io) · Email: `tongliu6556@gmail.com` · `lt20@tsinghua.org.cn`

> **Verified AI Inference & Formal Systems** — Two focused tracks: (1) formal lifecycle contracts and adaptive admission for LLM KV-cache offloading (`vLLM` · `LMCache` · `NVIDIA NIXL / Dynamo` · `Mooncake` · `SGLang`), and (2) formalized optics & mathematical physics in `Lean 4` (`Physlib` · `Mathlib4`).

**18 merged upstream PRs across 6 repositories** (`Physlib` ×7, `vLLM` ×5, `EwokOS` ×3, `LMCache` ×2, `NVIDIA NIXL` ×1) · **2 `vLLM` design RFCs** ([`#74139`](https://github.com/vllm-project/vllm/issues/74139), [`#74140`](https://github.com/vllm-project/vllm/issues/74140)) · **15+ confirmed upstream code-review fixes**

---

### Two Core Tracks

1. **LLM Inference & KV-Cache Offload (`vLLM` · `LMCache` · `NVIDIA NIXL / Dynamo` · `Mooncake` · `SGLang`)**
   - **Flagship Verification Stack**: Authored [vLLM RFC `#74139`](https://github.com/vllm-project/vllm/issues/74139) (Unified KV-Offload Lifecycle Contract I1–I5), Phase 1 pure-CPU conformance harness PR [`vllm#74929`](https://github.com/vllm-project/vllm/pull/74929), companion [vLLM Blog PR `#475`](https://github.com/vllm-project/vllm-project.github.io/pull/475), and zero-dependency suite [`kv-lifecycle-conformance`](https://github.com/TongLiu678/kv-lifecycle-conformance) (**`17/17` fault classes caught in `< 0.1 ms`**, `0/17` by naive crash-only tests, **`0` false positives over `1.08M` ops** across 9 clean adapters) ([deep dive](https://tongliu678.github.io/posts/pure-cpu-kv-offload-conformance/) · [5-engine survey](https://tongliu678.github.io/posts/kv-offload-lifecycle-bugs/)).
   - **Adaptive Store Admission & Transfer**: Collaborating on [vLLM RFC `#76227`](https://github.com/vllm-project/vllm/issues/76227) (shadow-cache controller for adaptive `store_threshold` selection) and reviewing CPU trace-replay [`vllm#77365`](https://github.com/vllm-project/vllm/pull/77365). Earlier cross-node KV borrowing improved session recovery TTFT by `10.19×` over recomputation via USB-C; in a separate dual-M4 test, disaggregated prefill/decode reached `1.87×` single-device throughput with bulk FP16 and `1.79×` with streaming INT8 (`176.1 ms` → `1.1 ms` KV put wait).
2. **Formalized Physics & Hardware Co-Design (`Lean 4` · `Physlib` · `Mathlib4`)**
   - **7 merged PRs in `leanprover-community/physlib`** building the `Optics/Polarization` & `Optics/Interface` stack (`StokesVector`, polarization cones, Jones vectors & matrices, planar dielectric Fresnel equations and limits, and coherency matrices), with [`#2456`](https://github.com/leanprover-community/physlib/pull/2456) and [`#2457`](https://github.com/leanprover-community/physlib/pull/2457) Ready for Review, plus `mathlib4` [`#47228`](https://github.com/leanprover-community/mathlib4/pull/47228) open.
   - **Formal Verification & Drivers**: Yosys + Z3 SMT safe envelopes (exhaustive proofs over $2^{140}$ inputs), typed `OpenEnv` / `Harbor` agent sandboxes with Lean 4 certificate replay (`12/12` forged-candidate rejection), and open-source GPU driver isolation fixes ([`ewokos.hardwares#41`](https://github.com/MisaZhu/ewokos.hardwares/pull/41) · [`#43`](https://github.com/MisaZhu/ewokos.hardwares/pull/43)).

---

### Merged Upstream Contributions (6 Repositories · 18 PRs)

| Repository | PR | Summary |
|---|---|---|
| **vllm-project/vllm** | [#73405](https://github.com/vllm-project/vllm/pull/73405) | `[Bugfix][Core]` Evict uncomputed cached blocks on same-step priority preemption ([independently verified on H200](https://github.com/vllm-project/vllm/pull/73405#issuecomment-7728573549)). [Proposed the same check for the Rust KV cache manager](https://github.com/vllm-project/vllm/pull/72882#issuecomment-7790563419). |
| **vllm-project/vllm** | [#72328](https://github.com/vllm-project/vllm/pull/72328) | Multi-owner shared-prefix running-T1 eviction ordering, DFS cycle isolation & `O(1)` resume in `ARCCachePolicy` |
| **vllm-project/vllm** | [#72419](https://github.com/vllm-project/vllm/pull/72419) | Partial-tail & unconfirmed bridge-chunk `HIT_PENDING` KV event residency in `OffloadingEventsTracker` |
| **vllm-project/vllm** | [#73333](https://github.com/vllm-project/vllm/pull/73333) | Release NIXL `OBJ` handles and fail job on `submit_transfer` exception |
| **vllm-project/vllm** | [#73351](https://github.com/vllm-project/vllm/pull/73351) | Consolidate `_release_plan` on zero-hit lookup & dropped-hit `update_state_after_alloc` |
| **LMCache/LMCache** | [#7236](https://github.com/LMCache/LMCache/pull/7236) | Promote `B1`/`B2` ghost-hit keys to `T2` on reservation in `ARCEvictionPolicy` |
| **LMCache/LMCache** | [#7235](https://github.com/LMCache/LMCache/pull/7235) | Skip locked keys during deletion in `NativeConnectorL2Adapter.delete` |
| **ai-dynamo/nixl** | [#2919](https://github.com/ai-dynamo/nixl/pull/2919) | `[Store]` Add per-item copy callback failure test coverage for `upsert_many` (NVIDIA Dynamo NIXL) |
| **leanprover-community/physlib** | [#2455](https://github.com/leanprover-community/physlib/pull/2455) | Define coherency matrices and their Jones action in `Optics/Polarization` |
| **leanprover-community/physlib** | [#2454](https://github.com/leanprover-community/physlib/pull/2454) | Derive normal, index-matched, and Brewster limits for Fresnel coefficients in `Optics/Interface` |
| **leanprover-community/physlib** | [#2377](https://github.com/leanprover-community/physlib/pull/2377) | Add planar dielectric Fresnel equations in `Optics/Interface` |
| **leanprover-community/physlib** | [#2376](https://github.com/leanprover-community/physlib/pull/2376) | Define Jones vectors and the linear action of Jones matrices in `Optics` |
| **leanprover-community/physlib** | [#2375](https://github.com/leanprover-community/physlib/pull/2375) | Characterize unpolarized sums of fully polarized Stokes vectors in Lean 4 |
| **leanprover-community/physlib** | [#2325](https://github.com/leanprover-community/physlib/pull/2325) | Formalize bundled `StokesVector` and polarization cone properties (26 lemmas) in Lean 4's international physics library |
| **leanprover-community/physlib** | [#2374](https://github.com/leanprover-community/physlib/pull/2374) | Remove 21 redundant imports across 18 files reported by the import linter |
| **MisaZhu/ewokos.hardwares** | [#41](https://github.com/MisaZhu/ewokos.hardwares/pull/41) · [#43](https://github.com/MisaZhu/ewokos.hardwares/pull/43) | Harden `gpud` VA bounds, compute payload checks, SSBO snapshotting, and host test shims |
| **MisaZhu/ewokos.projects** | [#21](https://github.com/MisaZhu/ewokos.projects/pull/21) | Add KUDA host M0 46-API conformance test suite |

---

### Featured Writing

- [Testing Async KV-Offload Lifecycles on Pure CPU: Catching Pin Leaks, Double-Frees, and Preemption Races in < 2 Seconds](https://tongliu678.github.io/posts/pure-cpu-kv-offload-conformance/)
- [Anatomy of a Silent KV-Cache Leak in vLLM Priority Preemption (#73405)](https://tongliu678.github.io/posts/vllm-priority-preemption-kv-leak/)
- [Five Lifecycle Bug Classes in LLM KV Offloading](https://tongliu678.github.io/posts/kv-offload-lifecycle-bugs/)

---

### Upstream Design RFCs & Peer Reviews

- **vLLM RFC [`#74139`](https://github.com/vllm-project/vllm/issues/74139)** — *Unified KV Offload Lifecycle Contract & Parameterized Conformance Suite*. RobertLucian referenced this proposal in [`#73356`](https://github.com/vllm-project/vllm/pull/73356) and [`#73380`](https://github.com/vllm-project/vllm/pull/73380); Phase 1 pure-CPU conformance harness open at [`#74929`](https://github.com/vllm-project/vllm/pull/74929).
- **vLLM RFC [`#76227`](https://github.com/vllm-project/vllm/issues/76227)** — *Unified store admission for agentic and multi-turn workloads*. Contributed the adaptive shadow-cache controller design (chunk-key first-byte sampling validated across 6 traces and 8 offsets) and approved the pure-CPU trace-replay harness [`vllm#77365`](https://github.com/vllm-project/vllm/pull/77365).
- **vLLM RFC [`#74140`](https://github.com/vllm-project/vllm/issues/74140)** — *Tree-Aware Prefix Pinning and Fast Abort Drain for Branching Agent/RL Rollouts*.
- **Dynamo DEP [`#14944`](https://github.com/ai-dynamo/dynamo/issues/14944)** — *Index sub-block partial-tail KV events*. Aligned on splitting out the `tier` label metric first (landed as follow-up PR [`dynamo#21383`](https://github.com/ai-dynamo/dynamo/pull/21383)).
- **Upstream Code Reviews (15+ confirmed fixes across 7+ authors)** — [`vllm#73380`](https://github.com/vllm-project/vllm/pull/73380#issuecomment-7624155399) (7 fixes: double-free on reset, hold double-subtraction, silent transfer-failure drops, exit-signal races), [`vllm#73499`](https://github.com/vllm-project/vllm/pull/73499#issuecomment-7713451994) (2 fixes: cross-version KV reuse on weight update), [`vllm#75456`](https://github.com/vllm-project/vllm/pull/75456) (Hybrid Mamba preemption `block_hashes` / `block_ids` bounds guard), [`LMCache#7409`](https://github.com/LMCache/LMCache/pull/7409#issuecomment-7654733674) (2 fixes: premature session end & prefetch lock release), [`LMCache#7414`](https://github.com/LMCache/LMCache/pull/7414#issuecomment-7654536470) (2 fixes), [`LMCache#7495`](https://github.com/LMCache/LMCache/pull/7495) (post-`record_prefetch_result` session-removal TOCTOU fix), and [`physlib#2402`](https://github.com/leanprover-community/physlib/pull/2402) (Constants & Units handbook doc review).

<details>
<summary>Active Open PRs (Primary Focus: vLLM · Physlib · LMCache · Dynamo/NIXL)</summary>

| Repository | PR | Summary |
|---|---|---|
| **vllm-project/vllm** | [#74929](https://github.com/vllm-project/vllm/pull/74929) | `[Test][KV Offload]` Phase 1 CPU lifecycle conformance harness (`#74139`) |
| **vllm-project/vllm-project.github.io** | [#475](https://github.com/vllm-project/vllm-project.github.io/pull/475) | `[Blog]` Testing Async KV-Offload Lifecycles on Pure CPU |
| **vllm-project/vllm** | [#74239](https://github.com/vllm-project/vllm/pull/74239) | `[Test][KV Offload]` Check shared reader pins and stale store reports across resets |
| **vllm-project/vllm** | [#73298](https://github.com/vllm-project/vllm/pull/73298) | Flush pending P2P server store results on close and abort drain |
| **leanprover-community/physlib** | [#2456](https://github.com/leanprover-community/physlib/pull/2456) · [#2457](https://github.com/leanprover-community/physlib/pull/2457) | Fresnel energy balance for Jones vectors; coherency–Stokes equivalence & Jones orthogonality (Ready for Review) |
| **LMCache/LMCache** | [#7548](https://github.com/LMCache/LMCache/pull/7548) | Enforce read-lock protection in `MockL2Adapter.delete`, fix `FSL2Adapter` post-close coroutine leak, and add L2 lifecycle conformance suite |
| **LMCache/LMCache** | [#7673](https://github.com/LMCache/LMCache/pull/7673) | Guard post-close delete and close idempotency in `NativeConnector` and `HFBucket` L2 adapters |
| **LMCache/LMCache** | [#7529](https://github.com/LMCache/LMCache/pull/7529) | Sweep expired pending SHM transfer records after L1 lease TTL |
| **LMCache/LMCache** | [#7358](https://github.com/LMCache/LMCache/pull/7358) · [#7405](https://github.com/LMCache/LMCache/pull/7405) | Reclaim L1 staging on serde write-to-read failure; release unused lookup read locks before ending session |
| **ai-dynamo/dynamo** | [#21198](https://github.com/ai-dynamo/dynamo/pull/21198) | `fix(multimodal):` release NIXL xfer handles and roll back failed send registration |
| **ai-dynamo/nixl** | [#2973](https://github.com/ai-dynamo/nixl/pull/2973) | `[Store]` Add real-service e2e test for batch copy callback failure and retry |
| **openenv/OpenEnv** | [#1867](https://github.com/openenv/OpenEnv/pull/1867) · [#1868](https://github.com/openenv/OpenEnv/pull/1868) · [#1871](https://github.com/openenv/OpenEnv/pull/1871) · [#1876](https://github.com/openenv/OpenEnv/pull/1876) | Multi-server Harbor rollout spreading, concurrent task lookup fix, capacity hints & MCP error details |
| **sgl-project/sglang** | [#55857](https://github.com/sgl-project/sglang/pull/55857) · [#56886](https://github.com/sgl-project/sglang/pull/56886) | HiCache `batch_exists_v2` restorable-prefix intersection & EIC RPC error handling |
| **kvcache-ai/Mooncake** | [#6308](https://github.com/kvcache-ai/Mooncake/pull/6308) | Guard `MooncakeConnectorWorker` send lifecycle against missing `SendBlockMeta` & write lockups |
| **leanprover-community/mathlib4** | [#47228](https://github.com/leanprover-community/mathlib4/pull/47228) | Push-through lemmas for `1 - A * B` in `LinearAlgebra/Matrix/SchurComplement` |

</details>

---

### Selected Publications

- Yang, J., Pan, T., **Liu, T.**, et al. *Angular-Inertia Regulated Stable and Nanoscale Sensing of Single Molecules Using Nanopore-In-A-Tube.* **Advanced Materials**, 2025, 37(2), 2400018 (Back Cover). [DOI](https://doi.org/10.1002/adma.202400018)
- **Liu, T.**, Yu, S., Zhu, X., et al. *In-situ Detection Method for Microplastics in Water by Polarized Light Scattering.* **Frontiers in Marine Science**, 2021, 8, 739683 (First Author, 51 citations). [DOI](https://doi.org/10.3389/fmars.2021.739683)
- **Liu, T.** *Simultaneous Measurement of Polarization and Excitation-Emission Spectrum of Suspended Particles in Water.* **arXiv:2410.22786**, 2024. [arXiv](https://arxiv.org/abs/2410.22786)

---

*Open to collaborate on LLM KV-cache offload conformance/admission and Lean 4 physics formalization — feel free to open an issue or reach out by email.*
