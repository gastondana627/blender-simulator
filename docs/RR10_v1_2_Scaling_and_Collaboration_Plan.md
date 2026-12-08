# RR-10 `v1.2` Scaling & Collaboration Plan (Draft)

- **Status:** Draft for NASA OSDR AWG Thread `#4569` review (no `v1.2` code started yet)
- **Date:** December 2026
- **Frozen `v1.1.1` Baseline DOI:** `10.5281/zenodo.24587171` (Concept DOI: `10.5281/zenodo.24439496`)
- **Participants:** Gaston Jay Dana ([ORCID `0009-0007-1011-860X`](https://orcid.org/0009-0007-1011-860X)) & Omar Rafael Perez Gallardo, OMROS LAB ([ORCID `0009-0008-8328-6978`](https://orcid.org/0009-0008-8328-6978))
- **Open Discussion Thread:** [NASA OSDR AWG Discourse Thread #4569](https://awg.osdr.space/t/can-frontier-llms-accurately-interpret-spaceflight-biology-rr-10-benchmark-interactive-3d-viewer/4569)

---

## 1. `v1.1.1` Baseline (Closed)

`v1.1.1` (`10.5281/zenodo.24587171`, Concept DOI `10.5281/zenodo.24439496`, `blender-simulator` commit `080a4c1`) is frozen and archived as our starting baseline. It covers `5,630` canonical items (`2,815` multi-study fragility traps paired 1:1 with `2,815` concordant controls across `11` exact `organism::tissue` contexts, `34` NASA OSDR studies, and `11,711` provenance rows; canonical SHA-256 `92915008e0431549ff0f7572f8436cf3bd8c3f416050f9dd127423080114785c`). All 10 supplied closed-book model run outputs were reproduced bit-for-bit by OMROS LAB and evaluated against a 10,000-permutation shuffled-pair null, confirming that full-corpus neutral closed-book runs sit within the null range (`PDR ~0.5%-10.4%`) and that prompt-only caution drops control recall to `0%`. `OSDR_Chatbot` (commit `c4aa659`) already cites `10.5281/zenodo.24587171` and attributes OMROS LAB for the Directional Fragility Benchmark, PDR metric, and rules `EC-02` and `EC-03`.

---

## 2. `v1.2` Technical Scope & Kaggle Benchmark Scaling

`v1.2` focuses strictly on scaling reproducible evaluation and Kaggle Benchmark packaging on top of the verified `v1.1.1` contract (without adding unapproved third-party trajectory methods):

- **Evidence-Synthesis Track (Closing the `v1.1.1` Gap):** `v1.1.1` tested closed-book prompts only. In `v1.2`, we will add a provenance-reading / evidence-synthesis mode where models receive structured multi-study OSDR contrast evidence (`log2FC`, FDR *q*, and contrast orientation) so we can measure whether grounded evidence lifts Paired Directional Robustness (PDR) above the 10,000-permutation shuffled-pair null.
- **Multi-Model & Optional Corpus Expansion:** Scale full-corpus runs (both neutral closed-book and evidence-synthesis) across additional frontier and open-weight models via Kaggle Model Proxy beyond the 3 `v1.1` full-corpus baselines (`openai/gpt-oss-120b`, `google/gemini-3.5-flash-lite`, and `openai/gpt-5.4-nano-2026-03-17`). Any expansion to newer post-September 2026 clean OSDR differential expression tables will follow OMROS LAB's exact `EC-02` and `EC-03` confound/orientation rules and only happen if agreed in Thread `#4569` before freezing the `v1.2` corpus.
- **`kaggle-benchmarks` (`kbench`) Task Packaging:** Graduate the local `@kbench.task` adapter (`kbench_adapter.py`) and private offline Kaggle scorer (`gastondana/rr10-full-v1-1-private` + `gastondana/rr10-v1-1-kaggle-scorer-private`) into a clean, versioned `kaggle-benchmarks` task using `# %%` cell format and Kaggle Model Proxy. Raw canonical corpus rows stay strictly private until explicit OSDR/OMROS LAB redistribution sign-off, while the synthetic smoke fixture and aggregate schema remain public.
- **Deterministic Harness & Public Contract Updates:** Keep `temperature=0`, pinned model slugs, strict 3-label JSON-enum parsing (`upregulated` / `downregulated` / `indeterminate`), automated local-to-Kaggle parity verification, and updated public aggregate exports (`rr10_v1_2_public_summary.json` and `rr10_guardrail_contract.json`) gated by `scripts/check_public_boundary.py`.

---

## 3. Validation Plan (Simple Checklist)

Before tagging `v1.2` or calling any result final, every item below needs to pass:

- [ ] **Corpus & Schema Gate:** Canonical corpus passes `validate.py` (`0` errors), canonical SHA-256 is recorded in `manifest_full.json`, and the dynamic pair denominator unit test (`test_pdr_2815_denominator.py`, updated if pair count changes) passes cleanly.
- [ ] **Deterministic Run Metadata:** Every model run logs exact model ID, provider/proxy route, prompt template hash, `temperature=0`, UTC start/end timestamps, parse-failure counts (`INVALID`), and schema version.
- [ ] **Independent Re-Scoring & Shuffled-Pair Null:** Raw per-item outputs (`predictions.jsonl`, `raw_audit.jsonl`, `SHA256SUMS`, and runner commit hash) are handed over for independent re-scoring via `score.py` and fixed-seed context-stratified **10,000-permutation shuffled-pair null** testing before reporting headline scores.
- [ ] **Local <-> Kaggle Parity & Public Boundary Check:** Bit-for-bit baseline verification passes across local and offline Kaggle execution (`verify_kaggle_parity.py`), and `scripts/check_public_boundary.py` passes with `0` leaks (zero raw item rows or provenance records in public git or public Kaggle artifacts).
- [ ] **Public Reproducibility Release:** Archived on Zenodo under Concept DOI `10.5281/zenodo.24439496`, updated aggregate JSONs and `OSDR_Chatbot` guardrail contract synced, and final commit hashes posted back to AWG Thread `#4569`.

---

## 4. Open-Science Credit & Workflow (CRediT-Style)

| Role / Track | Owner | Scope & Attribution |
| :--- | :--- | :--- |
| **Benchmark Design, Verification & Null Methodology** | **Omar Rafael Perez Gallardo** (OMROS LAB, ORCID `0009-0008-8328-6978`) | Canonical corpus design, `EC-02`/`EC-03` confound & orientation rules, `validate.py`/`score.py`, PDR metric, independent re-scoring, and 10,000-permutation shuffled-pair null analysis. |
| **Evaluation Engineering, Kaggle Scaling & Packaging** | **Gaston Jay Dana** (ORCID `0009-0007-1011-860X`) | Deterministic evaluation harness, `kaggle-benchmarks` task packaging, local-to-Kaggle parity checks, Orbiting Minds 3D/SVG viewer, machine-readable guardrail contract, and `OSDR_Chatbot` integration. |
| **New Model Evaluations & Replication Runs** | **Open to NASA OSDR AWG Contributors** | Independently verified model runs, prompt ablations, or replication bundles (credited by name and ORCID in release metadata and Zenodo contributors). |
| **Future Methodological Extensions** | **Proposed & Scoped Separately** | Any new scoring axis, domain extension, or external method is proposed and agreed publicly on Thread `#4569` before entering a tagged release. |

**Workflow Norm:** Keep all `v1.2` scope tweaks, verification notes, and sign-offs public on AWG Thread `#4569` (or linked GitHub issues) so provenance stays transparent for the whole group.
