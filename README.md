# Data-Mining-UPF: Project Portfolio

*Hi, I'm Biel! This repository showcases my ability to extract actionable insights from massive datasets. It contains a series of projects completed as part of a university course on Massive Datasets and Data Mining at UPF. These projects demonstrate a comprehensive understanding of data processing, machine learning algorithms, and scalable data analysis techniques applied to real-world datasets.*

## 🛠 Technologies & Tools Used
- **Languages:** Python
- **Data Manipulation:** Pandas, NumPy
- **Machine Learning & Modeling:** Scikit-Learn, SciPy
- **Environment:** Jupyter Notebooks

## 🧠 Core Competencies Demonstrated
- **Data Preprocessing & Cleaning:** Handling missing values, data normalization, and feature engineering.
- **Unsupervised Learning & Pattern Discovery:** Association rule mining, outlier detection, and finding similar items in large datasets.
- **Recommendation Systems:** Building both content-based and item-based collaborative filtering engines.
- **Advanced Data Handling:** Time-series forecasting and streaming data algorithms.

---

## 🚀 Project Highlights

### [Lab 1 & 2: Data Preparation & Exploratory Data Analysis (EDA)](./Lab%201%20&%202/ps01_02_data_preparation_102_BielMongeOrtiz.ipynb)
- **Focus:** Data Cleaning, Feature Engineering, EDA
- **Dataset:** Device specifications database (`device_db.csv`)
- **Description:** This foundational project focused on preparing a raw dataset for downstream machine learning tasks. It involved handling missing data, outlier treatment, and transforming variables to ensure data quality and integrity before modeling.
- **Key Result:** Successfully cleaned and transformed a messy raw dataset into a robust format ready for predictive modeling.

### [Lab 3: Scalable Near-Duplicate Detection](./Lab%203/ps03_near_duplicates_102_BielMongeOrtiz.ipynb)
- **Focus:** Locality-Sensitive Hashing (LSH), MinHash, Jaccard Similarity
- **Dataset:** COVID-19 Lockdown Tweets in Catalonia (`CovidLockdownCatalonia.json.gz`)
- **Description:** Implemented algorithms to efficiently find near-duplicate documents within a large corpus of text data. This project showcased how to scale similarity searches beyond brute-force $O(N^2)$ comparisons using MinHashing and LSH techniques.
- **Key Result:** Drastically reduced the computational complexity of finding similar text documents in a massive JSON dataset.

### [Lab 4: Market Basket Analysis & Association Rules](./Lab%204/ps04_association_rules_102_BielMongeOrtiz.ipynb)
- **Focus:** Apriori Algorithm, FP-Growth, Support/Confidence/Lift Metrics
- **Dataset:** Instacart Transactions (`instacart-transactions.csv.gz`)
- **Description:** Mined a large retail dataset to discover hidden patterns in customer purchasing behavior. Extracted meaningful association rules to identify which products are frequently bought together, a technique widely used for product placement and cross-selling.
- **Key Result:** Uncovered strong purchasing associations to inform potential cross-selling strategies.

### [Lab 5: Content-Based Recommendation System](./Lab%205/ps05_content_based_recsys_102_BielMongeOrtiz.ipynb)
- **Focus:** TF-IDF, Vector Space Model, Cosine Similarity
- **Dataset:** MovieLens 32M (`ml32m-*`)
- **Description:** Built a recommendation engine that suggests movies to users based on the content (genres, tags) of the movies they have highly rated in the past. This project involved natural language processing techniques to build item profiles.
- **Key Result:** Developed a functional recommendation system that accurately maps user preferences to item metadata.

### [Lab 6: Collaborative Filtering Recommendation System](./Lab%206/ps06_item_based_recsys_102_BielMongeOrtiz.ipynb)
- **Focus:** Item-Based Collaborative Filtering, Matrix Factorization
- **Dataset:** MovieLens 32M (`ml32m-*`)
- **Description:** Developed a collaborative filtering model that leverages the "wisdom of the crowd." The system recommends movies by finding similarities between items based on user rating patterns, providing a different approach compared to the content-based system.
- **Key Result:** Implemented an item-item similarity matrix capable of generating personalized recommendations based on crowd behavior.

### [Lab 7: Anomaly & Outlier Detection](./Lab%207/ps07_outlier_analysis_102_BielMongeOrtiz.ipynb)
- **Focus:** Unsupervised Anomaly Detection (e.g., Isolation Forest, Local Outlier Factor)
- **Dataset:** Medical datasets (`annthyroid.csv`, `cardio.csv`)
- **Description:** Applied machine learning algorithms to identify rare items, events, or observations which raise suspicions by differing significantly from the majority of the data. This has direct applications in fraud detection and medical diagnosis.
- **Key Result:** Successfully identified statistically significant anomalies in medical data using advanced unsupervised techniques.

### [Lab 8: Data Stream Mining](./Lab%208/ps08_data_streams_102_BielMongeOrtiz.ipynb)
- **Focus:** Streaming Algorithms, Reservoir Sampling, Bloom Filters, Count-Min Sketch
- **Dataset:** Movie Dialogues (`movie_lines.tsv.gz`)
- **Description:** Addressed the challenge of analyzing continuous, high-volume data streams where data cannot be stored in memory. Implemented algorithms designed to provide approximate answers within strict memory and time bounds.
- **Key Result:** Processed high-volume text streams efficiently with strictly bounded memory usage.

### [Lab 9: Time-Series Forecasting](./Lab%209/ps09_forecasting_102_BielMongeOrtiz.ipynb)
- **Focus:** Time-Series Analysis, ARIMA, Trend/Seasonality Decomposition
- **Dataset:** AEMET Barcelona Airport Weather Data 2016-2025 (`aemet-barcelona-airport-2016-2025.json`)
- **Description:** Analyzed historical weather data to model temporal patterns and forecast future values. This project demonstrated the ability to handle sequential data, account for seasonality and trends, and evaluate forecasting models.
- **Key Result:** Modeled complex seasonal trends to predict future weather patterns using historical JSON data.
