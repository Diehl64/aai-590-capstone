# Acoustic model evidence

Acoustic drone-sound detection is evaluated on its own. The DADS recordings are not synchronized with the RF, radar, or thermal sets, so a later replay that pairs their rows is simulated and is not a measured fusion result.

CNN-Tuned was trained on Google Colab with an A100 GPU. The acoustic packages are `torch`, `datasets`, `optuna`, `scipy`, and `joblib`, listed in [`requirements-training.txt`](../requirements-training.txt). Each recording stays in one split. The file list is [`data/acoustic-file-splits.csv`](../data/acoustic-file-splits.csv) (`group_id`, `split`): 125,527 train, 26,898 validation, and 26,900 test files.

The selected model is CNN-Tuned, run C of the small spectrogram CNN. It was trained on rewindowed one-second log-mel windows. Run C keeps the trial chosen on validation only, then applies temperature scaling fit on clean validation. The exported model version is `cnn-tuned-epoch-5-temperature-1.000`. Temperature is 1.000, so the scaled score matches the raw score. In [`data/model-outputs/acoustic-cnn-tuned-test-outputs.csv`](../data/model-outputs/acoustic-cnn-tuned-test-outputs.csv) the `score` and `calibrated_score` columns are the probability of the predicted class. A second export of this same run differs only from the fourth decimal place of those scores. Labels and the other columns match, so this is the copy that is kept.

## Clean operating point

The drone decision uses threshold **0.344**, the 1% false-alarm point chosen on clean validation and applied once to the rewindowed test windows. The handoff export recomputed that same rule as 0.343736. The test set has 57,015 windows (28,681 drone, 28,334 no drone).

| Windows | Recall | False-alarm rate | F1 | ROC-AUC |
| --- | ---: | ---: | ---: | ---: |
| All 57,015 | 0.996 | 0.012 | 0.992 | 0.999 |
| Full-length drone windows | 0.977 | 0.012 | 0.951 | 0.997 |

Clean recall over files, rather than windows, has a 95% interval of 0.994 to 0.998. Full-length windows are the clips that already filled the one-second window. Originally short windows are reported with the padding check below.

The comparison table and that interval are in [`results/acoustic/cnn_v2_eval.csv`](../results/acoustic/cnn_v2_eval.csv) and [`results/acoustic/cnn_v2_eval.json`](../results/acoustic/cnn_v2_eval.json). The five validation trials are in [`results/acoustic/cnn_v2_optuna.csv`](../results/acoustic/cnn_v2_optuna.csv). The CNN-Tuned counts behind the table above are in [`results/acoustic/cnn_tuned_metrics.csv`](../results/acoustic/cnn_tuned_metrics.csv). `cnn_v2_eval.csv`, `cnn_v2_eval.json`, and `cnn_tuned_metrics.csv` were saved from the notebook’s printed output and are rounded to three decimals.

- [`results/acoustic/cnn_v2_clean.png`](../results/acoustic/cnn_v2_clean.png)
- [`results/acoustic/cnn_tuned_confusion.png`](../results/acoustic/cnn_tuned_confusion.png)
- [`results/acoustic/cnn_tuned_roc.png`](../results/acoustic/cnn_tuned_roc.png)

## Noise, kept separate from the clean result

Noise is an ESC-50 outdoor and mechanical mix (rain, sea waves, wind, thunderstorm, engine, train, helicopter, airplane, crackling fire, chainsaw), added only at test time. The clean-validation threshold stays fixed. Helicopter, airplane, and engine can sound like a drone, so a higher false-alarm rate at low SNR can be the added clip. License and citation are in [`results/acoustic/noise_robustness.json`](../results/acoustic/noise_robustness.json).

**Full-length recall is the noise headline.** A short window padded with digital zeros gives the model a silent tail, so overall recall mixes that cue with the sound.

For CNN-Tuned, fold-5 noise on the rewindowed test windows, still at 0.344:

| SNR | Full-length recall | False-alarm rate on all no-drone windows |
| --- | ---: | ---: |
| 20 dB | 0.971 | 0.014 |
| 10 dB | 0.949 | 0.020 |
| 5 dB | 0.901 | 0.028 |
| 0 dB | 0.775 | 0.047 |
| −5 dB | 0.518 | 0.071 |

The 95% file interval for full-length recall at 20 dB is 0.951 to 0.983. Overall recall stays higher than full-length recall because the originally short windows remain easy after the tail is filled with quiet background. Those CNN-Tuned noise rows are in [`results/acoustic/cnn_tuned_metrics.csv`](../results/acoustic/cnn_tuned_metrics.csv) and [`results/acoustic/cnn_v2_eval.csv`](../results/acoustic/cnn_v2_eval.csv).

- [`results/acoustic/cnn_v2_recall_vs_snr.png`](../results/acoustic/cnn_v2_recall_vs_snr.png)
- [`results/acoustic/cnn_v2_recall_by_length.png`](../results/acoustic/cnn_v2_recall_by_length.png)
- [`results/acoustic/cnn_v2_steps.png`](../results/acoustic/cnn_v2_steps.png)
- [`results/acoustic/cnn_tuned_noise_summary.png`](../results/acoustic/cnn_tuned_noise_summary.png)

The earlier check on the three saved models, trained on zero-padded windows, is the committed noise table. At 20 dB their full-length recall is 0.991 (transformer), 0.936 (CNN), and 0.912 (forest), while recall on the padded drone windows falls to 0.186, 0.357, and 0.012. That gap is why the headline is the full-length number. Tables and figures:

- [`results/acoustic/noise_robustness.csv`](../results/acoustic/noise_robustness.csv)
- [`results/acoustic/noise_robustness_by_padding.csv`](../results/acoustic/noise_robustness_by_padding.csv)
- [`results/acoustic/recall_vs_snr.png`](../results/acoustic/recall_vs_snr.png)
- [`results/acoustic/recall_vs_snr_by_padding.png`](../results/acoustic/recall_vs_snr_by_padding.png)

## Padding and the partial-window caveat

On the original test split, 24,341 of 28,681 drone windows are zero-padded (84.9%) and 47 of 28,334 no-drone windows are zero-padded (0.2%). A classifier that sees only the padded flag has test ROC-AUC 0.924. Counts, the flag scores, and the figure:

- [`results/acoustic/padding_counts.csv`](../results/acoustic/padding_counts.csv)
- [`results/acoustic/padding_baseline.json`](../results/acoustic/padding_baseline.json)
- [`results/acoustic/padding_roc.png`](../results/acoustic/padding_roc.png)

The three saved models were not retrained on that check. Their clean scores are partly the zero tail, so a short clip is not evidence that the model heard a drone for the whole second. CNN-Tuned is the later model: short tails were rewindowed with low-level background before training, and the metrics above are on those rewindowed windows. Full-length recall remains the number to quote when the claim is about the sound rather than the tail.

**Fill source.** The tails of originally short windows were filled with training no-drone audio in every split. To check whether CNN-Tuned relies on that audio, section 15.2 rebuilt only the validation and test short windows with two fills that contain no training audio: no-drone windows from the same split (never the same file), and synthetic pink noise. It then rescored run C without retraining and recomputed the 1% threshold on validation for each fill. The thresholds were 0.3437 (original), 0.3442 (same-split) and 0.3437 (pink noise). Full-length results did not change (recall 0.977, false-alarm rate 0.012). Originally short recall stayed 1.000 under every fill, and their false-alarm rate fell from 0.170 to 0.149, so the training-audio fill did not inflate the results. Only 2 of 57,015 test labels change with the same-split fill, none of them full-length, so the handoff CSV is kept. Originally short windows remain easy for a different reason, the partial-window cue described above, so full-length recall stays the headline. Results: [`results/acoustic/fill_source_check.csv`](../results/acoustic/fill_source_check.csv) and [`fill_source_check.json`](../results/acoustic/fill_source_check.json).

## Training curves

The figure is [`results/acoustic/cnn_loss_curves_baseline_vs_tuned.png`](../results/acoustic/cnn_loss_curves_baseline_vs_tuned.png). Each panel has its own loss scale, and each curve comes from a committed history file.

The left panel is the section 8 baseline CNN: 20 epochs of train loss and validation loss in [`results/acoustic/cnn_baseline_training_history.csv`](../results/acoustic/cnn_baseline_training_history.csv). The same file also has validation accuracy, validation ROC-AUC, and validation drone F1. `kept` marks an epoch that improved the validation ROC-AUC checkpoint. The Drive copy of this history is not in the repo, so these rows were taken from the printed section 8 output in [`notebooks/acoustic_drone_detection.ipynb`](../notebooks/acoustic_drone_detection.ipynb). The kept checkpoint is epoch 19.

The right panel is a re-run of the selected CNN-Tuned settings, logged in section 15.3. The original run C search kept only each trial's best epoch in [`results/acoustic/cnn_v2_optuna.csv`](../results/acoustic/cnn_v2_optuna.csv) (trial 1 won at epoch 5, objective 1.972), so the per-epoch curve was not saved with that search. Section 15.3 trained trial 1 once more, for all 8 epochs, with the same seed, cosine schedule, masking, class weights, and noise settings. The rows are [`results/acoustic/cnn_tuned_training_history.csv`](../results/acoustic/cnn_tuned_training_history.csv): train loss, clean validation loss, noisy validation loss, clean ROC-AUC, noisy recall at 1% false alarm, their sum (`val_objective`), and seconds. Settings, seed, the Tesla T4, and the comparison are in [`results/acoustic/cnn_tuned_training_history.json`](../results/acoustic/cnn_tuned_training_history.json).

The re-run reproduces the selection. Its best epoch by `val_objective` is epoch 5 at 1.969, next to the original epoch 5 at 1.972. The difference is 0.003. The reported checkpoint remains `models/spectrogram_cnn_v2_run_c.pt`. The re-run weights, saved separately, are not that checkpoint.

Two limits belong with the figure. The baseline was validated on zero-padded windows and CNN-Tuned on rewindowed windows, so compare the shape of the curves rather than the loss values. The tuned training loss includes ESC-50 noise on about 56% of windows. Both runs use class-weighted cross-entropy, with batch size 64 and a 20-epoch schedule for the baseline, and batch size 32 and an 8-epoch cosine schedule for CNN-Tuned.

Run A, between those two, is in [`results/acoustic/cnn_run_a_training_history.csv`](../results/acoustic/cnn_run_a_training_history.csv): 20 printed epochs of train loss and validation ROC-AUC, with no validation loss, so it is not drawn in the figure.

## Source and site

DADS has no source or site label, so these acoustic scores do not measure generalization to a new site. That limit is required for the acoustic handoff in [`docs/model-output-handoff.md`](model-output-handoff.md).
