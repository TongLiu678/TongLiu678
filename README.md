# Tong Liu (刘通)

Ph.D. Candidate, CAS NCNST · M.Eng., Tsinghua University  
Focus: **LLM Inference Systems (KV Offload & Connector)** · **Tree-Structured Rollout & Agent RL Infra** · **Formal Verification (Lean 4)**  
Email: `lt20@tsinghua.org.cn`

---

## Upstream Design RFCs & Architectural Discussions

| Community | Thread | Focus |
|---|---|---|
| **vLLM** | [`vllm#74139`](https://github.com/vllm-project/vllm/issues/74139) | `[RFC]: [KV Offload] Unified Lifecycle Contract & Parameterized Conformance Suite` (5-invariant pure-CPU harness) |
| **vLLM** | [`vllm#74140`](https://github.com/vllm-project/vllm/issues/74140) | `[RFC]: [KV Offload] Tree-Aware Prefix Pinning and Fast Abort Drain for Branching Agent/RL Rollouts` |
| **NVIDIA Dynamo** | [`dynamo#19625`](https://github.com/ai-dynamo/dynamo/issues/19625#issuecomment-7687346281) · [`#13279`](https://github.com/ai-dynamo/dynamo/issues/13279#issuecomment-7687426706) | `DEP: NIXL Store` (reader leases, headroom watermarks, partial-batch rollback) & `Session-Aware Prefix Indexer` (branching lineage & `Unpin`) |
| **LMCache** | [`LMCache#7438`](https://github.com/LMCache/LMCache/issues/7438#issuecomment-7687346880) | `[RFC][MP][NIXL]` Dynamic `OBJ` logical quota ledger & TTL reclamation design |
| **OpenEnv** | [`OpenEnv#1827`](https://github.com/openenv/OpenEnv/issues/1827#issuecomment-7687347751) | Multi-agent teams on Harbor tasks (host-side `World`/MCP parity, `credit/<member>`, explicit team aggregation) |

---

## Upstream Merged PRs & High-Signal Reviews

| Repository | PR | Summary | Status |
|---|---|---|---|
| **vllm-project/vllm** | [#72328](https://github.com/vllm-project/vllm/pull/72328) | Multi-owner shared-prefix running-T1 eviction ordering, DFS cycle isolation & `O(1)` resume in `ARCCachePolicy` | **Merged** |
| **vllm-project/vllm** | [#72419](https://github.com/vllm-project/vllm/pull/72419) | Partial-tail & unconfirmed bridge-chunk `HIT_PENDING` KV event residency in `OffloadingEventsTracker` | **Merged** |
| **vllm-project/vllm** | [#73333](https://github.com/vllm-project/vllm/pull/73333) | Release NIXL `OBJ` handles and fail job on `submit_transfer` exception | **Merged** |
| **vllm-project/vllm** | [#73351](https://github.com/vllm-project/vllm/pull/73351) | Consolidate `_release_plan` on zero-hit lookup & dropped-hit `update_state_after_alloc` | **Merged** |
| **LMCache/LMCache** | [#7236](https://github.com/LMCache/LMCache/pull/7236) | Promote `B1`/`B2` ghost-hit keys to `T2` on reservation in `ARCEvictionPolicy` | **Merged** |
| **MisaZhu/ewokos.hardwares** | [#41](https://github.com/MisaZhu/ewokos.hardwares/pull/41) | Validate session VA bounds on `GA10B_RPC_COPY` & fix host `test_gpud` shims | **Merged** |
| **MisaZhu/ewokos.hardwares** | [#43](https://github.com/MisaZhu/ewokos.hardwares/pull/43) | Harden `gpud` compute payload bounds, SSBO snapshotting, alloc size, and `kfind` strings | **Merged** |
| **MisaZhu/ewokos.projects** | [#21](https://github.com/MisaZhu/ewokos.projects/pull/21) | Add KUDA host M0 46-API conformance test suite | **Merged** |

**Adopted Upstream Reviews**: [`vllm#73380`](https://github.com/vllm-project/vllm/pull/73380) (caught hold double-subtraction & `reset()` double-free races, driving `test_block_pool_hold_invariants.py`), [`vllm#73499`](https://github.com/vllm-project/vllm/pull/73499) (caught `A -> unversioned -> A` mixed-weight KV re-tagging bug, driving `Request.kv_epoch_mixed`), [`LMCache#7409`](https://github.com/LMCache/LMCache/pull/7409), [`LMCache#7414`](https://github.com/LMCache/LMCache/pull/7414), [`sglang#48939`](https://github.com/sgl-project/sglang/pull/48939).

<details>
<summary>Active Open PRs (vLLM · LMCache · NVIDIA NIXL · OpenEnv · SGLang · Mooncake · Physlib · Mathlib4 · mlx-lm)</summary>

| Repository | PR | Summary | Status |
|---|---|---|---|
| **vllm-project/vllm** | [#73298](https://github.com/vllm-project/vllm/pull/73298) | Flush uncollected `_pending_store_results` in `ServerRole.close()` & `P2PSession.poll()` abort drain | **Open** |
| **vllm-project/vllm** | [#73405](https://github.com/vllm-project/vllm/pull/73405) | Evict uncomputed cached blocks on same-step priority preemption | **Open** |
| **vllm-project/vllm** | [#74239](https://github.com/vllm-project/vllm/pull/74239) | `[Test][KV Offload]` Check shared reader pins and stale store reports across resets | **Open** |
| **LMCache/LMCache** | [#7235](https://github.com/LMCache/LMCache/pull/7235) | Skip `_locked_keys` in `NativeConnectorL2Adapter.delete` | **Approved** |
| **LMCache/LMCache** | [#7358](https://github.com/LMCache/LMCache/pull/7358) | Abort inner L2 store and reclaim L1 staging when `SerdeL2AdapterWrapper` temp transition fails | **Open** |
| **LMCache/LMCache** | [#7405](https://github.com/LMCache/LMCache/pull/7405) | Release unused lookup read locks before ending session in `LMCacheMPClient` SDK | **Open** |
| **ai-dynamo/nixl** | [#2919](https://github.com/ai-dynamo/nixl/pull/2919) | `[Store]` Test per-item copy callback failure in `upsert_many` | **Open** |
| **openenv/OpenEnv** | [#1867](https://github.com/openenv/OpenEnv/pull/1867) · [#1868](https://github.com/openenv/OpenEnv/pull/1868) · [#1871](https://github.com/openenv/OpenEnv/pull/1871) · [#1876](https://github.com/openenv/OpenEnv/pull/1876) | Multi-server Harbor rollout spreading docs, concurrent task lookup fix, capacity hints, & MCP capacity errors | **Open** |
| **sgl-project/sglang** | [#55857](https://github.com/sgl-project/sglang/pull/55857) · [#56886](https://github.com/sgl-project/sglang/pull/56886) | HiCache `batch_exists_v2` restorable-prefix intersection & EIC RPC error handling | **Open** |
| **kvcache-ai/Mooncake** | [#6308](https://github.com/kvcache-ai/Mooncake/pull/6308) | Guard `MooncakeConnectorWorker` send lifecycle against missing `SendBlockMeta` & write lockups | **Open** |
| **leanprover-community/physlib** | [#2325](https://github.com/leanprover-community/physlib/pull/2325) | Add bundled `StokesVector` and polarization cone instances | **Open** |
| **leanprover-community/mathlib4** | [#47228](https://github.com/leanprover-community/mathlib4/pull/47228) | Push-through lemmas for `1 - A * B` in `LinearAlgebra/Matrix/SchurComplement` | **Open** |
| **ml-explore/mlx-lm** | [#2166](https://github.com/ml-explore/mlx-lm/pull/2166) | Make `ChunkedKVCache` non-trimmable after front trimming | **Open** |

</details>

---

## Featured Public Repositories

- **[`TongLiu678/review-gate`](https://github.com/TongLiu678/review-gate)** — Executable-witness PR gate (`SRM × CPS`) with `python3 -I` differential Auto-Witness sandboxing and Per-Maintainer Reviewer Twin (`6`-tool MCP Server + GitHub Action). Doubles Colab A100 `Qwen2.5-Coder-14B` review $F_{0.5}$ (`0.3571 -> 0.7237`, `0.0%` blocking FPR under Twin) and cuts holdout review load by `90.0%`.
- **[`TongLiu678/borrow-federated-llm`](https://github.com/TongLiu678/borrow-federated-llm)** — Cross-OS federated LLM serving runtime (`PyTorch MPS ↔ Pure Apple MLX Metal` over USB-C/LAN) featuring fixed-lease KV borrowing (`10.19×` TTFT speedup at `1024` tok), sampling-pushdown pipeline parallelism (`31.8×–55.3×` wire reduction), streaming INT8 PD disaggregation (`1.1 ms` KV tail wait), and zero-disk 14B OpenAI SSE serving.
- **[`TongLiu678/lean-cert-kit`](https://github.com/TongLiu678/lean-cert-kit)** — Zero-dependency Lean 4 certificate kernel, axiom hygiene gate, CLI auditor, and GitHub Action.

---

## Selected Publications

- Yang, J. et al., **Liu, T.** (3rd Author), *Advanced Materials*, 2025 ([DOI: 10.1002/adma.202400018](https://doi.org/10.1002/adma.202400018))
- **Liu, T.** et al. (First Author), *Frontiers in Marine Science*, 2021 ([DOI: 10.3389/fmars.2021.739683](https://doi.org/10.3389/fmars.2021.739683))
- Preprint: [`arXiv:2410.22786`](https://arxiv.org/abs/2410.22786)
