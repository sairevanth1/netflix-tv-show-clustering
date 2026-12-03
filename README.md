# netflix-tv-show-clustering
TV show clustering using K-Means and Hierarchical Clustering on Netflix metadata.

# Netflix TV Show Clustering

## Project Overview

This project explores unsupervised machine learning techniques to group TV shows using metadata from a Netflix titles dataset.

The objective is to identify similarities between TV shows based on characteristics such as the number of seasons, release year, maturity rating, genre count, and country count.

The project applies K-Means and Hierarchical Clustering to explore how different clustering approaches organise content and how feature selection influences the resulting clusters.

## Objectives

- Prepare and clean the TV show dataset.
- Engineer numerical features for clustering.
- Standardise features before applying distance-based algorithms.
- Use the Elbow Method to determine a reasonable number of clusters.
- Apply K-Means clustering and interpret the resulting groups.
- Perform Hierarchical Clustering and compare its results with K-Means.
- Examine the impact of removing the country-count feature.

## Dataset

The analysis uses a Netflix titles dataset containing information about movies and TV shows.

The dataset includes attributes such as:

- Title and content type
- Director and cast
- Country
- Date added and release year
- Maturity rating
- Duration
- Genres
- Description

Only records classified as **TV Shows** were included in this analysis.

- Initial TV show records: 2,410
- Records retained after handling missing or unmapped maturity ratings: 2,408

## Feature Engineering

Five numerical features were created for the original clustering analysis:

| Feature | Description |
|---|---|
| `seasons` | Number of seasons |
| `release_year` | Year the show was released |
| `age_level` | Numerical representation of maturity rating |
| `n_genres` | Number of listed genres |
| `n_countries` | Number of associated countries |

The features were standardised using Scikit-learn's `StandardScaler` to ensure that variables with larger numerical ranges did not dominate the distance calculations.

## Methodology

### 1. K-Means Clustering — Original Model

The first K-Means model used all five engineered features.

- Examined inertia values for K values from 1 to 8.
- Used the Elbow Method to identify a reasonable number of clusters.
- Selected **K = 4** for the analysis.
- Set `random_state=42` and `n_init=10` for reproducibility.
- Examined cluster sizes and average feature values to interpret the resulting groups.

### 2. Hierarchical Clustering

Hierarchical Clustering was performed on a reproducible sample of 40 TV shows.

- Selected the sample using `random_state=42`.
- Applied Ward linkage.
- Visualised the hierarchy using a dendrogram.
- Cut the hierarchy into four clusters.
- Compared the resulting assignments with K-Means using a cross-tabulation.

### 3. K-Means Clustering — Reduced Feature Model

A second K-Means model was created after excluding `n_countries`.

The reduced model used four features:

- `seasons`
- `release_year`
- `age_level`
- `n_genres`

The same number of clusters (**K = 4**) and random state were retained. The reduced model was independently standardised and compared with the original model to examine how removing country information influenced the clustering structure.

## Visualisations

### 1. Elbow Method

The Elbow Method was used to examine the relationship between the number of clusters and within-cluster sum of squared distances (inertia). K = 4 was selected as a reasonable choice.

<img width="713" height="470" alt="elbow_method" src="https://github.com/user-attachments/assets/643f8477-2913-420f-9e68-5b02c19432c9" />

### 2. Hierarchical Clustering Dendrogram

A dendrogram was generated using Ward linkage to visualise the hierarchical relationships among the 40 sampled TV shows.

<img width="1151" height="551" alt="Dendrogram" src="https://github.com/user-attachments/assets/8f7c7030-75eb-468a-9fd7-1ac9ebbb97eb" />

### 3. Original K-Means Cluster Profile — Five Features

This visualisation compares the average metadata characteristics of the four clusters using all five engineered features, including country count.

<img width="820" height="276" alt="original_set_features" src="https://github.com/user-attachments/assets/cc51f980-3e23-42d0-afd2-d77f54e69311" />

### 4. Reduced K-Means Cluster Profile — Four Features

This visualisation shows the cluster profiles after removing country count, allowing us to examine how feature reduction influences the clustering structure.

<img width="785" height="276" alt="reduced_features" src="https://github.com/user-attachments/assets/f2fffa74-9e69-4582-b8a0-735c1709a2c3" />

## Key Findings

The original five-feature K-Means model produced four clusters:

- **Cluster 0:** Relatively recent shows with a lower average maturity-rating level.
- **Cluster 1:** Longer-running shows, averaging approximately 6.4 seasons.
- **Cluster 2:** A large group of relatively recent shows with higher average maturity-rating levels and more listed genres.
- **Cluster 3:** A smaller group with a notably higher average number of associated countries.

The reduced four-feature model produced a different cluster structure, including a distinct group of older content with an average release year of approximately 1991.

Although the overall cluster-size distributions remained broadly similar after removing the country-count feature, the cluster profiles changed. This suggests that country information influences how the shows are grouped.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- SciPy
- Jupyter Notebook
- Google Colab

## Limitations

- The analysis is based on content metadata rather than actual user viewing behaviour.
- The clusters do not represent Netflix's internal recommendation system or proprietary recommendation data.
- K-Means results depend on feature selection, scaling, and the chosen number of clusters.
- Hierarchical Clustering was performed on a sample of 40 shows rather than the complete dataset.
- Cluster labels represent similarities in the selected metadata features and should not be interpreted as definitive content categories.

## Conclusion

This project demonstrates how unsupervised learning can be used to explore and organise TV show content based on metadata.

By comparing K-Means and Hierarchical Clustering, and examining the impact of feature reduction, the analysis highlights both the usefulness and limitations of metadata-based clustering.

---

**Project Type:** Unsupervised Machine Learning  
**Primary Techniques:** K-Means Clustering and Hierarchical Clustering  
**Selected Number of Clusters:** 4
