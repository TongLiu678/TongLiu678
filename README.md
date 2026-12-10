# Tong Liu (刘通)

Ph.D. Candidate, CAS NCNST · M.Eng., Tsinghua University  
Research & Engineering Focus: **LLM Inference Systems (KV Cache & Offloading)** · **Formal Verification (Lean 4)** · **AI Chip & Compute-in-Memory Co-Design**  
Email: `lt20@tsinghua.org.cn`

---

## Upstream Open-Source Contributions

| Repository | PR | Summary | Status |
|---|---|---|---|
| **vllm-project/vllm** | [#72328](https://github.com/vllm-project/vllm/pull/72328) | Multi-owner shared-prefix running-T1 eviction ordering, DFS cycle isolation & `O(1)` owner-iterator resume in `ARCCachePolicy` | **Merged** |
| **vllm-project/vllm** | [#72419](https://github.com/vllm-project/vllm/pull/72419) | Partial-tail & unconfirmed bridge-chunk `HIT_PENDING` KV event residency in `OffloadingEventsTracker` (first-pass, 0 revisions) | **Merged** |
| **vllm-project/vllm** | [#73298](https://github.com/vllm-project/vllm/pull/73298) | Flush uncollected `_pending_store_results` in `ServerRole.close()` & `P2PSession.poll()` abort drain | **Open** |
| **LMCache/LMCache** | [#7236](https://github.com/LMCache/LMCache/pull/7236) | Promote `B1`/`B2` ghost-hit keys to `T2` on reservation in `ARCEvictionPolicy` (first-pass, 0 revisions) | **Merged** |
| **LMCache/LMCache** | [#7235](https://github.com/LMCache/LMCache/pull/7235) | Skip `_locked_keys` in `NativeConnectorL2Adapter.delete` (linked tracking issue [#7307](https://github.com/LMCache/LMCache/issues/7307)) | **Approved** (All CI Green) |
| **LMCache/LMCache** | [#7358](https://github.com/LMCache/LMCache/pull/7358) | Abort inner L2 store and reclaim L1 staging when `SerdeL2AdapterWrapper` temp transition fails | **Open** |
| **sgl-project/sglang** | [#55857](https://github.com/sgl-project/sglang/pull/55857) | Exact restorable-prefix set intersection in `batch_exists_v2` across all six L3 HiCache backends | **Open** |
| **sgl-project/sglang** | [#56886](https://github.com/sgl-project/sglang/pull/56886) | Fix EIC `_batch_exists_impl` fallthrough, `None` outcome crash, empty-batch return values & `generic_batch_set` status | **Open** |

---

## Featured Public Repositories

- **[`TongLiu678/review-gate`](https://github.com/TongLiu678/review-gate)** — Executable-witness **SRM × CPS** PR review gate, GitHub review-triplet miner (`105` hydrated triplets across `vllm` / `sglang` / `LMCache`), chronological replay benchmark (`97.1%` escalation recall, $F_{0.5} = 0.705$; live 3-arm ablation `75.0%` recall, `0.0%` clean-control FPR, `-49.8%` latency), MCP stdio server, and composite GitHub Action.
- **[`TongLiu678/LeanPolar-release`](https://github.com/TongLiu678/LeanPolar-release)** — Lean 4 / Mathlib formalization of classical polarization optics and proof-carrying interval certificates.

---

## Selected Publications

- Yang, J. et al., **Liu, T.** (3rd Author), *Advanced Materials*, 2025 ([DOI: 10.1002/adma.202400018](https://doi.org/10.1002/adma.202400018))
- **Liu, T.** et al. (First Author), *Frontiers in Marine Science*, 2021 ([DOI: 10.3389/fmars.2021.739683](https://doi.org/10.3389/fmars.2021.739683))
- Preprint: [`arXiv:2410.22786`](https://arxiv.org/abs/2410.22786)
