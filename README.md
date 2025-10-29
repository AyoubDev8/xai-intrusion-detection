# Explainable Intrusion Detection: Integrating SHAP for Transparent Network Security

An end-to-end intrusion detection system that is both highly accurate and
explainable, built on the CIC-IDS2017 benchmark.

MSc dissertation, written in IEEE format. Full report:
[`Djellaoui_Ayoub_B-20022201.pdf`](Djellaoui_Ayoub_B-20022201.pdf).

## The problem

Machine learning detects network intrusions well, but as a black box. A model
flags an attack without showing why. In security operations that is a real
obstacle: an analyst has to understand an alert before acting on it, and an
unexplained alert is hard to trust and harder to triage.

This project set out to show you do not have to choose — that you can reach
state-of-the-art detection performance *and* explain every individual prediction.

## Dataset

**CIC-IDS2017** from the Canadian Institute for Cybersecurity: five consecutive
days of network traffic across eight files, **2,830,743 records with 79
features**. Attack types include DoS, DDoS, port scanning, brute force, web
attacks, botnet and infiltration, alongside benign traffic.

## Method

### Preprocessing

- Merged all eight source files, then removed **308,381 duplicate rows**
- Handled infinity values in `Flow Bytes/s` and `Flow Packets/s`
- Median imputation for missing values
- **Memory optimisation via type downcasting** (float64→float32, int64→int32),
  cutting memory use by ~41% — necessary to hold 2.8M records in a Colab session
- Consolidated 15 granular attack labels into 9 broader categories
- Dropped Heartbleed and Infiltration: too few samples to learn reliably

### Removing a data leakage artifact

The finding that most changed the results.

The dataset's creators assigned **destination port** exclusively to certain
attack types when constructing the lab traffic. A model trained on that feature
scores superbly — by memorising which ports the dataset authors used, not by
learning what attacks actually look like. It would collapse on real traffic
where attackers pick their own ports.

Removing the destination-port feature lowers the headline accuracy and produces
a model that can actually generalise. That trade is the right one, and it is the
kind of artifact that is easy to miss and quietly invalidates a result.

### Class imbalance

Benign traffic massively outnumbers attacks. Applied **SMOTE**, fitted **only on
the training partition** — synthesising minority samples before splitting would
leak information into the test set and inflate every metric.

Working set after preprocessing and feature removal: **53,248 samples × 69
features**.

| Attack type | Before SMOTE | After SMOTE |
|---|---:|---:|
| BENIGN | 10,000 | 10,000 |
| DoS | 10,000 | 10,000 |
| DDoS | 10,000 | 10,000 |
| Port Scan | 10,000 | 10,000 |
| Brute Force | 9,152 | 10,000 |
| Web Attack | 2,143 | 10,000 |
| Bot | 1,953 | 10,000 |
| **Total** | **53,248** | **70,000** |

Bot and Web Attack were the classes in real trouble — roughly 1 in 27 and 1 in
25 of the majority classes. Those are exactly the attacks a security team most
wants caught, and exactly the ones an unbalanced model learns to ignore.

![Attack class distribution](figures/fig-02-attack-class-distribution.png)

*Class distribution after consolidating 15 raw labels into 9 categories (BENIGN
excluded for scale — it dwarfs everything else). This chart is also why
Infiltration (36 samples) and Heartbleed (11) were dropped: against DoS at
193,748 they cannot support a train/test split, let alone cross-validation.*

### Leakage-safe evaluation

All models were wrapped in scikit-learn `Pipeline` objects (`StandardScaler` +
classifier) so scaling statistics are fitted per fold and never leak across
cross-validation boundaries. Evaluated with 5-fold stratified cross-validation.

## Results

Ten model configurations benchmarked:

| Model | Accuracy | F1-Macro | AUC-PR | Inference (ms/sample) | Size (MB) |
|---|---|---|---|---|---|
| **XGBoost** | **0.9965** | **0.9965** | **0.9997** | 0.0025 | 1.32 |
| KNN (k=8) | 0.9853 | 0.9852 | 0.9967 | 0.0792 | 28.04 |
| MLP Classifier | 0.9850 | 0.9850 | 0.9964 | 0.0072 | 1.83 |
| Random Forest 2 | 0.9875 | 0.9875 | 0.9984 | 0.0018 | 0.29 |
| KNN (k=16) | 0.9794 | 0.9793 | 0.9970 | 0.0714 | 28.04 |
| SVM | 0.9612 | 0.9603 | 0.9884 | 1.1409 | 4.27 |
| Random Forest 1 | 0.9534 | 0.9533 | 0.9775 | 0.0012 | 0.09 |
| Decision Tree | 0.9518 | 0.9517 | 0.9747 | **0.0006** | 0.01 |
| Naive Bayes | 0.9199 | 0.9165 | 0.9240 | 0.0046 | 0.01 |
| Logistic Regression | 0.9040 | 0.9011 | 0.9648 | 0.0013 | **0.008** |

**XGBoost is the best overall** — highest accuracy and AUC-PR at a deployable
0.0025 ms/sample. Decision Tree is four times faster and 100× smaller, which
matters if you are running detection on constrained hardware; the analysis
weighs accuracy against speed and model size rather than reporting accuracy
alone.

| | |
|---|---|
| ![Accuracy](figures/fig-03-accuracy-comparison.png) | ![F1-macro](figures/fig-04-f1-macro-comparison.png) |
| Accuracy across models | F1-macro across models |
| ![AUC-PR](figures/fig-06-auc-pr-comparison.png) | ![Inference speed](figures/fig-07-inference-speed-comparison.png) |
| AUC-PR across models | Inference speed (log scale, ms/sample) |

Accuracy alone hides the interesting part. The per-class F1 heatmap below shows
where the weaker models actually fail — the rare classes, not the common ones:

![F1 per class](figures/fig-05-f1-score-per-class-heatmap.png)

*F1-score per attack class across all ten models.*

The inference-speed chart is on a log scale for a reason: SVM at 1.14 ms/sample
is roughly **1,900× slower** than Decision Tree at 0.0006 ms. On a link carrying
hundreds of thousands of flows, that difference decides whether a model is
deployable at all.

### Deployment trade-offs

Accuracy is not the only axis that matters if the model has to run on live
traffic:

| | |
|---|---|
| ![Throughput](figures/throughput-comparison.png) | ![Model size](figures/model-size-comparison.png) |
| Throughput, samples/sec (log scale) | Serialised model size, MB (log scale) |

Decision Tree sustains **1.54M samples/sec**; SVM manages **877**. That is the
difference between keeping up with a busy link and falling irrecoverably behind.

Model size tells a similar story from another direction: both KNN variants
serialise to **28 MB** because instance-based methods carry their training data
with them, while Logistic Regression fits in **8 KB**. XGBoost at 1.3 MB and
0.9965 accuracy is the sweet spot — near-perfect detection, small enough to ship
anywhere, fast enough to keep up.

## Explainability

The centrepiece. SHAP (`TreeExplainer`) applied at three levels.

Explanations were computed over a stratified 1,000-sample subset — SHAP is
expensive on tree ensembles, and a balanced sample keeps every attack type
represented rather than drowning the rare ones:

| DoS | DDoS | Port Scan | BENIGN | Web Attack | Brute Force | Bot |
|---:|---:|---:|---:|---:|---:|---:|
| 156 | 144 | 143 | 140 | 140 | 139 | 138 |


### Global feature importance

The network characteristics that matter most overall are TCP window and segment
sizing features — `min_seg_size_forward`, `Init_Win_bytes_backward`,
`Init_Win_bytes_forward` — not the payload-level features you might expect.

| | |
|---|---|
| ![SHAP bar](figures/fig-08-shap-global-importance-bar.png) | ![SHAP summary](figures/fig-09-shap-global-importance-summary.png) |
| Mean absolute SHAP value per feature | Beeswarm — direction and magnitude per sample |

The beeswarm adds what the bar chart cannot: *direction*. A high
`Init_Win_bytes_backward` (red) pushes strongly one way, a low value the other.

### Per-class importance

Different attack types depend on different features. A DDoS flood and a slow
brute-force attempt do not look alike, and the explanations reflect that:

![Top 10 across classes](figures/fig-10-shap-top10-features-all-classes.png)

*The same ten features, broken out by class. `min_seg_size_forward` carries DDoS
(1.44) and Web Attack (1.27) but barely registers for Port Scan (0.05).
`Bwd Header Length` is decisive for Brute Force (1.17) and almost irrelevant
everywhere else.*

Broken out per class, the picture is sharper still — each attack type has its
own signature:

![Per-class importance](figures/shap-per-class-feature-importance.png)

*Top 10 features for each class independently. BENIGN leans on
`Bwd Packet Length Std` (0.660); Bot on `min_seg_size_forward` (0.922); Brute
Force on `Bwd Header Length` (1.168); DDoS on `min_seg_size_forward` (1.445);
DoS on `Init_Win_bytes_backward` (0.616); Port Scan on `Packet Length Mean`
(0.927); Web Attack on `Init_Win_bytes_backward` (1.455).*

A single global ranking would have flattened all of this into one averaged list
and hidden the fact that the model is really learning seven different things.

### Individual predictions — where it earns its keep

Waterfall plots tracing exactly which features pushed a single prediction, and
by how much.

![False positive](figures/fig-11-shap-false-positive-benign-to-web-attack.png)

**False positive — benign traffic flagged as a web attack.**
`Init_Win_bytes_backward` alone contributes **+2.67**, overwhelming
`Flow Duration` at −0.99 and dragging the output to f(x) = 1.07. An analyst can
see the alert rests almost entirely on one window-size feature and discount it
accordingly.

![False negative](figures/fig-12-shap-false-negative-web-attack-to-benign.png)

**False negative — a web attack missed as benign.** `Init_Win_bytes_forward` at
**−1.27** and `Init_Win_bytes_backward` at −0.74 pull the prediction down to
f(x) = 0.04, despite `Max Packet Length` pushing +0.94 the other way. This is
the more dangerous error, and the explanation names the features responsible.

![Correct bot detection](figures/fig-13-shap-correct-bot-detection.png)

**Correct detection of a Bot flow** — one of the rarest classes, at f(x) = 5.72.
`Bwd Packet Length Max` (+1.33), `min_seg_size_forward` (+1.05) and
`Bwd IAT Min` (+1.03) stack consistently in the same direction. Confidence built
from several agreeing signals, not one fragile feature.

Two further cases show the explanations are not a one-off:

![Second false positive](figures/shap-false-positive-2-benign-to-bot.png)

**A second false positive — benign traffic flagged as Bot**, f(x) = 0.572. Here
the failure has a different shape: `Init_Win_bytes_forward` pushes −1.42 *against*
the misclassification, but `Fwd Header Length` (+1.37) and
`min_seg_size_forward` (+0.75) together overcome it. A close call the model
narrowly got wrong, and the plot says exactly how narrowly.

![Second bot detection](figures/shap-correct-bot-detection-2.png)

**A second correct Bot detection**, f(x) = 6.027 — driven by `Bwd IAT Min`
(+2.54). Worth comparing against the previous Bot case: there
`Bwd Packet Length Max` contributed **+1.33**, here it contributes **−0.6**. The
same feature, opposite effect, both predictions correct. That is precisely why
per-instance explanation matters — a global importance ranking cannot express
"this feature helps except when it doesn't".

The two errors are the most instructive cases. They show an analyst exactly
which features pushed the model the wrong way — the difference between "the
model was wrong" and "the model was wrong *because of this*".

## Limitations

**CIC-IDS2017 is a controlled laboratory dataset.** Traffic was generated in a
testbed under known conditions. Performance on real production networks — and
particularly on novel or zero-day attacks that resemble nothing in training — is
**unvalidated by this work**. The destination-port artifact described above is a
concrete illustration of how lab-constructed data can embed shortcuts that do
not exist in the wild; there may be others I did not find.

Treat these numbers as evidence the approach is sound, not as a claim of
production readiness.

## Repository structure

```
XAI_IDS.ipynb                  main analysis notebook
figures/                       result figures (numbered as in the paper)
saved_models/final_models/     11 pre-trained models (.pkl)
Djellaoui_Ayoub_B-20022201.pdf full dissertation, IEEE format
requirements.txt               dependencies
CIC-IDS2017/                   dataset directory (not tracked - see below)
```

Figures prefixed `fig-NN-` match the dissertation's numbering, so
`fig-08-...` here is Fig. 8 in the PDF. Figures without a number are additional
analysis produced during the work but not printed in the paper — the throughput
and model-size comparisons, the per-class importance breakdown, and two extra
SHAP case studies.

## Setup

Requires Python 3.8+.

```bash
git clone https://github.com/AyoubDjellaoui/xai-intrusion-detection.git
cd xai-intrusion-detection
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install --upgrade pip && pip install -r requirements.txt
```

### Dataset

CIC-IDS2017 is not tracked here — it is several GB. Download it from the
[Canadian Institute for Cybersecurity](https://www.unb.ca/cic/datasets/ids-2017.html)
and place the eight CSV files in `CIC-IDS2017/`:

```
Monday-WorkingHours.pcap_ISCX.csv
Tuesday-WorkingHours.pcap_ISCX.csv
Wednesday-workingHours.pcap_ISCX.csv
Thursday-WorkingHours-Morning-WebAttacks.pcap_ISCX.csv
Thursday-WorkingHours-Afternoon-Infilteration.pcap_ISCX.csv
Friday-WorkingHours-Morning.pcap_ISCX.csv
Friday-WorkingHours-Afternoon-PortScan.pcap_ISCX.csv
Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv
```

### Running

```bash
jupyter lab       # or: jupyter notebook
```

Open `XAI_IDS.ipynb` and run cells sequentially. The notebook is organised as:
data loading → preprocessing and artifact removal → SMOTE balancing → model
training and evaluation → SHAP analysis.

Pre-trained models in `saved_models/final_models/` load automatically if
present, so the SHAP sections can be run without retraining.

## Tools

Python · scikit-learn · XGBoost · SHAP · imbalanced-learn (SMOTE) · pandas ·
NumPy · Matplotlib · seaborn · Google Colab
