# GitHub Developer Network Analysis

Can a developer's position in the GitHub network help predict what kind of developer they are? This project analyses a network of 37,700 GitHub developers, then measures how much network features improve a model that separates Web developers from Machine Learning developers.

**Stack:** Python · NetworkX · python-louvain · Graphistry · scikit-learn · Pandas · Matplotlib

## Results

Each model was trained twice on the same stratified split: once with profile features only, and once with network features added.

| Model | Features | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---:|---:|---:|---:|---:|
| Logistic Regression | Profile | 0.816 | 0.633 | 0.683 | 0.657 | 0.848 |
| Logistic Regression | Profile + network | 0.812 | 0.616 | **0.726** | **0.667** | **0.864** |
| Random Forest | Profile | 0.835 | 0.765 | 0.522 | 0.620 | 0.840 |
| Random Forest | Profile + network | **0.841** | **0.788** | 0.525 | 0.630 | 0.860 |

Network features raised F1 and ROC-AUC for both models. The gain is modest but consistent. With Logistic Regression, the number of Machine Learning developers found in the test set rose from 1,331 to 1,415.

About 74% of developers are Web developers, so the models use balanced class weights and are judged on F1 and ROC-AUC rather than accuracy alone.

## How it works

1. **Clean the data:** normalise edges, then check for self-loops, duplicates and missing values.
2. **Build the graph:** developers are nodes and mutual follows are edges.
3. **Analyse the structure:** degree distribution, clustering coefficient and connected components.
4. **Measure importance:** degree, PageRank, eigenvector, betweenness and closeness centrality.
5. **Find communities:** Louvain community detection, scored with modularity.
6. **Build features:** profile features are compressed with Truncated SVD, then joined with the network features.
7. **Classify and compare:** confusion matrices, ROC curves and feature importance for each setting.

## Dataset

[MUSAE GitHub Social Network](https://snap.stanford.edu/data/github-social.html) from Stanford SNAP:

- `musae_git_edges.csv`: mutual follows
- `musae_git_target.csv`: developer labels
- `musae_git_features.json`: profile features

## Getting started

1. Download the three dataset files and place them next to the notebook.
2. Install the libraries:
   ```bash
   pip install networkx python-louvain graphistry scikit-learn pandas matplotlib seaborn
   ```
3. Open `github_sna.ipynb` in Google Colab or Jupyter and run the cells in order. The interactive Graphistry view needs a free Graphistry account.

Built as a team project.
