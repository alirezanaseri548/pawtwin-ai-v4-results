# PawTwin AI v4 — Evaluation Artifacts & Results

Reproducible evaluation artifacts, cross-validation metrics, SHAP feature importance summaries, and out-of-fold predictions for **PawTwin AI v4** (PetFinder.my - AI Fur Good Hackathon).

## Included Artifacts (`results/`)
- `benchmark.csv` — Model comparison benchmark
- `fold_metrics.csv` & `untuned_folds.csv` — Per-fold cross-validation metrics
- `tuning.csv` — Hyperparameter tuning summary
- `paired_brier.csv` — Paired Brier score calibration comparison
- `shap_global.csv` & `shap_per_fold.csv` — Global and per-fold SHAP feature importance
- `sent_coverage.csv`, `photo_coverage.csv`, `meta_coverage.csv` — Feature coverage statistics
- `private_oof.csv` — Out-of-fold predictions
- `replay.csv` — Replay evaluation summary
- `manifest.json` — Artifact manifest

## Links
- **Kaggle Public Deployable Model:** https://www.kaggle.com/code/alirezanaseri548/pawtwin-public-deployable-model
- **Kaggle Writeup:** https://www.kaggle.com/competitions/petfinder-ai-fur-good/writeups/pawtwin-ai-v4-data-driven-fundraising-for-petfind
