# Project management plan

This repository follows the Group 1 plan submitted for Assignment 2.1.2. The plan's scope was revised on 2026-11-01 to add acoustic modeling after the team identified completed acoustic-model work. This document is the source of truth for current scope, dates, ownership, and review.

## Scope

The capstone evaluates RF intrusion classification, 77 GHz FMCW radar classification, thermal/vision feasibility for drone detection, and acoustic drone-sound detection. The radar classifier uses signal-magnitude inputs; these are not calibrated micro-Doppler features. The source datasets are not synchronized. Multisensor work is therefore limited to an evidence-based comparison and explicitly simulated local replay with mandatory human review; it does not claim measured real-time sensor fusion or combined detection accuracy.

## Workflow

GitHub Projects is the team Kanban board. Work moves from **To do** to **In progress**, **Review**, and **Done**. A task is done only after the assigned reviewer records feedback and the owner resolves it.

## Schedule and ownership

| No. | Project section | Owner window | Review window | Owner | Reviewer |
| ---: | --- | --- | --- | --- | --- |
| 1 | Introduction and scope | Oct 19–23 | Oct 24–25 | All | Jacob |
| 2 | Management plan and GitHub Project | Oct 26–30 | Oct 31–Nov 1 | Tony | Jacob |
| 3 | Radar data audit, cleaning, EDA, and data summary | Nov 2–6 | Nov 7–8 | Mostafa | Jacob |
| 4 | Literature review and methods decisions | Nov 2–12 | Nov 13–15 | Jacob | Tony |
| 5 | RF v4 versus v5 evaluation and error analysis | Nov 9–13 | Nov 14–15 | Mostafa | Tony and Jacob |
| 6 | Radar model evaluation and limitations | Nov 9–13 | Nov 14–15 | Tony | Mostafa and Jacob |
| 7 | Thermal vision data and model feasibility | Nov 9–13 | Nov 14–15 | Jacob | Tony |
| 8 | Acoustic model evidence and robustness review | Nov 9–13 | Nov 14–15 | Mostafa | Tony and Jacob |
| 9 | Data leakage, split integrity, and metric checks | Nov 16–18 | Nov 19 | Mostafa | Tony and Jacob |
| 10 | Ethics, limitations, and project risks | Nov 16–18 | Nov 19 | Tony | Jacob |
| 11 | Multisensor comparison and local replay | Nov 16–21 | Nov 22 | Mostafa | Tony and Jacob |
| 12 | Methodology and limitations report sections | Nov 16–21 | Nov 22 | Jacob | Tony |
| 13 | Results, error analysis, and figures | Nov 23–26 | Nov 27 | Tony | Mostafa and Jacob |
| 14 | Repository setup and reproducibility check | Nov 23–26 | Nov 27 | Mostafa | Jacob |
| 15 | Full report draft and integration | Nov 23–28 | Nov 29 | Jacob | Tony and Mostafa |
| 16 | Final report and source/claim review | Nov 30–Dec 1 | Dec 2 | All | Tony, Mostafa, and Jacob |
| 17 | Slides, rehearsal, and presentation recording | Dec 2–4 | Dec 5 | All | Tony, Mostafa, and Jacob |
| 18 | Playback check, final repository review, and submission | Dec 6 | Dec 6 | Tony submits | Mostafa and Jacob |

## Current execution status (2026-11-28)

This snapshot describes `main` through commit `fcf26ea`. PR #57 is merged; its coordination-agent run, decision logs, and fixed-rule-versus-cascade comparison are committed. They describe simulated software behavior on reused, unsynchronized saved outputs, not detection performance or measured sensor fusion. The documented 84-test run was on the PR #57 head; rerun and record the suite at the final submission commit. Pending team reviews and deliverables are not treated as complete.

| Project area | Repository status | Remaining action |
| --- | --- | --- |
| Management plan and GitHub Project | Plan, issues, and review workflow are committed. | Jacob records review feedback. |
| Radar audit and data summary | Audit, measurement-disjoint split, baseline, CNN, metrics, tests, report figures, error analysis, and held-out output handoff are committed. | Record reviewer feedback and retain the documented session/subject/target-overlap limitation in the report. |
| RF v4 versus v5 | PR #54 is merged: comparison evidence, 2,400 held-out outputs, selected configuration, validation threshold/calibration, class semantics, and exact-duplicate sensitivity are committed. | Review the RF cue and score handling in replay/agent integration. Preserve the Benign-to-Machine trade-off, earlier exploratory test exposure, exact duplicates, and unknown recording/session overlap in report claims. No retraining is required for handoff. |
| Radar evaluation and limitations | Validated 11,050-row held-out output handoff, report figures, and error analysis are committed. | Obtain reviewer feedback. |
| Thermal/vision feasibility | The 2,631-row Dataset 2 baseline handoff, full pipeline, four held-out experiments, EDA, and source-specific error panels are committed through PR #58. | Confirm Dataset 1 access/reuse terms, review experiment controls and figures, then approve which results may enter the final report. |
| Acoustic evidence and robustness | Optimized CNN-Tuned comparison, controlled-noise/padding/fill-source checks, figures, and 57,015 held-out outputs are committed. The documented clean-validation operating threshold is 0.344. | Record reviewer feedback and retain the full-length-window headline, padding caveat, and unavailable source/site labels in the report. |
| Local replay | Main includes 25 explicitly simulated four-sensor saved-output scenario records, including one repeated evidence combination. All four handoffs are committed. The separate placeholder runner has five development cases. | Retain the RF cue semantics. Every case remains simulated and requires human review; scenario count is not a performance metric. |
| Coordination-agent comparison | PR #56 and PR #57 are merged. The interface, replay run, decision logs, tests, and fixed-rule-versus-cascade comparison are committed. Three of 25 simulated records show early stopping hiding a later conflict; the cascade averages 2.36 sensors versus 4. These reused records are not independent trials or performance metrics. | Carry the comparison and conflict-masking limitation into the report and slides. Keep the radar 0.60 floor labeled as a development placeholder. |
| Report and presentation preparation | The report outline, claims/evidence matrix, radar methodology/results source, presentation outline, and cross-model review are committed. A 13-slide PPTX draft with presenter assignments and notes exists outside the repository; it is not on `main`. No complete report source is recorded on `main`. | Integrate and review the full report; align the deck with final evidence and share a team-accessible copy. Recording and playback check remain. |

Week 6 is **November 23–29**. Results/figures and the agent comparison are committed. The integrated full report draft is scheduled for November 28, with team review November 29; no complete report source is recorded on `main` in this snapshot. The 84-test run was reported on the PR #57 head, and the full suite still needs to be rerun and recorded at the final submission commit. Any outstanding reviews from earlier weeks remain tracked in Issues #23–26. Week 7 remains November 30–December 6 for final review, presentation, and submission.

## Weekly status snapshot

Status meaning: ✅ Complete requires committed and documented evidence; 🟡 In progress or In review means implementation, integration, or signoff remains; ⬜ Not started means no implementation artifact is recorded. Component evidence can be committed while the broader task remains in review.

| Project area | Status | Committed evidence | Next action |
| --- | --- | --- | --- |
| Scope and project plan | ✅ Complete | Scope, schedule, risks, ethics, and limitations are documented. | Record team review feedback. |
| Radar audit and model | ✅ Complete | Audit, grouped split, baseline, RadarCNN, metrics, figures, error analysis, and 11,050 held-out outputs are committed. | Record reviewer feedback and integrate into the report. |
| Thermal-IR | 🟡 In review | Full pipeline, four experiments, error panels, and the 2,631-row Dataset 2 handoff are committed. | Confirm Dataset 1 access/reuse terms, complete team review, and approve final report claims. |
| RF v4 versus v5 | 🟡 In review | Comparison, validation-selection/calibration evidence, duplicate sensitivity, and 2,400 held-out outputs are committed. | Review integration semantics and final claims; Machine remains a cue requiring corroboration and operator review. |
| Acoustic | 🟡 In review | Baselines, optimized comparison, robustness checks, metrics, figures, and 57,015 held-out outputs are committed. | Record review and carry the padding/source-site limitations into the report. |
| Simulated replay | ✅ Complete | Twenty-five four-sensor saved-output cases and five separate placeholder cases are committed; all four output handoffs are available. | Preserve simulated labels, mandatory human review, and the distinction from a performance evaluation. |
| Coordination agent | ✅ Complete in repository | Interface, replay run, decision logs, tests, and fixed-rule comparison are committed. Three simulated cases expose early-stop conflict masking; the comparison is not a performance evaluation. | Preserve the finding and limitations in the report and presentation; retain the radar 0.60 floor as a development placeholder. |
| Literature and methods | 🟡 In progress | Report outline, claims matrix, radar methods/results, and modality documentation exist. | Complete the literature/methods sections and record review; issue closure alone does not demonstrate signoff. |
| Leakage and integrity review | 🟡 In progress | Modality split checks and RF duplicate sensitivity are committed. | Complete and record cross-model review of split integrity, preprocessing, metrics, and unresolved limits. |
| Full report | 🟡 In progress | Outline, claims matrix, and radar methods/results provide source material; no complete report source is recorded on `main`. | Integrate the draft by November 28 and review November 29. |
| Slides and recording | 🟡 In progress | A 13-slide PPTX draft with presenter notes and visuals was prepared outside the repository; no team-accessible copy or recording is recorded on `main`. | Cross-check slides against the final report, share a team-accessible copy, rehearse, record, and playback-check during Week 7. |

This snapshot does not change the approved schedule or ownership. The replay remains explicitly simulated, and it does not establish measured real-world sensor fusion or combined accuracy.

## Risks and controls

| Risk | Control |
| --- | --- |
| Unsynchronized datasets | Do not claim measured sensor fusion; compare model outputs and use local replay only. |
| Data leakage or invalid splits | Validate source splits, target overlap, preprocessing, and test isolation before reporting metrics. |
| Thermal labels or coverage are insufficient | Limit the work to feasibility analysis or a clearly labeled binary baseline; state the limitation. |
| Acoustic evaluation does not prove new-site performance | Preserve recording-level splits, document source/site limitations, and avoid claims beyond the evaluated dataset. |
| Late integration or report overload | Draft methods and limitations in Week 5 and results/report sections in Week 6; reserve Week 7 for review and presentation. |
| Ethical or operational overclaim | Frame outputs as decision support, document false-positive/false-negative tradeoffs, and retain a limitations section. |

## Presentation and submission

A 13-slide presentation draft with presenter notes and visuals was prepared on November 28 outside the repository. The team will review and share a team-accessible copy, complete slides by December 4, record by December 5, verify playback, and submit by December 6. The presentation needs at least eight visualizations and at least two speaking minutes from each teammate. Tony is the designated final-submission lead.
