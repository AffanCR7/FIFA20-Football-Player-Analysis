# FIFA 20 Football Player Performance Analysis & Skill-Based Clustering

<p align="center">
  <img src="assets/FIFA_20_Football_Analytics_Dashboard.png" alt="FIFA 20 Football Analytics Dashboard Banner" width="100%">
</p>

<p align="center">
  <b>Exploratory Data Analysis | Player Performance | Machine Learning | Skill-Based Clustering</b>
</p>

<p align="center">
  Python • Pandas • NumPy • Matplotlib • Seaborn • Scikit-learn • Jupyter Notebook
</p>

---

## Project Overview

This project explores FIFA 20 football player data through Exploratory Data Analysis (EDA), statistical analysis, data visualization, and unsupervised machine learning.

The objective is to understand football player characteristics, investigate performance trends, compare player attributes, and identify groups of players with similar skill profiles using clustering algorithms.

The project was completed as part of my DataMites Data Science internship project work.

## Project Objectives

- Analyze and understand the FIFA 20 player dataset.
- Perform data cleaning and preprocessing.
- Identify the top 10 countries by player count.
- Investigate the relationship between player age and overall rating.
- Compare wages among Strikers, Right Wingers, and Left Wingers.
- Explore football player skill attributes.
- Apply and evaluate different unsupervised clustering algorithms.
- Identify meaningful player groups based on skill similarities.

## Dataset Information

| Description | Details |
|---|---|
| Dataset | FIFA 20 Players Dataset |
| Original file | `players_20.csv` |
| Total records | 18,278 |
| Total columns | 104 |
| Outfield players | 16,242 |
| Goalkeepers | 2,036 |

**Dataset availability:** The dataset is excluded from this GitHub repository. Obtain it from an authorized source and place `players_20.csv` inside the `Data/` folder before running the notebook.

## Technologies & Libraries

| Technology | Usage |
|---|---|
| Python | Programming and analysis |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and clustering |
| Jupyter Notebook | Interactive analysis |

## Project Workflow

1. Dataset loading and inspection.
2. Data cleaning and preprocessing.
3. Exploratory Data Analysis.
4. Statistical analysis and visualization.
5. Outfield player filtering.
6. Selection of 29 player skill attributes.
7. Feature scaling using StandardScaler.
8. Implementation of clustering algorithms.
9. Model evaluation and comparison.
10. Interpretation of results and insights.

## Machine Learning Algorithms

Four unsupervised machine learning algorithms were implemented:

- **K-Means Clustering:** Groups players based on similarities in their skill attributes.
- **Agglomerative Clustering:** Identifies hierarchical relationships between players.
- **DBSCAN:** Explores density-based clusters and noise.
- **Gaussian Mixture Model (GMM):** Identifies probabilistic player groups.

### Clustering Model Evaluation

The models were evaluated using three metrics:

- Silhouette Score – higher is better.
- Davies-Bouldin Index – lower is better.
- Calinski-Harabasz Index – higher is better.

| Algorithm | Silhouette Score | Davies-Bouldin Index | Calinski-Harabasz Index |
|---|---:|---:|---:|
| K-Means (3 clusters) | 0.2086 | 1.5941 | 939.80 |
| Agglomerative (3 clusters) | 0.1644 | 1.5727 | 716.17 |
| Gaussian Mixture Model (3 clusters) | 0.2035 | 1.5845 | 913.44 |
| DBSCAN | N/A | N/A | N/A |

**Final model selection:** K-Means with three clusters was selected as the preferred balanced and interpretable solution for this project. DBSCAN produced one cluster in the evaluated configuration, so the clustering metrics were not applicable.

## Key Analysis & Findings

### 1. Top 10 Countries by Player Count

The analysis identified the following countries with the highest number of players:

| Country | Player Count |
|---|---:|
| England | 1,667 |
| Germany | 1,216 |
| Spain | 1,035 |
| France | 984 |
| Argentina | 886 |
| Brazil | 824 |
| Italy | 732 |
| Colombia | 591 |
| Japan | 453 |
| Netherlands | 416 |

### 2. Player Age vs Overall Rating

Analyzed average overall ratings across different player age groups to understand performance trends throughout players' careers.

The analysis showed that average ratings generally remain strong through the late twenties and early thirties. These trends should be interpreted as patterns in the FIFA 20 dataset rather than a universal rule about player development.

### 3. Offensive Player Wage Analysis

Compared the average wages of Strikers, Right Wingers, and Left Wingers.

| Position | Average Wage |
|---|---:|
| Right Winger | €15,848.24 |
| Left Winger | €14,037.04 |
| Striker | €10,152.59 |

The median wages were also examined because a small number of highly paid players can influence average wage comparisons.

### 4. Skill-Based Player Clustering

Selected 29 outfield-player skill attributes and applied feature scaling before clustering.

The K-Means model grouped players into three clusters based on similarities in their football skills.

This helped explore different player skill profiles without using the overall rating or position as clustering input features.

## Project Screenshots

### 1. Dataset Overview

![Dataset Overview](assets/01_dataset_overview.png)

### 2. Exploratory Data Analysis

![EDA Visualizations](assets/02_eda_visualizations.png)

### 3. KMeans Player Clusters

![KMeans Clusters](assets/04_kmeans_clusters.png)

### 4. Key Insights

![Key Insights](assets/05_key_insights.png)

## Repository Structure

```text
FIFA20-Football-Player-Analysis/
│
├── assets/
│   ├── FIFA_20_Football_Analytics_Dashboard.png
│   ├── 01_dataset_overview.png
│   ├── 02_eda_visualizations.png
│   ├── 04_kmeans_clusters.png
│   └── 05_key_insights.png
│
├── Data/
│   └── players_20.csv  (excluded from GitHub)
│
├── notebooks/
│   └── Player_Analysis.ipynb
│
├── .gitignore
├── readme.md
└── requirements.txt
```

## How to Run This Project

### 1. Clone the repository

```bash
git clone https://github.com/AffanCR7/FIFA20-Football-Player-Analysis.git
```

### 2. Navigate to the project directory

```bash
cd FIFA20-Football-Player-Analysis
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the environment

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 5. Install the dependencies

```bash
pip install -r requirements.txt
```

### 6. Add the dataset

Obtain the authorized `players_20.csv` dataset and place it inside the `Data/` folder.

The expected location is:

```text
Data/players_20.csv
```

### 7. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 8. Open the analysis notebook

Open `notebooks/Player_Analysis.ipynb`.

### 9. Run the notebook

Execute the notebook cells sequentially to reproduce the analysis and visualizations.

## Skills Demonstrated

- Python Programming
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Data Visualization
- Feature Engineering
- Feature Scaling
- Unsupervised Machine Learning
- K-Means Clustering
- Model Evaluation and Interpretation
- Jupyter Notebook

## Author

**Affan Faroqui**

B.Tech – Information Technology (2026)

GitHub: [AffanCR7](https://github.com/AffanCR7)

Project Repository: [FIFA 20 Football Player Analysis](https://github.com/AffanCR7/FIFA20-Football-Player-Analysis)

---

*This project demonstrates practical applications of Python-based data analysis and unsupervised machine learning using FIFA 20 football player data.*