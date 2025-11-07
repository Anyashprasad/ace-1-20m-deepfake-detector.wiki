Welcome to the ace-1-20m-deepfake-detector wiki!

ACE Deepfake Detector — Version History & Bug Fix Log
ACE v1 → ACE v2.4

This document summarizes all key bug fixes, architecture improvements, and behavioral updates made across the ACE (Adaptive Confidence Engine) model series, from ACE v1 to the latest ACE v2.4.

✅ ACE v1.0 — Initial Release

Problems identified:

Weak face detection (Haarcascade).

Poor temporal consistency on videos.

Threshold was fixed (0.5), causing overconfident misclassifications.

Model performed well on training distribution but failed on domain shift.

No calibration and no adaptive decision-making.

✅ ACE v1.2 — Stability Patch

Fixes:

Replaced Haarcascade with MTCNN.

Fixed grayscale/BGR mismatch in preprocessing.

Normalized all input images to Xception preprocess_input.

Effects:

Better detection on non-frontal faces

Reduced false negatives

✅ ACE v1.5 — Dataset Handling Fix

Fixes:

Corrected label inversion bug for custom datasets.

Fixed mixed-up path loader (REAL → FAKE swap).

Added automatic folder sanity checks.

Effects:

Correct labels during training

Stable performance across dataset splits

✅ ACE v2.0 — Major Upgrade

New features:

Added Hybrid Pooling for video:
score = 0.6 * max + 0.4 * mean

Added basic adaptive threshold shift based on score distribution.

Improved face cropping fallback for failed detections.

Effects:

Huge jump in temporal robustness

Smoother predictions on noisy frames

✅ ACE v2.1 — FP/TP Drift Patch

Fixes:

Video pipeline was oversampling early frames → fixed.

Added uniform frame sampling instead of sequential reading.

Effects:

Stable predictions across different video lengths

Reduced bias toward action-heavy segments

✅ ACE v2.2 — Better Domain Handling

New:

Added optional micro-calibration using a small set of real frames.

Added automatic search for .mp4, .mov, .avi.

Fixes:

Fixed frame extraction bug where frames dropped to zero for short clips.

✅ ACE v2.3 — Balanced Training Release

New major model:

Trained on:

140K Real & Fake Faces Dataset (Mendeley)

FF++ (FaceForensics++) Cropped Faces

Balanced sampler

Frozen BatchNorm to avoid domain collapse

Effects:

Much better generalization across synthetic methods

More stable logits

✅ ACE v2.4 — Unified Improved Model (Final)

New features & fixes:

Full fine-tuning on 140K + FF++ combined (face-cropped).

Improved augmentation (flip, contrast, brightness).

Increased robustness to lighting changes.

Bug fix: early stopping now uses correct metric (val_auc).

Fixed class polarity inversion (final model now uses correct REAL=0, FAKE=1).

Better calibration (implicitly via balanced training).

Improved video testing script with clean API.

Effects:

High accuracy on both still images and videos

No more polarity confusion

Strong performance on unseen deepfake methods

✅ Citation

If you use ACE or this work, please cite:

140K Real & Fake Faces (2025)

Islam, Md Raisul; Rakib, Md. Aminul Islam; Sahin Afridi, Arafat; Islam, Mohammad Monirul (2025),
“Comprehensive Deepfake Detection Dataset: Real and Synthetic Frames from Roop and Akool AI Technologies”,
Mendeley Data, V1, doi: 10.17632/pdcp9mjy3z.1

FaceForensics++ (2019)

Rössler, A., Cozzolino, D., Verdoliva, L., Riess, C., Thies, J., & Nießner, M.
FaceForensics++: Learning to Detect Manipulated Facial Images, ICCV 2019.