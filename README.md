# What Are These People Talking About?

**Project 5 — Group D | Unsupervised Learning**

## Project Overview

In this project, we explore discussion posts from the 20 Newsgroups dataset to discover their topics from the words they contain. The selected categories are `sci.space`, `comp.graphics`, `rec.autos` and `rec.sport.baseball`. We remove headers, footers, quoted replies and posts with fewer than 10 words. We use TF-IDF to represent the text numerically, compare standardized and non-standardized data, and apply TruncatedSVD with 100 components followed by normalization. We compare K-Means, Gaussian Mixture Models and Agglomerative Clustering with Ward linkage. To select the number of clusters, we evaluate k values from 2 to 8 using the Elbow Method, Silhouette Score and BIC, with resampling stability used to resolve disagreements. We examine the 15 highest-weighted words in each cluster, representative posts and cluster-level silhouette scores to support topic naming. True category labels are reserved for the final evaluation using Adjusted Rand Index, a cross-tabulation and cluster purity.

## Findings and Limitations

The notebook is designed to determine whether the discovered groups represent meaningful discussion topics and whether they remain stable when the data is resampled. The final cluster count, stability scores, topic names and agreement with the original categories still need to be recorded after execution. Although the category names are known from the dataset selection, their labels are not used to fit the models or choose the number of clusters. Stable clusters do not necessarily prove that natural topics exist, and a post may discuss multiple topics even though K-Means assigns it to only one cluster. Since we deliberately selected four different categories and removed short posts, we cannot assume that the results generalize to all text datasets. The clustering should not be used to automatically filter or delete posts.

## Running the Notebook

Install the required libraries:

```bash
pip install numpy pandas matplotlib scipy scikit-learn jupyter
```

Open `notebook.ipynb` in Jupyter or VS Code and run the cells in order. The first execution requires internet access to download the dataset. The notebook caches texts and labels separately in `data/` for subsequent offline runs. Complete the initial expectations and assign cluster names before running the final label evaluation.

## Source

- [Project 5 — What is in here?](https://evisp.github.io/ml-handbook/projects/what-is-in-here/)
- Dataset: Scikit-learn 20 Newsgroups
