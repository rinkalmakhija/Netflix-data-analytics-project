# Netflix Movies and TV Shows Clustering

An unsupervised machine learning project focused on analyzing, visualising, and clustering Netflix's dataset of movies and TV shows[cite: 1]. The dataset originates from Flixable (a third-party Netflix search engine) and reflects titles available on the platform as of 2019[cite: 1].

---

## Project Overview

The goal of this project is to perform Exploratory Data Analysis (EDA) on Netflix's library and build text-based clustering models using unsupervised learning[cite: 1]. By engineering features from metadata such as descriptions, cast, directors, and genres, the model groups similar movies and TV shows together to derive actionable content insights[cite: 1].

### Key Objectives
* Conduct exploratory data analysis to discover trends across release years, durations, and ratings[cite: 1].
* Examine content distribution across different geographical regions[cite: 1].
* Evaluate historical trends to answer whether Netflix has shifted focus toward TV shows over movies[cite: 1].
* Preprocess textual attributes and apply clustering algorithms to group similar content together[cite: 1].

---

## Dataset Summary

* **Total Records:** 7,787[cite: 1]
* **Total Features:** 12[cite: 1]
* **Data Types:** 1 Numerical, 11 Text/Categorical[cite: 1]

### Attributes
| Column | Description |
| :--- | :--- |
| `show_id` | Unique identifier for each title[cite: 1] |
| `type` | Content category (`Movie` or `TV Show`)[cite: 1] |
| `title` | Title of the movie or TV show[cite: 1] |
| `director` | Director(s) involved[cite: 1] |
| `cast` | Primary actors involved[cite: 1] |
| `country` | Country/countries of production[cite: 1] |
| `date_added` | Date the content was added to Netflix[cite: 1] |
| `release_year` | Original release year[cite: 1] |
| `rating` | TV/Film age rating[cite: 1] |
| `duration` | Runtime in minutes or number of seasons[cite: 1] |
| `listed_in` | Associated genres[cite: 1] |
| `description` | Short plot summary[cite: 1] |

---

## Project Workflow

1. **Data Cleaning & Feature Engineering**
   * Handled missing values across `director`, `cast`, `country`, `date_added`, and `rating`[cite: 1].
   * Converted `date_added` to datetime format and extracted `year_added`[cite: 1].
   * Standardized string values (e.g., stripping whitespace from country names)[cite: 1].

2. **Exploratory Data Analysis (EDA)**
   * Visualized top actors and directors with the highest content count (e.g., Anupam Kher, Takahiro Sakurai, Shah Rukh Khan)[cite: 1].
   * Tracked content expansion trends over time to analyze changes in streaming catalog composition[cite: 1].
   * Explored country-specific preferences and genre distributions using Plotly and Seaborn[cite: 1].

3. **Text Preprocessing & NLP**
   * Tokenized, cleaned, and removed stopwords from text fields[cite: 1].
   * Applied stemming/lemmatization using NLTK[cite: 1].
   * Converted processed text into numerical feature vectors using `TfidfVectorizer`[cite: 1].

4. **Dimensionality Reduction & Clustering**
   * Applied Principal Component Analysis (PCA) to reduce feature space dimensionality[cite: 1].
   * Implemented **K-Means Clustering** and evaluated performance using the Silhouette Score[cite: 1].
   * Built **Agglomerative Hierarchical Clustering** and generated dendrograms for cluster hierarchy inspection[cite: 1].

---

## Technologies Used

* **Language:** Python[cite: 1]
* **Data Manipulation:** Pandas, NumPy[cite: 1]
* **Data Visualization:** Matplotlib, Seaborn, Plotly, Missingno, WordCloud[cite: 1]
* **NLP:** NLTK, Scikit-learn (TF-IDF Vectorizer)[cite: 1]
* **Machine Learning:** Scikit-learn (KMeans, PCA, Silhouette Score, Agglomerative Clustering), SciPy[cite: 1]

---
