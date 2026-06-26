# Zomato Restaurant Clustering Capstone

## Project Overview

This project analyzes Zomato restaurant metadata and customer reviews to understand restaurant performance, customer sentiment, cuisine patterns, pricing behavior, and review trends. Since there is no fixed target variable to predict, this project uses unsupervised machine learning to cluster restaurants into meaningful business segments.

The final goal is to help identify groups such as premium high-rated restaurants, value-for-money restaurants, popular customer favorites, and restaurants that may need improvement.

## Objective

- Analyze Zomato restaurant and review data.
- Clean and prepare review-level and restaurant-level data.
- Perform exploratory data analysis using visualizations.
- Analyze customer sentiment from review text.
- Create restaurant-level features from customer reviews.
- Apply clustering algorithms to segment restaurants.
- Interpret clusters in a business-friendly way.

## Dataset Files

The project uses two main datasets:

1. `Zomato Restaurant names and Metadata.csv`
   - Restaurant name
   - Zomato link
   - Approximate cost
   - Collections
   - Cuisines
   - Timings

2. `Zomato Restaurant reviews.csv`
   - Restaurant name
   - Reviewer name
   - Review text
   - Rating
   - Reviewer metadata
   - Review time
   - Number of pictures

## Files In This Repository

- `Zomato_Restaurant_Clustering_Capstone.ipynb`  
  Main Colab notebook containing the complete project workflow.

- `Zomato Restaurant names and Metadata.csv`  
  Restaurant metadata dataset.

- `Zomato Restaurant reviews.csv`  
  Customer reviews dataset.

- `zomato_restaurant_clustered_output.csv`  
  Final restaurant-level output with cluster labels.

- `kmeans_zomato_clustering_model.pkl`  
  Saved final KMeans clustering model artifact.

- `Zomato project.pptx`  
  Original project reference/presentation file.

## Tools And Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Pickle
- Google Colab

## Project Workflow

### 1. Data Loading

The two CSV files are loaded into pandas DataFrames. One dataset contains restaurant metadata, and the other contains customer reviews.

### 2. Data Understanding

The notebook checks:

- Dataset shape
- Column names
- Data types
- Missing values
- Duplicate values
- Descriptive statistics

### 3. Data Cleaning

Important cleaning steps include:

- Converting `Cost` into numeric format.
- Converting `Rating` into numeric format.
- Handling invalid rating values such as `Like`.
- Filling missing review text.
- Filling missing restaurant collection and timing values.
- Removing duplicate review rows.
- Converting review time into datetime format.

### 4. Feature Extraction

New features are created from the review data:

- Review length
- Reviewer review count
- Reviewer follower count
- Review year
- Review month
- Sentiment score
- Sentiment label

### 5. Exploratory Data Analysis

The notebook includes visualizations such as:

- Rating distribution
- Top restaurants by review count
- Top restaurants by average rating
- Cost distribution
- Cost vs average rating
- Most common cuisines
- Review length distribution
- Pictures vs rating
- Monthly review trend
- Sentiment distribution
- Correlation heatmap

### 6. Sentiment Analysis

A simple lexicon-based sentiment analysis approach is used. Review text is cleaned and scored based on positive and negative words. Each review is labeled as:

- Positive
- Neutral
- Negative

### 7. Hypothesis Testing

Three statistical tests are performed:

- Comparing ratings of high-cost and low-cost restaurants.
- Comparing ratings of reviews with pictures and without pictures.
- Checking association between sentiment category and rating category.

### 8. Feature Engineering For Clustering

Review-level data is aggregated into restaurant-level data. Final clustering features include:

- Review count
- Average rating
- Rating standard deviation
- Average pictures
- Average review length
- Average reviewer reviews
- Average reviewer followers
- Average sentiment
- Positive review ratio
- Negative review ratio
- Cost
- Cuisine encoded features

### 9. Scaling And PCA

The selected features are scaled using `StandardScaler` because KMeans is distance-based. PCA is used to reduce the data into two dimensions for cluster visualization.

### 10. Clustering

The notebook uses:

- KMeans Clustering
- Agglomerative Clustering

The number of clusters is selected using:

- Elbow Method
- Silhouette Score

KMeans is selected as the final model because it is simple, interpretable, and suitable for restaurant segmentation.

### 11. Cluster Interpretation

The final clusters are interpreted using average feature values. Cluster labels are converted into business-friendly names such as:

- Premium High-Rated Restaurants
- Value-for-Money Customer Favorites
- Improvement Needed Restaurants
- Niche / Moderate Performance Restaurants

## Final Output

The project generates:

- `zomato_restaurant_clustered_output.csv`
  - Contains restaurants with assigned cluster labels and cluster names.

- `kmeans_zomato_clustering_model.pkl`
  - Contains the saved scaler, PCA object, KMeans model, selected features, and cluster names.

## How To Run The Project

1. Open Google Colab.
2. Upload `Zomato_Restaurant_Clustering_Capstone.ipynb`.
3. Upload the two CSV files:
   - `Zomato Restaurant names and Metadata.csv`
   - `Zomato Restaurant reviews.csv`
4. Click `Runtime > Run all`.
5. After execution, download the generated output files if needed.

## Business Impact

This project can help Zomato understand customer satisfaction and restaurant positioning. The restaurant clusters can support better recommendations, targeted promotions, restaurant quality improvement, and customer experience analysis.

## Conclusion

The project successfully converts raw restaurant and review data into useful business insights. By combining EDA, sentiment analysis, feature engineering, and clustering, the project identifies meaningful restaurant segments that can help both customers and the business make better decisions.
