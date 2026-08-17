Week 3 – Unsupervised Learning and Clustering Analysis

📌 Project Overview

This project applies unsupervised machine learning to perform customer segmentation using the Mall Customers dataset. The main objective is to identify groups of customers with similar characteristics based on their Annual Income and Spending Score.

The project uses K-Means Clustering, with the optimal number of clusters selected using the Elbow Method. The resulting customer segments are visualized and interpreted from a business perspective.

🎯 Objectives

Explore and understand the Mall Customers dataset.

Check data quality and missing values.

Select relevant features for clustering.

Standardize the selected numerical features.

Determine a suitable number of clusters using the Elbow Method.

Apply K-Means clustering using Scikit-learn.

Visualize and analyze the resulting customer segments.

Identify potential business applications of the clusters.

📊 Dataset

Dataset: Mall Customers Dataset

The dataset contains 200 customer records and the following five columns:

Column

Description

CustomerID

Unique customer identifier

Genre

Customer gender

Age

Customer age

Annual Income (k$)

Annual income in thousands of dollars

Spending Score (1-100)

Customer spending score

For the clustering model, the following two features were selected:

Annual Income (k$)

Spending Score (1-100)

These features were selected because they provide useful information about customers' purchasing capacity and spending behaviour.

🛠️ Technologies and Libraries

Python

Pandas – data manipulation and analysis

NumPy – numerical operations

Matplotlib – visualization

Seaborn – statistical visualization

Scikit-learn – preprocessing and K-Means clustering

Jupyter Notebook / Google Colab – development environment

🔄 Methodology

The project follows these major steps:

1. Data Loading

The Mall Customers CSV dataset was loaded using Pandas.

df = pd.read_csv("Mall_Customers.csv")

2. Data Exploration

The dataset was examined using:

df.head()
df.info()
df.describe()
df.isnull().sum()

The dataset contains 200 records, and the missing-value check showed no missing values.

3. Feature Selection

The following features were selected:

X = df[['Annual Income (k$)', 'Spending Score (1-100)']]

4. Feature Scaling

Since K-Means is distance-based, the selected variables were standardized using StandardScaler.

scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

5. Selecting the Number of Clusters

The Elbow Method was used to compare K values from 1 to 10.

The analysis indicated that K = 5 provides a practical and interpretable clustering solution.

6. K-Means Clustering

The final model was implemented using:

kmeans = KMeans(
    n_clusters=5,
    random_state=42,
    n_init=10
)

clusters = kmeans.fit_predict(X_scaled)
df['Cluster'] = clusters

7. Visualization

The clusters were visualized using:

Annual Income vs Spending Score scatter plot

Cluster centroids

Number of customers per cluster

Spending Score boxplot

📈 Clustering Results

Five customer segments were identified.

Cluster

Customers

Avg. Age

Avg. Income (k$)

Avg. Spending Score

Interpretation

0

81

42.72

55.30

49.52

Moderate-income, moderate-spending

1

39

32.69

86.54

82.13

High-income, high-spending

2

22

25.27

25.73

79.36

Low-income, high-spending

3

35

41.11

88.20

17.11

High-income, low-spending

4

23

45.22

26.30

20.91

Low-income, low-spending

🔎 Key Findings

Cluster 0 – Moderate-income, moderate-spending customers

This is the largest segment, containing 81 customers. These customers show balanced income and spending behaviour and may respond well to regular promotions and loyalty programs.

Cluster 1 – High-income, high-spending customers

This segment contains 39 customers and represents a valuable customer group. Premium products, loyalty rewards, and exclusive offers can be targeted toward these customers.

Cluster 2 – Low-income, high-spending customers

This group contains 22 customers. Despite relatively low income, their spending score is high, indicating strong purchase interest. Affordable premium products, promotions, and flexible payment options could be effective.

Cluster 3 – High-income, low-spending customers

This segment contains 35 customers. They have the highest average income but a low spending score. Personalized marketing and improved customer engagement could help increase their spending.

Cluster 4 – Low-income, low-spending customers

This group contains 23 customers and has both low income and low spending. Budget-friendly products, value offers, and cost-effective marketing strategies may be more suitable.

💼 Business Implications

The identified clusters can support data-driven marketing decisions:

🎯 Targeted Marketing: Different customer groups can receive different marketing strategies.

⭐ Customer Retention: High-value customers can receive loyalty rewards and exclusive benefits.

🛍️ Personalized Recommendations: Product recommendations can be tailored to each segment.

💰 Promotional Strategies: Discounts and value offers can be targeted toward appropriate customer groups.

📊 Resource Allocation: Marketing resources can be prioritized toward high-value and high-potential customers.

📁 Project Structure

Week-3-Unsupervised-Learning-Clustering/
│
├── Week_3_Unsupervised_Learning_Clustering.ipynb
├── Mall_Customers.csv
├── Week_3_Clustering_Detailed_Report.docx
├── Week_3_200_Word_Report.docx
└── README.md

🚀 How to Run the Project

1. Clone the repository

git clone <YOUR-GITHUB-REPOSITORY-URL>

2. Open the project

Open the project folder in Jupyter Notebook or Google Colab.

3. Install required libraries

pip install pandas numpy matplotlib seaborn scikit-learn

4. Run the notebook

Open:

Week_3_Unsupervised_Learning_Clustering.ipynb

Run the cells sequentially to reproduce the analysis.

📌 Model Configuration

Parameter

Value

Algorithm

K-Means

Number of clusters

5

Random state

42

Number of initializations

10

Scaling method

StandardScaler

Clustering features

Annual Income, Spending Score

⚠️ Limitations

The clustering analysis uses only two variables: Annual Income and Spending Score. Additional variables such as age, purchase frequency, transaction value, product preferences, and customer history could potentially provide richer customer segmentation.

The cluster labels are also categorical identifiers rather than inherently meaningful rankings. Their meaning comes from examining the characteristics of each group.

🔮 Future Improvements

Future versions of the project could:

Compare K-Means with Hierarchical Clustering.

Experiment with DBSCAN.

Calculate the Silhouette Score to evaluate cluster quality.

Include additional customer attributes.

Perform dimensionality reduction using PCA for visualization.

Develop a customer-segmentation dashboard using Power BI or Tableau.

Build a recommendation or targeted-marketing system based on cluster membership.

🏁 Conclusion

This project demonstrates how unsupervised learning and K-Means clustering can be used to identify meaningful customer segments without predefined target labels.

Using the Mall Customers dataset, five distinct customer groups were identified based on income and spending behaviour. The analysis shows clear differences between high-value, high-potential, moderate, and low-spending customer groups.

The results demonstrate the practical value of clustering for customer segmentation, targeted marketing, personalization, and data-driven business decision-making.

👩‍💻 Project

Week 3 Internship Task – Unsupervised Learning and Clustering Analysis

Topic: Customer Segmentation using K-Means Clustering
