# GitHub Developer Network: Social Network Analysis and Node Classification

Team project for the Introduction to Social Networks course (Faculty of Computing and Data Science, Alexandria University).

The project uses the MUSAE GitHub social network (developers as nodes, mutual follows as edges, profile features and a Web vs Machine Learning developer label) to answer one question: do network features improve the classification of developers?

## What is in the notebook

1. **Data understanding and cleaning:** edges, target labels and profile features (musae_git_edges.csv, musae_git_target.csv, musae_git_features.json).
2. **Graph construction and visualisation:** NetworkX graph and an interactive Graphistry view.
3. **Network analysis:** degree and degree distribution, clustering coefficient, connected components, and degree, PageRank, eigenvector, betweenness and closeness centrality.
4. **Community detection:** Louvain communities and modularity.
5. **Classification:** Logistic Regression and Random Forest trained on profile features alone and on profile plus SNA features, with the same stratified split, compared with metrics, confusion matrices and ROC curves. Adding SNA features raised the number of Machine Learning developers that Logistic Regression found.

## Tech stack

Python, NetworkX, Graphistry, python-louvain, Pandas, scikit-learn, Matplotlib, Google Colab.
