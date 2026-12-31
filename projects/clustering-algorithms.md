# Clustering Algorithms and Performance Engineering

**2026 · Data mining coursework portfolio**

Three related course projects explored numerical clustering, model selection, and algorithmic efficiency. This case study describes the original experiments without redistributing the coursework submissions, input datasets, or individual records.

## 1. K-means on high-dimensional gene-expression features
- NumPy implementations of K-means, PCA, within/between-cluster variance, silhouette and adjusted Rand index.
- 81 recorded combinations of preprocessing, K and random initialization; compare cluster separation with stability.
- Exploratory PCA-space candidate K=8: mean silhouette 0.2481 and seed agreement ARI 0.8015. K=7 had higher silhouette (0.2616); stability was the selection trade-off. Neither is a validated biological classification.

## 2. DBSCAN and preprocessing sensitivity
- Custom density-based expansion and silhouette evaluation, comparing 128 preprocessing and parameter combinations.
- Selected exploratory result: five clusters, coverage 98.13%, silhouette 0.4869. Self-neighbor exclusion follows the course's convention.
- No disease ground truth was used; these are clustering diagnostics, not diagnostic accuracy.

## 3. Grid-indexed DBSCAN
A spatial grid replaces the full pairwise distance matrix for two-dimensional inputs. Exact distance filtering and ordered neighbor expansion preserve the algorithm's result under the tested conditions.

| 10,000 points | Original DBSCAN | Grid DBSCAN |
|---|---:|---:|
| Median wall-clock time | 0.8044 s | 0.4258 s |
| Median peak process RSS | 1,621.25 MiB | 100.55 MiB |

The original recorded benchmark used fresh processes, one BLAS thread, and three trials per condition. Label and point-type hashes were used to compare correctness. Peak RSS includes the process baseline; these hardware-specific results do not guarantee the same speedup for other distributions. Dense inputs can still produce costly neighborhoods.

**Skills:** NumPy, statistical learning, unsupervised learning, experimental design, time and memory complexity, reproducibility.

## Runnable demo
[Clustering algorithms demo](https://github.com/Siyul-sta/clustering-algorithms-demo) contains anonymized algorithm modules, a new synthetic benchmark and automated tests, without the original course data or submission reports.
