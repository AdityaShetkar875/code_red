# First ULB benchmark results

Needlecast evaluated whether a simulated quantum support vector machine (QSVM) can improve a full-data XGBoost screen by re-scoring transactions near its review boundary. Across seeds 42–46, the validation-selected hybrid increased mean average precision (AP) from **0.7913 to 0.7959**. Both policies caught the same **56 of 75 frauds** per seed at equal review workload. XGBoost remains the default policy for this release candidate.

## Dataset and evaluation

The ULB dataset contains 284,807 transactions and 492 frauds. Models use the 28 anonymized predictors and Amount. Time determines the chronological splits. Fitted preprocessing uses training data, and model settings and alert thresholds are chosen before scoring the held-out window.

| Window | Transactions | Fraud cases | Use |
| --- | ---: | ---: | --- |
| Training | 170,882 | 360 | Fit models, feature transforms and out-of-fold scoring components |
| Validation | 56,963 | 57 | Select the routing band, model settings and review thresholds |
| Held-out test | 56,962 | 75 | Measure the frozen policies |

All five seeds share this test window. The seeds give five model fits on the same historical evidence. The [training guide](model-training.md#m01--prepare-and-freeze-the-dataset) records the dataset checksum, chronological boundaries and reproduction commands.

## Held-out results

The table uses each policy's validation-frozen threshold. Counts are per seed where indicated. The other values are means over seeds 42–46.

| Metric | XGBoost alone | Validation-selected XGBoost + QSVM |
| --- | ---: | ---: |
| Average precision | 0.7913 | 0.7959 |
| Fraud caught per seed | 56 of 75 | 56 of 75 |
| Fraud missed per seed | 19 | 19 |
| Fraud recall | 74.67% | 74.67% |
| False-positive rate | 0.01160% | 0.01195% |
| Reviews per seed, mean | 62.6 | 62.8 |
| Share routed to QSVM | 0.00% | 0.69% |
| F1 | 0.8140 | 0.8128 |
| Matthews correlation coefficient | 0.8171 | 0.8158 |
| Illustrative reference cost | ₹3,865.54 | ₹3,872.54 |
| Local scoring latency, p99 | 0.274 ms | 0.327 ms |

AP summarizes score ranking across cutoffs. At the frozen thresholds, the hybrid averaged 0.2 additional reviews and 7 rupees of additional illustrative cost per seed. The cost assumes ₹35 per false alert plus the transaction amount for missed fraud, with ₹1 assigned per ULB amount unit. The local scoring latency includes preprocessing, scoring and decision logic on an Apple Silicon CPU. See the [full results](model-training.md#m07-held-out-results) for cost sensitivity, latency sampling and all routing budgets.

### Equal review workload replay

For each seed, the replay ranked the same test transactions and gave both policies exactly the number of review slots from the frozen XGBoost policy. Neither policy added or removed any fraud relative to XGBoost's review list.

| Seed | Reviews per policy | XGBoost AP | Hybrid AP | Fraud caught by each |
| --- | ---: | ---: | ---: | ---: |
| 42 | 63 | 0.7982 | 0.8034 | 56 of 75 |
| 43 | 63 | 0.7913 | 0.7967 | 56 of 75 |
| 44 | 63 | 0.7905 | 0.7990 | 56 of 75 |
| 45 | 62 | 0.7875 | 0.7875 | 56 of 75 |
| 46 | 62 | 0.7891 | 0.7929 | 56 of 75 |

The dashboard's seed-42 frozen-threshold view shows 63 XGBoost reviews and 64 hybrid reviews. The equal-workload replay uses 63 each. This [replay](model-training.md#equal-review-workload-replay) uses the already evaluated test window. The [separate retrospective comparison at a common 0.10% test FPR](model-training.md#m07-held-out-results) showed a one-case gain in seed 44, using cutoffs read from the test ROC curves.

## Experiments performed

| Experiment | Setup | Result |
| --- | --- | --- |
| [Classical baselines](model-training.md#m02--fit-classical-baselines) | Fit full-data XGBoost and logistic regression. Compare seven classical models, including random forest, RBF-SVM, random Fourier features, Isolation Forest and a classical MLP, on matched 2,000-row training sets. | Full-data XGBoost reached 0.7913 AP. Random forest led the matched classical comparison at 0.7976 AP. |
| [Feature reduction](model-training.md#m03--reduce-29-features-to-quantum-inputs) | Compare PCA, mutual information and an autoencoder at 4, 6, 8 and 10 features with the same validation probe. | Eight PCA features led with 0.7312 mean validation AP and were used in the published QSVM. |
| [Standalone QSVM and kernel controls](model-training.md#m04--train-the-qsvm-and-matched-kernel-controls) | Compare a supervised QSVM, RBF-SVM and random Fourier features on matched inputs. Test a one-class QSVM with genuine training examples. | AP was 0.7365 for the supervised QSVM, 0.7146 for RBF-SVM and 0.6950 for Fourier features. The one-class QSVM reached 0.0241 AP and caught zero frauds at its frozen cutoff. |
| [Qiskit circuit and kernel diagnostics](model-training.md#m05--diagnose-the-kernels-and-circuits) | Inspect Angle, ZZ and IQP maps across widths and bandwidths. Measure off-diagonal kernel variance, label alignment, circuit depth and gate counts. | At eight qubits, transpiled depths were 4, 45 and 386 on the same synthetic line layout. In the fixed diagnostic sample, mean centered alignment was 0.3791 for the QSVM and 0.4160 for RBF-SVM. |
| [PennyLane HQNN](model-training.md#m06--compare-the-hqnn-and-classical-neural-network) | Compare a four-qubit HQNN and a 57-parameter classical MLP on matched rows and features. Train each with weighted binary cross-entropy and weighted focal loss and record gradients. | The MLP led with both losses. With focal loss the MLP achieved 0.7499 AP and 74.13% recall, and the HQNN achieved 0.6732 AP and 68.00% recall. |
| [Cascade routing and cost](model-training.md#m07--evaluate-the-xgboost-and-qsvm-cascade) | Compare classical-only scoring and 1%, 2.5%, 5% and 10% validation routing budgets. Fit the score combiner on chronological out-of-fold predictions. Test cost sensitivity and local latency. | The validation-selected policy routed 0.69% on test and caught 56 frauds per seed, matching XGBoost. |
| [Fixed-workload replay](model-training.md#equal-review-workload-replay) | Give both policies 62 or 63 review slots per seed. | Both policies selected the same 56 frauds per seed. |
| [Band and score-blend follow-ups](model-training.md#validation-selected-routing-and-score-blends) | Move the score band, vary the QSVM contribution, and test a matched RBF-SVM second stage. | All QSVM variants still caught 56 at equal workload. The RBF-SVM challenger caught 55 in seed 46 and 56 in the other seeds. |
| [Disagreement routing](model-training.md#score-combiners-for-disagreement-cases) | Replace a quarter of the original routing slots with below-band cases selected by logistic regression. Compare classical-score-only, QSVM and RBF-SVM combiners. | All specialist variants caught 56 per evaluated seed. They routed three previously missed frauds in seed 43. Those three remained below the review cutoff. |
| [Drift, outage and quantum noise](roadmap/M10-robustness-and-scale.md#ulb-drift-and-outages) | Replay later windows, shift a feature, disable QSVM scores, and simulate three shot counts with global depolarization. | Recall for both policies fell to 58.33% in the latest window of 12 frauds. A complete QSVM outage reproduced XGBoost's decisions. More shots reduced sampling error. The [noise results](roadmap/M10-robustness-and-scale.md#paired-quantum-noise) report changes in kernel error and review decisions. |
| [Serving and release verification](serving-and-deployment.md#m08-verification) | Exercise the trained bundle through the API and dashboard. Inject a QSVM timeout, reject a corrupt bundle and restore the previous model. | The timeout preserved the classical decision. The [release rehearsal](release.md#local-release-evidence) restored the previous model and matched its earlier score and decision. |

The presentation also records an exploratory four-component QSVM replay that reached 57 of 75 in two runs by recovering the same additional case. A standalone run report was unavailable for verification. The published result above uses the reproducible eight-component policy.

The QSVM and HQNN used classical simulators. The Qiskit compilation target was synthetic. This ULB evaluation supports a small AP increase and a tie at equal review workload.

## Next benchmark work

| Track | Status | Next deliverable |
| --- | --- | --- |
| **IEEE-CIS detection baseline** | Dataset access is pending. The join and reduction pipeline has been checked with synthetic fixtures. | Train a fresh XGBoost baseline on chronological splits of the labeled transactions. Freeze the alert budget before testing. On the same holdout, compare XGBoost, XGBoost + QSVM and XGBoost + a matched classical second stage. Report AP, fraud caught, false alerts, review counts and latency. |
| **PaySim classical and serving baseline** | A classically trained PaySim baseline and CPU batch scale run are complete. XGBoost reached 0.2205 AP on 1,293,523 held-out synthetic transactions. Scoring one million distinct rows took 0.6431 seconds median on the local CPU batch path. | Measure end-to-end response times under concurrent API load with a PaySim-specific model and feature schema. Exercise timeouts and classical fallback in a separate hybrid serving test. Record compute, workload and latency with each result. |

See the [IEEE-CIS handoff](ieee-cis-handoff.md#2-freeze-a-split-and-train-xgboost) and [PaySim measurements](roadmap/M10-robustness-and-scale.md#paysim-scale-and-dataset-access). Raw transactions and private model bundles stay in the approved data workspace.

## Reproduce the results

Follow the [model training guide](model-training.md#reproduce-the-experiments) from the frozen ULB split through the candidate fits. The guide includes commands for the [equal-workload comparison](model-training.md#equal-review-workload-replay), [band and blend follow-ups](model-training.md#validation-selected-routing-and-score-blends), and [disagreement replay](model-training.md#score-combiners-for-disagreement-cases). The [M10 guide](roadmap/M10-robustness-and-scale.md#reproduce-the-completed-runs) covers ULB robustness and PaySim.
