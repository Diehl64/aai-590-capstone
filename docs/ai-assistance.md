# AI assistance record

Record assistance accurately and follow the instructor's policy. Review of this scaffold is still pending; do not imply a completed human review.

| Date | Tool | Assistance | Human review |
| --- | --- | --- | --- |
| 2026-10-20 | ChatGPT | Drafted repository scaffold, README, workflow documentation, course requirement mapping, and Git templates from supplied material | Pending team review |

For later work, record the affected files, how assistance was used, what the team changed, and how the result was verified. This log supplements any disclosure or citation required in the final report.

### 2026-10-21 — Radar audit preparation

ChatGPT prepared the radar-first decision update, candidate manifest entry, documentation audit, issue drafts, and notebook. Notebook JSON, Python cell syntax, and manifest structure were checked. At this preparation stage, real-data execution and human review were pending. This stage generated no experimental results and published no GitHub issues. The subsequent execution is recorded below.

### 2026-10-21 — Real radar audit

ChatGPT verified the published CC BY 4.0 license through the Zenodo API, downloaded and checksum-verified the dataset, and executed the notebook Python cells sequentially. Jupyter kernel startup was blocked; tables and plots were captured with a Python runner. ChatGPT prepared the results summary and updated setup/provenance documents. Team review, native Jupyter validation, and modeling remain pending.

### 2026-10-21 — Audit report correction and documentation update

ChatGPT checked the uploaded measurement CSV and corrected an overstatement in the report: 128 measurements span all three published splits; IDs 81 and 92 span only splits 1 and 3. All 130 span multiple splits. Tony uploaded the corrected report, and ChatGPT verified it against the repository CSVs. Setup and audit documentation were updated to distinguish completed Python execution from pending native Jupyter validation and team scientific review.

The team then ran the measurement-disjoint nearest-centroid baseline and a from-scratch RadarCNN on the checksum-verified dataset. The baseline and CUDA CNN metrics are recorded under `results/`; the CNN used PyTorch 2.11.0+cu128 on an NVIDIA RTX 5080. Review the split assumptions, labels, and remaining session/subject/target-overlap limitation before presenting these as team results.

### 2026-11-08 — Radar handoff, simulated replay, and documentation

ChatGPT assisted Tony with drafting the radar report-figure script, the saved-checkpoint held-out radar-output exporter, the partial real-output replay runner, and related repository documentation. ChatGPT also helped draft the ethics-and-limitations section and status updates.

Tony downloaded the official radar file from Zenodo, verified its published MD5 checksum, ran the saved RadarCNN checkpoint on the RTX 5080 without retraining, and confirmed that the regenerated test predictions matched the committed confusion matrix, accuracy, and macro F1. Tony validated the 11,050-row radar handoff CSV, ran the partial replay with committed radar and thermal outputs, and ran the repository’s 11 unit tests successfully.

The replay outputs remain explicitly simulated and require human review. Team review of remaining RF, acoustic, thermal, and coordination-agent evidence is still pending.

### 2026-11-15 — Thermal-IR error analysis and documentation

ChatGPT refactored the thermal error-panel utility so it can use each evaluation's saved decision categories and, where per-box predictions were not preserved, replay boxes only for the selected visual examples. It generated source-specific panels for the Dataset 1-only, transfer-learning, and balanced-joint evaluations, then checked the Dataset 1 and Dataset 2 license records against their primary source pages. ChatGPT also consolidated the thermal pipeline and baseline-evidence documentation and updated repository status/report-planning documents. Saved decisions and metrics remain unchanged; team review of the Dataset 1 access/reuse status and final report claims is pending.

### 2026-11-25 — Saved-output replay integration preparation

At Tony's request, Codex prepared a focused local integration from main `5fc4dca` and the existing RF replay PR #55. It retained optional two-/three-sensor operation, required an explicit RF input and manifest, added dataset-ID alias checks and RF source-ID integrity tests, regenerated the simulated replay artifacts, and updated stale status documentation. The existing three-sensor records and all four committed handoff CSVs were preserved. Models were not trained or refit; no raw datasets, weights, or training notebooks were added.

Codex ran the repository's 37 tests and the two-, three-, and four-sensor saved-output modes in the cloud workspace. It also checked the supplied 0.6 acoustic CSV as an explicit alternative, without selecting it as the final operating point. All scenarios retain simulated labels and human review. Tony authorized committing and publishing the focused review branch; teammate review is still required before merge. This record does not claim completed team scientific review or changes to the coordination-agent policy.


### 2026-11-28 — Capstone status refresh

Codex reviewed the repository at `main` commit `fcf26ea` and updated the README, project-management status, cross-model integrity review, final-report outline, and claims/evidence matrix to reflect the merged PR #57 agent run and the remaining integration work. It also refreshed the status descriptions on Issues #14, #18, and #24 and recorded that a 13-slide presentation draft with speaker notes was prepared outside the repository. No model, metric, threshold, or experiment result was changed, and no tests were run for these documentation-only edits. Teammate review remains pending.

### 2026-12-05 — Assignment 7.2 repository inventory

Codex checked the public repository at `main` commit `925041f` and added file-level descriptions for the ten notebooks, eighteen reusable Python source files, and eight Python test files to the root README. The status note now identifies the repository snapshot and dates the older project-status summary. Existing notebook PDF exports and Python files were organized into assignment-upload archives outside the repository. No source code, model outputs, metrics, thresholds, or notebook contents were changed. The attached PDFs were checked for file presence, page count, and extractable text; no tests were run. Team review of the README descriptions and submission contents is pending.
