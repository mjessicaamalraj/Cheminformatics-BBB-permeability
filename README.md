# Blood-Brain Barrier Permeability: Validated ML Pipeline

**Data:** MoleculeNet BBBP, 1955 cleaned molecules after RDKit parsing, salt stripping and deduplication.
**Target:** BBB- (non-permeable, minority class, 23.6% of data).
**Split:** 80/20, stratified, grouped by Bemis-Murcko scaffold (no shared scaffolds between train and test).

## Pipeline
1. RDKit descriptors plus engineered CNS metrics (MPO-lite, rule hits, TPSA per heavy atom)
2. Weak 1-feature baseline vs 5-model benchmark (StandardScaler inside each pipeline)
3. Isolation Forest (300 trees, contamination=0.08, random_state=42) against BBB+ reference chemistry
4. Held-out statistical tests and a supervised audit of the anomaly flags

## Benchmark (test set)
| Model | ROC_AUC | PR_AUC | Recall_BBBneg | Precision_BBBneg | F1_BBBneg |
|---|---|---|---|---|---|
| Weak baseline (MolWt) | 0.761 | 0.558 | 0.108 | 0.75 | 0.189 |
| Logistic Regression | 0.894 | 0.755 | 0.759 | 0.663 | 0.708 |
| KNN | 0.908 | 0.776 | 0.651 | 0.783 | 0.711 |
| MLP | 0.889 | 0.753 | 0.554 | 0.78 | 0.648 |
| Decision Tree | 0.845 | 0.629 | 0.855 | 0.477 | 0.612 |
| Random Forest | 0.912 | 0.81 | 0.627 | 0.788 | 0.698 |

The weak baseline finds 11% of BBB- molecules; PR-AUC chance level is 0.23.

## Anomaly detection
Flagged 28/354 test molecules (contamination=0.08).

- Circular sanity check (`z_spread`, forest input): p = 2.00e-10
- BBB- rate: flagged 89.3% vs normal 17.8% (Fisher exact p = 1.41e-14)

Independent t-tests on descriptors the forest never saw:

| Variable | Mean flagged | Mean normal | Cohen's d | p |
|---|---|---|---|---|
| AromRings | 0.68 | 1.59 | -0.89 | 7.79e-05 |
| NumRings | 3.57 | 2.89 | 0.49 | 1.92e-02 |
| FracCSP3 | 0.76 | 0.44 | 1.34 | 4.79e-07 |

## Supervised audit of the flags (raw features -> flags)
Recall 0.929 | Precision 0.867 | ROC-AUC 0.997 | PR-AUC 0.976 (chance 0.079)

Raw descriptors reproduce most flags, so the anomaly flags largely re-express information already in the base features.

## Limitations
- CNS MPO-lite omits ClogD and pKa. BBBP labels are heterogeneous literature data.
- Anomaly flags are exploratory; p-values come from a single split and are not corrected for multiple testing.

## Files
`fig1_descriptor_distributions.png`, `fig2_model_benchmark.png`, `fig3_anomaly_scatter.png`, `fig4_shap_flag_drivers.png`
