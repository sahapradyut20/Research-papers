# Paper status — Fuzzy Colour Membership Maps as CNN Inputs for Mineral and Thin-Section Image Classification

**State after Writer response round 2 (section-wise fine-tune, appended to
`REVIEW.md`):** revised manuscript compiles clean (**31 pages**), experiments
still running, no number invented, not submittable until results +
confirmatory rerun + baselines exist. Not pushed to GitHub.

## What is done

- `main.tex` follows the flow/style of Dutta, Saha & Saha (2025),
  *Int. J. Biomedical Engineering and Technology* 48(3), 287–312
  (`reference_flow_paper.pdf`; structure/style only): front matter with marked
  placeholders; abstract **182 words** (counting method in `REVIEW.md`
  Writer response round 2) with headline accuracies `[RESULTS PENDING]` per
  dataset; 7 semicolon keywords; 1 Introduction (RQ1–RQ3 in encoded-CIELAB
  terms, falsification criteria cross-referred to Table 12); 2 Literature
  review (Table 1 survey + condensed thematic §2.1–§2.6 complementing it,
  -29% words in round 2; Dutta et al. treated in §2.4 and §2.5 as well as
  Table 1/§2.6); 3 Methodology (Figure 1 workflow, 3.1 pre-processing,
  3.2 fuzzy extraction + Procedure 1, 3.3 CNN + Table 2 + Procedure 2,
  3.4 cluster-level Kernel SHAP); **4 Experimental results reordered**:
  4.1 Dataset description (Table 3, natural widths, no `\resizebox`),
  4.2 protocol/evaluation criteria (4.2.1 staged protocol/provenance/
  selection caveat Table 4; 4.2.2 metric + validity definitions;
  4.2.3 baselines Table 5), 4.3 proposed model results (4.3.1 representation
  Figure 2/Tables 6–7; 4.3.2 hyperparameter search/CNN training Table 8,
  Figures 3–4), 4.4 results based on performance analysis (4.4.1 K effect
  Table 9; 4.4.2 mechanism Table 10/Figure 5; 4.4.3 final performance
  Table 11 **with statistical-significance column**, pending cells;
  4.4.4 statistics + falsification Table 12; 4.4.5 explainability
  Table 13/Figure 6); 5 Discussion (conditional novelty, limitations
  collected once with cross-references); 6 Conclusions (conditional);
  Declarations; Acknowledgements; Harvard references.
- Round-2 fixes: residual overclaims removed ("perceptual colour space",
  unqualified RQ1 "in CIELAB", unconditional §5 novelty, unquantified
  "compact CNN" -> four-block CNN, exact count pending); present-tense
  placeholder-float claims made conditional/future; caveats de-duplicated
  (stated once, cross-referred); ~63 hardcoded section references replaced
  by `\label`/`\ref`; training fraction in every results caption.
- Float placement verified in compiled PDF (`main.aux` + `pdftotext`):
  every table/figure lands inside its own subsection (Figure 1 in §3 p.8;
  Tables 6–7 in §4.3.1; Table 9 §4.4.1, Table 10/Figure 5 §4.4.2,
  Table 11 §4.4.3, Table 12 §4.4.4, Table 13/Figure 6 §4.4.5 before §5).
  `[htbp]` + `placeins` `\FloatBarrier` (installed via tlmgr).
- `references.bib`: 51 references, all cited and resolving.
- Compile: `pdflatex + bibtex + pdflatex x2` (TinyTeX) succeeds, **31 pages**,
  zero errors/undefined refs; sub-5.5pt font warnings eliminated; remaining
  overfull/font warnings are class-inherent (`singlecol-new.cls` output/
  title block, LY1 substitution).
- `REVIEW.md`: "Writer response round 2" appended, mapping each remaining
  fix by paper section to the change made, with float verification.

## Template source

Official Inderscience single-column template: `singlecol-new.cls` beside
`main.tex` (original download preserved under `inderscience/`), bibliography
style `agsm.bst` (Harvard). Journal name/volume/issue/pages are placeholders
pending Pradyut's target-journal confirmation.

## What waits on experiment results (grouped placeholders)

`[RESULTS PENDING]` markers remain throughout; grouped:

1. **Headline/final performance** — abstract accuracies per dataset; §4.4.3
   Table 11 (mean (SD), range, ensemble, majority baseline, bootstrap CIs,
   significance vs strongest baseline, per-class P/R/F1); §4.3.2 confusion
   matrices and training curves (Figures 3–4 placeholders).
2. **Representation/K/mechanism** — selected K and mechanism per dataset;
   §4.4.1 Table 9 (K=10/20/30), §4.4.2 Table 10 + Figure 5 (mechanisms),
   §4.3.1 Tables 6–7 (validity/map quality, per-image SDs), Figure 2
   prototypes/swatches, per-class prototype coverage, background prototypes.
3. **Hyperparameter search** — §4.3.2 Table 8 all 4 trials per dataset,
   selected configuration, final dropout for Table 2 caption, exact CNN
   parameter counts.
4. **Baselines/ablations** — §4.2.3 Table 5 entirely (majority, stratified
   chance, raw RGB, LAB-3-channel, hard assignment, RGB-space FCM,
   histogram+RF/SVM).
5. **Statistics** — §4.4.4 test statistics, effect sizes, exact p-values,
   sample sizes under the corrected plan (bootstrap/paired/permutation).
6. **Explainability** — §4.4.5 Table 13 + Figure 6 SHAP profiles (encoded +
   true LAB), explained-image counts, explained model vs ensemble,
   additivity gap, permutation p-value, faithfulness checks.
7. **Dataset/author metadata** — per-split/per-class counts, 19 thin-section
   class names, provenance/licence/acquisition, duplicate/leakage audit,
   failed-image counts, original image sizes, dataset + SHAP-library
   citations, Table 4 scidb-original cells, hardware/software versions,
   affiliation/e-mail/biographical note, declarations, acknowledgements,
   2025/2026 reference verification.
8. **Discussion/conclusions** — §5 findings and §6 RQ1–RQ3 answers, written
   only against the pre-registered falsification criteria (Table 12).

## PROJECT/CODE issues for the Project Runner (verbatim from REVIEW.md)

The 13 issues below are copied verbatim from the ruthless review. The manuscript
now describes each honestly, but none is fixed by writing; the validation-selected
rerun (M2), baselines (M4), multi-seed rankings (M5), confounded mechanism
comparison (M6), statistics fixes (M12/M13), dataset audit (M7) etc. remain
project work before any number is quoted.

### M2. Test-set selection of K and mechanism, then "final" reporting on the same test set. [PROJECT/CODE]
- **Evidence:** §4.2 (ll. 858–874) admits Stages 1–2 rank by test macro-F1; `pipeline.py` `BEST_K = max(K_LIST, key=…macro_f1)` and `BEST_METHOD` likewise, where macro-F1 is computed on `Xte/yte`. Thin-section data has a provided **validation** split that sits almost unused while the test set is burned for selection — inexcusable. Cumulative test exposure per dataset: 3 K runs + 5 mechanism runs + 3 final runs + ensemble + SHAP model — at least 11 test evaluations before any "final" number. §4.1's "test portion being held out until final evaluation" (scidb) directly contradicts §4.2.
- **Why it matters:** Winner's-curse bias on every downstream number; final figures are not test performance in any defensible sense. Calling them "an upper-bound-style estimate" (§4.2) is also wrong — selection bias inflates expectation, it does not create a bound; a retrained final model can land anywhere.
- **Fix required:** Confirmatory rerun selecting K and mechanism on validation (thin) / a carved-out validation split (scidb) only, test touched once at Stage 4. Report both test-selected and validation-selected figures and their difference. Delete the "upper-bound" and "held out until final evaluation" sentences. This rerun is mandatory, not future work.

### M4. No baselines or ablations whatsoever. [PROJECT/CODE]
- **Evidence:** §7 limitation (5) admits no raw-RGB or RGB-clustering ablation; there is also no LAB-3-channel CNN, no hard k-means quantization, no colour-histogram + RF/SVM, no pretrained-network reference, no majority-class baseline.
- **Why it matters:** RQ1 asks whether fuzzy LAB maps "support accurate classification" — accuracy against what? Without an identical CNN on raw RGB (3 channels) and on hard assignments, the paper cannot attribute anything to fuzziness, to LAB, or to membership maps. The entire novelty claim rests on an unrun comparison. Limitation (5)'s framing ("claims are about absolute behaviour") concedes the paper's central question away.
- **Fix required:** At minimum, identical-protocol runs: raw RGB CNN, LAB 3-channel CNN, hard-assignment (argmax/one-hot) maps at selected K, FCM in RGB space, majority-class and stratified-chance baselines. Same selection protocol (validation), same seeds. If compute forbids all, raw-RGB + hard-assignment are non-negotiable.

### M5. Single-run rankings for K and mechanism; winner's curse with no noise estimate. [PROJECT/CODE]
- **Evidence:** §5.1/§5.2 one CNN run per cell, all with seed 42 (`pipeline.py` Stages 1–2); §5.1 admits "small differences… must not be over-interpreted" while the design still picks a winner from those differences. No paired comparison (McNemar / paired bootstrap over test images), no multiplicity control across 3 K values × 5 mechanisms × 2 datasets × 4 HP trials.
- **Why it matters:** CNN seed variance on small datasets routinely exceeds plausible K/mechanism effects. The "selected K/mechanism" may be a coin flip, and everything downstream (HP search, final runs, SHAP) is conditioned on that flip.
- **Fix required:** ≥3 seeds per Stage 1–2 cell (validation-selected, per M2), report mean ± SD and paired per-image tests between contenders; pre-specify the selection rule (e.g., highest mean macro-F1, tie-break by validity). If margins are within noise, say so and carry two candidates forward or choose on validity grounds — do not crown a winner.

### M6. Mechanism comparison is confounded; "identical classifier / controlled comparison" is false. [PROJECT/CODE]
- **Evidence:** FLICM is fitted on 80 images at 112×112 (≤30 iterations) vs 150,000 sampled pixels (≤100 iterations) for the others (§3.3); KFCM consumes RNG draws for σ² before initialisation, so its initial centres differ from FCM/PFCM/GK-FCM; FLICM initialises from a different pool; Stage-2 FCM is refitted on the 150k subset, so it is not the Stage-1 FCM that won K selection; input channel count K changes first-layer parameter count across Stage 1; FLICM membership at training time is computed within crops (§3.4), unlike other mechanisms. Yet §1 contribution (ii) claims a "controlled comparison… under an identical classifier" and §2.4 "compared under an identical classifier."
- **Why it matters:** Any ranking may reflect fitting data, initialisation, iteration budget or crop-boundary effects rather than the fuzzy mechanism — the exact variable RQ2 claims to isolate.
- **Fix required:** Shared initial centres where the mechanism permits, matched fitting budgets or explicit budget reporting per mechanism, FLICM fitted on the same images the pixel sample came from (or sensitivity run), and honest language: "same CNN architecture and training settings," not "identical/controlled."

### M7. Datasets: no counts, no provenance, no leakage audit. [PROJECT/CODE]
- **Evidence:** Table 2 image counts pending; §4.1 provenance/licensing/acquisition pending; thin class names never listed; no per-class counts anywhere, so imbalance is unquantifiable from the manuscript. `Journal_work.py` splits scidb by image path with only a path-disjointness assert — no duplicate/near-duplicate check, no grouping by specimen/source image. Thin provided splits are taken on faith — same thin section/specimen patches could straddle splits. `prepare_data.py` zero-fills failed image loads (black LAB images with real labels) and the manuscript never mentions failed images.
- **Why it matters:** Patch-level leakage across splits is the classic silent inflator in thin-section ML; a colour-prototype method is *especially* vulnerable to near-duplicate colour palettes across splits. Zero-filled failures are label noise. Without counts, macro-F1 and per-class claims are uninterpretable.
- **Fix required:** Full manifest: per-split/per-class counts, class names, source/licence, acquisition (polarization mode, magnification, microscope) or explicit "unknown"; exact-duplicate and perceptual-hash near-duplicate audit across splits; specimen-level grouping statement; failed-image count per split (must be zero or excluded, not zero-filled).

### M8. "CIELAB perceptual distances" are computed in OpenCV 8-bit encoded space, not CIELAB. [PROJECT/CODE]
- **Evidence:** §3.2: OpenCV `COLOR_RGB2LAB`, 8-bit encoding — L scaled to 0–255 (true L* 0–100), a/b offset by +128. Euclidean distance in this encoding weights lightness vs chroma by an arbitrary encoding factor (≈2.55× on L), not perceptual ΔE. §2.3/§3.1 nevertheless claim distances "approximate perceptual colour differences" and prototypes have "perceptual meaning"; §5.5 will report "prototype LAB values" that are encoded values, not LAB coordinates. Images are also force-resized to square 224×224 (aspect distortion, INTER_AREA even when upscaling), original sizes unstated.
- **Why it matters:** The paper's core justification for LAB over RGB is undermined by its own encoding; reported prototype coordinates will mislead any petrographer or replicator using true LAB.
- **Fix required:** Either convert to true floating-point LAB (L* 0–100, a*, b* signed) and rerun clustering, or keep encoding and rewrite every perceptual claim, report prototypes in both encoded and true LAB, and justify the L-weighting. State original image sizes and resize policy.

### M9. Prototype learning is dominated by majority classes and background. [PROJECT/CODE]
- **Evidence:** Pixel sample is equal per *image* (500/image scaled), not per class (§3.2); class frequencies unequal (§4.3); no background masking; validity indices computed on 50 *unstratified* random training images. Balanced class weights fix the loss, not the representation.
- **Why it matters:** Rare-class diagnostic colours may have no prototype at all, while several of K prototypes may be background/ mounting-medium variants. SHAP then "explains" with background clusters — precisely the right-answer-wrong-reason failure §2.5 warns about — and macro-F1 for rare classes is capped by representation, not classifier.
- **Fix required:** Report per-class prototype coverage/usage; consider class-balanced pixel sampling sensitivity run; report background-prototype identification in SHAP analysis; stratify validity-image sampling by class and report per-image SDs.

### M10. Hyperparameter search: 4 trials, 7 dimensions, holdout double-used. [PROJECT/CODE]
- **Evidence:** §4.2 Stage 3 / Table 8: 4 randomized trials over lr, dropout, patch, weight decay, base width, crops/image, batch. `pipeline.py` Stage 3 uses the 20% holdout as *both* early-stopping monitor and ranking metric (holdout error), single seed, 20-epoch cap while final runs use 30/40 epochs. Manuscript omits the monitor double-use.
- **Why it matters:** Ranking on the early-stopping set optimistically biases holdout error and selects for monitor luck; 4 trials in 7-D is a lottery ticket, and ranking at truncated budget need not transfer to final budget. "Selected configuration" language overstates what happened.
- **Fix required:** Separate monitor from ranking holdout (or rank by monitor loss and say so), disclose in §4.2, and either increase trials or downgrade claims to "coarse screen" everywhere including abstract/conclusion. Report all trials, not only the winner.

### M11. Early-stopping monitor overlap and inconsistent training fractions across stages. [PROJECT/CODE]
- **Evidence:** §4.2: scidb final monitor is a 15% slice of training data that is also trained on (monitor loss is training loss — early stopping on it is near-meaningless and best-epoch selection is biased); thin final monitor is ≤300 validation images; Stages 1–2 train on 90%, Stage 3 on 80%, Stage 4 on 100% — stage performances are not comparable, yet the narrative treats them as a funnel.
- **Why it matters:** Best-epoch/restore-best-weights decisions for scidb final runs (and SHAP model choice, M13) rest on a contaminated monitor.
- **Fix required:** Disjoint monitor for scidb final runs (train on 85–90%, or nested split); state training fraction in every results table caption; never compare Stage 1–3 numbers directly with Stage 4.

### M12. Final-performance statistics are invalid as designed. [PROJECT/CODE]
- **Evidence:** §4.3/§5.4: one-sided one-sample t-test of 3 run accuracies vs chance 1/Y. Three runs sharing one test set are not independent samples of anything population-like; chance 1/Y ignores class imbalance (majority baseline may far exceed 1/19); finite-test-set uncertainty (the dominant term) is ignored; no CI over test images; ensemble reported alongside without stating it is not comparable to single runs; SD/range from n = 3 presented as stability evidence.
- **Why it matters:** The test can only ever "prove" the model beats uniform guessing — a straw man — with a p-value whose assumptions fail. Reviewers will (rightly) treat it as statistical decoration, a habit inherited from the notebooks' 25-run version where it was merely weak, now worse.
- **Fix required:** Drop or demote the vs-chance t-test; report majority/stratified baselines, bootstrap CIs over test images (per run and ensemble), per-class metrics with support, and paired comparisons vs baselines (M4). If a run-level test is kept, label it descriptive.

### M13. SHAP analysis: selection bias, dependent-pair test, off-manifold masking, no faithfulness checks. [PROJECT/CODE]
- **Evidence:** §3.6: explained images prefer correctly classified ones (stability and plausibility inflated by construction); grouping by *predicted* class while selecting by true class mixes misclassified fills into profiles; same- vs different-class Pearson correlations compared by Mann–Whitney U — pairs share images, so observations are dependent and pair counts (e.g. thin: 57 same-class vs ~1539 different-class pairs from 57 images) wildly overstate effective n; masking replaces a channel with its mean then **renormalises**, so "removing" a cluster boosts all others — §2.5's "masking operation corresponds to removing a colour's evidence" is false; all-absent background is an unrealistic uniform-ish map (off-manifold); which of the 3 final models is explained is unstated in the manuscript (code picks lowest monitor loss — contaminated monitor for scidb, M11); additivity gap is near-tautological for Kernel SHAP with l1_reg = 0 and proves numerical convergence, not faithfulness; no deletion/insertion test, no model-randomisation sanity check despite citing Adebayo et al., no seed/background sensitivity.
- **Why it matters:** RQ3's "statistically summarised" claim rests on an invalid p-value and a biased image sample. As designed, SHAP can only produce plausible-looking colour stories.
- **Fix required:** Pre-specify explained-image sampling (stratified random, correct and incorrect reported separately); group by true and predicted class distinctly; replace Mann–Whitney on pairs with image-level permutation test; state explained model and selection rule; add faithfulness checks (deletion curve vs random-cluster deletion, background sensitivity, at least one randomisation sanity check); soften masking language to match renormalisation.

### M14. Validity/map-quality indices: invented, correlated, partly rigged, no decision rule. [PROJECT/CODE]
- **Evidence:** §3.4: SCI, BPI, MCU, PS, AME are notebook inventions with no citation or validation; PC and PE are near-redundant; XB is hostage to the single closest prototype pair; Euclidean XB/DB for GK-FCM/KFCM penalises mechanisms for not optimising a metric they never claimed (manuscript notes this, then still tables them side by side); SCI/PS reward spatial smoothness, which FLICM optimises by construction — the comparison is rigged in FLICM's favour on those rows; no per-image uncertainty; RQ2's "judged jointly" has no pre-specified combination rule, so any winner can be rationalised post hoc from 9 indices + accuracy.
- **Why it matters:** Nine unvalidated indices with no decision rule is a cherry-picking orchard.
- **Fix required:** Cite or drop invented indices; report mean ± SD over images; pre-specify the joint selection rule before results; mark FLICM-favouring indices as construction artefacts in interpretation.

### M18. Motivation promises robustness/interpretation; design tests neither under shift. [PROJECT/CODE]
- **Evidence:** §1 motivates via acquisition shift (Pires de Lima; Back et al. lighting sensitivity) and wrong-reason predictions (Zheng et al.), then §1/§7 concede no cross-laboratory test, no lighting/colour perturbation test, no PPL/XPL, no colour normalisation. A colour-prototype representation is plausibly *more* lighting-sensitive than raw RGB, not less — prototypes fitted on one acquisition regime may not cover shifted colours.
- **Why it matters:** The introduction sells a robustness story the experiments cannot cash; reviewers will ask why membership maps would not shatter under the cited <5% channel shift.
- **Fix required:** Cheap perturbation study (channel gain/white-balance jitter on test images, membership vs raw-RGB baseline degradation) or rewrite motivation to interpretation-only and state plainly that robustness is untested and plausibly worse.