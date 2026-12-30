# Idea Summary (PaperOrchestra input)

> **DRAFT — pending experimental results.** Prepared 2026-12-30 while the scaled pipeline is still running on both datasets. No result numbers are stated here; quantitative claims must be filled in from the verified result files before any PaperOrchestra run.

## Working title

Fuzzy Colour Membership Maps as Interpretable CNN Inputs for Mineral and Thin-Section Image Classification, with Cluster-Level Kernel SHAP Attribution

## Problem

Automated mineral and thin-section classification with CNNs typically feeds raw RGB images to large pretrained networks. This works within a single collection but is vulnerable to acquisition shift, gives the petrographer no vocabulary for why a prediction was made, and has been shown to sometimes rely on irrelevant features such as cracks, cements, and scale bars. Handcrafted colour/texture features are interpretable but limited. The idea is to insert a structured, named, soft representation between the image and the network: per-pixel fuzzy memberships over colour prototypes in a perceptual colour space.

## Method

1. **Colour space.** Images are resized to 224×224 and converted from RGB to CIELAB, so that clustering distances approximate perceptual colour differences and lightness is separated from chromaticity.
2. **Fuzzy colour clustering.** Pixel colours sampled from training images only are clustered with fuzzy mechanisms. Five mechanisms are compared under identical conditions: FCM, kernel FCM (KFCM, RBF kernel), possibilistic-fuzzy C-means (PFCM), fuzzy local information C-means (FLICM, spatial neighbourhood factor), and Gustafson–Kessel FCM (GK-FCM, adaptive Mahalanobis norms). The number of clusters K is compared at 10, 20, and 30 for FCM, and the best K is carried into the mechanism comparison. Cluster validity (partition coefficient, Xie–Beni and related indices) and membership-map quality are reported alongside downstream accuracy.
3. **Membership-map CNN.** Each image is transformed into a K-channel membership map, where channel k is the per-pixel membership in colour cluster k. A small CNN (convolutional blocks, global pooling, dropout, softmax over classes) is trained on random crops of these maps with flip/rotation augmentation, early stopping on validation data. Hyperparameters are selected by randomized search; final performance is estimated over repeated runs with mean, standard deviation, per-class metrics, confusion matrices, and t-tests against chance.
4. **Cluster-level Kernel SHAP.** For at least three test images of every class, each colour cluster is treated as a player in a cooperative game. Masking a cluster replaces its membership channel with the training-set mean and renormalizes; Kernel SHAP estimates each cluster's contribution to the predicted-class probability. Additivity is checked numerically. Class-by-cluster mean SHAP profiles, top clusters per class, and within-class versus between-class attribution similarity are reported statistically, so explanations are statements about named colour prototypes (displayed as swatches), not anonymous pixels.

## Theoretical basis

- Fuzzy memberships represent gradual colour transitions (grain boundaries, interference colours, thickness variation) as mixtures instead of forced hard assignments, preserving uncertainty that hard quantization discards.
- LAB distances give prototypes and memberships perceptual meaning, which is what makes cluster-level attribution interpretable to a human expert.
- The mechanism comparison tests distinct inductive biases: spherical clusters (FCM), kernel-induced non-spherical structure (KFCM), outlier-robust typicality (PFCM), spatial coherence (FLICM), and ellipsoidal cluster shapes (GK-FCM).
- Shapley attribution over a small number of named players (K clusters) is computationally feasible exactly where pixel-level attribution is not, and its additivity and stability across same-class images can be verified rather than assumed.

## Datasets

- VyasAI Thin_Section_Dataset: 19 classes, with its own train/validation/test splits.
- scidb_data: 8 mineral classes, with its own train/test split (validation carved from train for model selection in the scaled run; to be stated honestly in the paper).
- The full pipeline runs separately on each dataset. No cross-dataset final testing.

## Expected contributions (to be confirmed by results)

1. Evidence on whether fuzzy LAB membership maps are an effective CNN input representation for mineral/thin-section classification, and how K affects it. [PENDING RESULTS]
2. A controlled comparison of five fuzzy mechanisms as representation builders, judged by validity indices, map quality, and downstream classification jointly. [PENDING RESULTS]
3. A cluster-level Kernel SHAP analysis identifying which colour prototypes drive each class prediction, with statistical within/between-class comparison. [PENDING RESULTS]

## Known limitations to state in the paper

- Scaled experimental protocol relative to the original notebooks (fewer repeat runs and smaller crops) due to CPU-only compute; exact deviations to be listed from the run log.
- Modest dataset sizes relative to recent public benchmarks such as LITHOS and DeepCarbonate; no cross-laboratory generalization claim.
- Colour-based representation ignores polarization pairing (PPL/XPL) used by several prior studies; single-image colour and texture only.
- SHAP attributions explain the trained model under the chosen masking scheme; they are not causal claims about mineralogy.
