# Unsupervised Clustering of Neural Spike Waveforms

**Exploratory signal analysis, spike preprocessing, PCA-based clustering, and stimulus-conditioned response analysis.**

[Analysis notebook](clustring_spike.ipynb) · [Full report (Persian, PDF)](report.pdf)

## Overview

This project investigates the geometry and quality of unsupervised clusters in two neural-waveform datasets: a pre-extracted `Spikes` dataset and a raw `Zebra Finch` recording. The workflow combines exploratory data analysis (EDA), signal preprocessing and spike detection, dimensionality reduction with Principal Component Analysis (PCA), custom implementations of five clustering algorithms, hyperparameter search, and a final comparison of neural responses across three stimulus classes.

The analysis is intentionally **exploratory**: clusters are evaluated using internal geometric criteria and waveform/stimulus summaries. No ground-truth neuron labels are supplied, so the results should not be interpreted as validated biological cell identities.

## Data and representation

| Dataset | Input | Samples used for clustering | Waveform length | Variance explained by PC1 + PC2 |
|---|---|---:|---:|---:|
| `Spikes` | Pre-extracted waveform matrix | 60 | 460 samples | 89.89% |
| `Zebra Finch` | Raw recording, followed by spike detection | 6,915 retained waveforms | 30 samples | 76.62% |

For `Zebra Finch`, the recorded signal contains 9,476,863 samples at 30 kHz (315.8954 s). After artifact exclusion and spike detection, 6,915 waveforms were retained for analysis. Clustering is performed on the first two PCA coordinates of each dataset, rather than on the original waveform dimensions.

## Workflow

### 1. Exploratory data analysis

The EDA examines the raw recording in the time and frequency domains, including amplitude/envelope behavior, local signal variability, standard deviation (STD), median-absolute-deviation-based scale estimates (MAD-based sigma), and power spectral density (PSD). Candidate filters are compared before committing to the preprocessing pipeline.

The tested candidates were 250–3000 Hz, 250–4000 Hz, 250–6000 Hz, and a 250 Hz high-pass filter. In the reported noise comparison, the 250–3000 Hz candidate had the lowest STD (4.2383) and MAD-based sigma (3.6220), and was selected for the `Zebra Finch` preprocessing pipeline.

### 2. Signal preprocessing and spike extraction

The raw `Zebra Finch` signal is processed as follows:

1. Apply a fourth-order Butterworth band-pass filter from **250 to 3000 Hz** using zero-phase filtering (`sosfiltfilt`).
2. Exclude suspected artifact intervals at **155–156 s** and **163–165 s**, with a 50 ms safety margin around each interval.
3. Normalize the filtered signal using the mean and standard deviation estimated from retained (non-artifact) samples, and invert the polarity to detect negative-going spikes.
4. Detect candidate peaks at a threshold of **3 standard deviations**, with a minimum peak separation of **1 ms** (30 samples at 30 kHz).
5. Reject incomplete waveform windows and detections overlapping the excluded artifact regions, then extract **30-sample waveforms** around each retained spike.
6. Fit a two-component PCA representation to the extracted waveforms.

This pipeline detected 6,966 candidate events; 51 were excluded, leaving **6,915 waveforms**. The clean recording duration was 312.70 s (98.99% of the original duration). The `Spikes` dataset is already represented by pre-extracted waveforms, so it follows the waveform-to-PCA path rather than the raw-signal filtering and spike-detection path.

### 3. PCA representation

PCA maps each waveform to its first two principal components for visualization and clustering. The first two components explain 89.89% of the variance in `Spikes` and 76.62% in `Zebra Finch`. The remaining variance is not represented in this two-dimensional clustering space, which is an important limitation when interpreting geometric scores.

### 4. Clustering algorithms

Five algorithms are implemented in the notebook using custom code:

- **K-Means++** — centroid initialization, assignment/update iterations, multiple initializations, and inertia tracking.
- **Agglomerative hierarchical clustering** — Euclidean distance with average linkage, implemented with a distance matrix and a min-heap.
- **Self-Organizing Map (SOM)** — a mini-batch map with a decaying learning rate and neighborhood width.
- **DBSCAN** — density-based clustering with an `eps` neighborhood, explicit noise labels (`-1`), and spatial hashing to reduce neighborhood-search work.
- **Gaussian Mixture Model (GMM)** — full-covariance Gaussian mixtures fitted with expectation-maximization (EM), multiple initializations, covariance regularization, and BIC calculation.

### 5. Hyperparameter search and evaluation

Candidate configurations are evaluated separately for each dataset. For K-Means++, hierarchical clustering, SOM, and GMM, the candidate number of clusters is searched over **2–6**. DBSCAN candidates use `min_samples` values of 3, 5, and 8, with `eps` values generated from selected quantiles of the k-distance distribution plus a baseline candidate.

Three internal clustering metrics are implemented and reported:

- **Silhouette Score (SC):** higher is better.
- **Davies–Bouldin Index (DBI):** lower is better.
- **Calinski–Harabasz Index (CHI):** higher is better.

Coverage is also reported. For DBSCAN, noise-labelled samples are excluded from the three metric calculations, so coverage is needed to show how much of the dataset those scores represent. GMM additionally calculates BIC.

**Important detail about model selection:** the notebook does not calculate a single weighted score that optimizes all three clustering metrics simultaneously. For K-Means++, hierarchical clustering, and SOM, eligible candidates are ranked primarily by descending Silhouette, then ascending DBI and descending CHI. DBSCAN is ranked primarily by Silhouette, then coverage, DBI, and CHI; the configured minimum-coverage threshold is 0%. GMM selection prioritizes lower BIC, followed by Silhouette. The reported “recommended” parameters should therefore be understood in the context of these algorithm-specific ranking rules.

#### Selected configurations

| Algorithm | `Spikes` | `Zebra Finch` |
|---|---|---|
| K-Means++ | `k=2`; 50 initializations | `k=2`; 10 initializations |
| Hierarchical | 2 clusters; average linkage | 2 clusters; average linkage |
| SOM | 3 nodes; 100 epochs; batch size 16 | 2 nodes; 100 epochs; batch size 64 |
| DBSCAN | `eps=2.6588`, `min_samples=5` | `eps=2.5518`, `min_samples=5` |
| GMM | 4 components | 6 components |

The K-Means++ runs use `max_iter=300`, `tol=1e-4`, and seed 42. SOM uses a learning-rate schedule from 0.5 to 0.01 and a final neighborhood width of 0.1. GMM uses `max_iter=200`, `tol=1e-4`, covariance regularization of `1e-6`, three initializations, and random state 42.

## Clustering results

The following table reports the selected clustering configurations in the saved analysis. All metrics are calculated in the two-dimensional PCA space; DBSCAN metrics exclude noise points, as described above.

| Dataset | Algorithm | Clusters | Coverage | Silhouette ↑ | DBI ↓ | CHI ↑ |
|---|---|---:|---:|---:|---:|---:|
| `Spikes` | K-Means++ | 2 | 100.00% | 0.6113 | 0.5723 | 80.5271 |
| `Spikes` | Hierarchical | 2 | 100.00% | 0.6234 | 0.5093 | 80.1942 |
| `Spikes` | SOM | 3 | 100.00% | 0.5537 | 0.5865 | 126.5420 |
| `Spikes` | DBSCAN | 2 | 86.67% | 0.7486 | 0.2653 | 103.4515 |
| `Spikes` | GMM | 4 | 100.00% | 0.1544 | 1.2827 | 37.4000 |
| `Zebra Finch` | K-Means++ | 2 | 100.00% | 0.7557 | 0.5744 | 11266.2452 |
| `Zebra Finch` | Hierarchical | 2 | 100.00% | 0.9444 | 0.0395 | 312.8611 |
| `Zebra Finch` | SOM | 2 | 100.00% | 0.7557 | 0.5744 | 11266.2452 |
| `Zebra Finch` | DBSCAN | 3 | 98.60% | 0.6460 | 0.3998 | 53.4637 |
| `Zebra Finch` | GMM | 6 | 100.00% | 0.1770 | 1.4875 | 3910.8237 |

### Interpreting the metrics alongside cluster geometry

The scores alone do not identify a universally best clustering solution:

- In `Spikes`, DBSCAN has the highest Silhouette (0.7486) and lowest DBI (0.2653), but it excludes 8 of 60 samples as noise, giving **86.67% coverage**.
- In `Zebra Finch`, hierarchical clustering has very high Silhouette (0.9444) and very low DBI (0.0395), yet its two clusters contain **6,914 and 1 sample**, respectively. This is a degenerate, highly imbalanced partition and illustrates why a strong internal score is not sufficient evidence of a meaningful grouping.
- The selected K-Means++ and SOM solutions for `Zebra Finch` each contain clusters of **6,119 and 796 samples**. Their reported SC, DBI, and CHI values are identical in the saved analysis. These partitions are more balanced than the hierarchical result, although they are still imbalanced.
- The selected DBSCAN solution for `Zebra Finch` labels 97 samples as noise and produces clusters of 6,809, 5, and 4 samples. Its coverage is high, but the cluster-size distribution is still strongly skewed.

Consequently, the analysis combines quantitative metrics with visual inspection in PCA space, cluster-size checks, and consideration of the signal-processing context. The clusters should be treated as candidate waveform groupings, not as confirmed neuron classes.

## Stimulus-conditioned analysis (`Zebra Finch`)

For the downstream stimulus analysis, the notebook explicitly uses the **K-Means++** labels from `Zebra Finch`. The three stimulus classes are `BOS`, `Tones`, and `White Noise`, taken from the event codes in the MATLAB file. Each usable stimulus onset is evaluated with a 1 s pre-onset and 1 s post-onset window. Events without complete, non-overlapping windows or overlapping the excluded artifact intervals are omitted.

Of 53 stimulus events, **51 trials** were retained: 15 `BOS`, 20 `Tones`, and 16 `White Noise`. The notebook summarizes pre/post firing rates and waveform features (`PeakZ`, peak-to-peak amplitude, and RMS) within each cluster, then applies Kruskal–Wallis tests across the three stimulus classes, Holm correction for multiple testing, and Mann–Whitney U post-hoc comparisons when an omnibus test remains significant.

#### Descriptive post-stimulus firing rates

| K-Means++ cluster | BOS (Hz) | Tones (Hz) | White Noise (Hz) |
|---|---:|---:|---:|
| 0 | 20.60 | 43.30 | 35.81 |
| 1 | 4.40 | 9.50 | 5.94 |

These rates are descriptive. After Holm correction, **post-stimulus firing-rate differences across stimulus classes did not remain statistically significant** in either cluster (adjusted p = 0.06319 for cluster 0 and 0.37323 for cluster 1).

In cluster 1, the omnibus tests for `PeakZ` and peak-to-peak waveform amplitude did remain significant after correction (adjusted p = 0.01633 and 0.01386). In the corrected pairwise tests, `BOS` versus `White Noise` was significant for both `PeakZ` (adjusted p = 0.00740) and peak-to-peak amplitude (adjusted p = 0.00447). The other pairwise contrasts did not remain significant after correction. These findings are limited to this recording and analysis pipeline and should not be generalized without replication.

## Reproducibility

### Dependencies

The notebook uses Python and the following packages:

```bash
pip install numpy scipy scikit-learn pandas matplotlib seaborn jupyter
```

### Input files

The notebook expects two MATLAB `.mat` files:

- `zebra_finch_data.mat`, containing `rawSig`, `fs`, and `events`.
- `Spikes.mat`, containing the pre-extracted `Spikes` waveform matrix.

The uploaded analysis materials do not include these data files. Before running the notebook, update the path in `ZEBRA_PATH` and the default paths in `process_zebra_finch()` and `process_spikes_mat()` to locations on your system. The current notebook contains Windows-specific absolute paths. Then run the notebook cells in order, because later sections use objects produced by the preprocessing and search cells.

## Limitations

- Clustering is performed in the first two principal components; the dropped dimensions may contain relevant waveform structure.
- The internal indices measure geometric separation, not biological validity or correspondence to known neuron identities.
- Highly imbalanced partitions can obtain deceptively strong internal scores; coverage and cluster sizes must be examined alongside the metrics.
- DBSCAN's selected configurations allow 0% as the minimum coverage threshold, so the search does not enforce a stricter lower bound on retained samples.
- Stimulus-response results come from one recorded dataset and 51 usable stimulus trials. They are exploratory and require replication before drawing broader biological conclusions.

## Project files

- [`clustring_spike.ipynb`](clustring_spike.ipynb) — EDA, preprocessing, custom clustering implementations, metric calculations, parameter search, visual diagnostics, and stimulus analysis.
- [`report.pdf`](report.pdf) — detailed Persian report accompanying the notebook.
