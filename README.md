# Anime Network Analysis — Expanded

## Project Overview

For our INST414 semester project, we expanded on Devante's original Module 1 assignment by increasing our dataset from 10 to 30 anime and incorporating K-means clustering from Module 3.

**Authors:** Devante Thompson and Joshua Dada

**Original Article:** [How Connected Are My Favorite Anime on Wikipedia?](https://medium.com/inst414-data-science-tech/how-connected-are-my-favorite-anime-on-wikipedia-93f749af1893)

## Motivating Question

How can Crunchyroll use connections and similarities between anime to improve content discovery and recommendations?

## Dataset and Methods

- Data source: Wikipedia API
- 30 anime
- 10,584 Wikipedia hyperlinks
- 154 directed network connections
- Network Science (Module 1)
- K-means Clustering (Module 3) 

## Reproducing the Analysis

Required Python libraries:

- pandas
- networkx
- matplotlib
- scikit-learn

Download the repository and keep both JSON files in the same folder as the final Jupyter notebook. Open the notebook in JupyterLab, restart the kernel, and run all cells.

## Limitations

Just because two anime have similar network characteristics does not necessarily mean they are similar in terms of their content or audience. Additional data would be needed to determine whether our findings could improve recommendations.

## Course

University of Maryland | INST414 | Fall 2026
