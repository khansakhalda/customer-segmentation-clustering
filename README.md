# 🧠 Customer Segmentation using Clustering

This project focuses on analyzing customer data to perform segmentation using 
**clustering techniques**, namely **K-Means** and **Hierarchical Clustering**.

Customer segmentation is an important step in understanding customer behavior 
and supporting data-driven marketing strategies.

---

## 📌 Background

In modern business, understanding customer characteristics is essential for developing 
effective marketing strategies. Companies need to identify different types of customers 
based on their behavior in order to provide more targeted services.

One approach commonly used is **clustering**, which groups customers based on similarity 
in their attributes.

In this project, customer segmentation is performed using three main features:
- **Annual Income (kUSD)**
- **Spending Score**
- **Recency (days)**

These features represent purchasing power, spending behavior, and customer activity level, 
which are important indicators in identifying customer segments.

---

## 🎯 Objectives

This project aims to:

- Determine the **optimal number of clusters** using evaluation methods
- Compare clustering results between:
  - **K-Means Clustering**
  - **Hierarchical Clustering**
- Analyze customer segmentation patterns
- Provide insights that can support business decision-making

---

## ⚙️ Process

### 1. Data Collection
- Dataset: Customer segmentation dataset
- Features used:
  - Annual Income
  - Spending Score
  - Recency

---

### 2. Data Preprocessing
- Selecting numerical features
- Data standardization using **StandardScaler**
- Ensuring all features are on the same scale for clustering

---

### 3. Determining Optimal Clusters

#### 🔹 Elbow Method
- Used to evaluate SSE (Sum of Squared Errors)
- The "elbow point" indicates optimal cluster number

📌 Result:
- Optimal cluster found at **k = 6** :contentReference[oaicite:0]{index=0}  

---

#### 🔹 Silhouette Score
- Measures cluster quality (range: -1 to 1)
- Higher value indicates better separation

📌 Result:
- Highest score achieved at **k = 6** :contentReference[oaicite:1]{index=1}  

---

### 4. K-Means Clustering
- Applied with **k = 6**
- Data grouped into 6 customer segments
- Visualization using pairplot

---

### 5. Hierarchical Clustering
- Method: **Average Linkage**
- Visualization using dendrogram
- Final clusters determined: **3 clusters**

---

## 📊 Results

### 🔹 K-Means Clustering (6 Clusters)

Distribution of customers:
- Cluster 1: 28 customers
- Cluster 3: 20 customers
- Cluster 5: 19 customers
- Cluster 2: 13 customers
- Cluster 0: 11 customers
- Cluster 4: 9 customers :contentReference[oaicite:2]{index=2}  

📌 Insight:
- Data distribution is **not evenly spread**
- Indicates diversity in customer behavior

---

### 🔹 Hierarchical Clustering (3 Clusters)

Distribution of customers:
- Cluster 1: 55 customers
- Cluster 2: 28 customers
- Cluster 3: 17 customers :contentReference[oaicite:3]{index=3}  

📌 Insight:
- Majority of customers are concentrated in one dominant cluster
- Shows grouping based on broader characteristics

---

## 💡 Key Insights

- Customer behavior can be segmented effectively using clustering methods
- **K-Means** provides more detailed segmentation (6 clusters)
- **Hierarchical Clustering** provides a broader grouping structure
- Uneven distribution of clusters indicates varying customer characteristics
- Features like income, spending score, and recency are strong indicators for segmentation

---

## 🛠️ Technologies Used

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- SciPy

---

## 👩‍💻 Author

Khansa Khalda  
Machine Learning Project  
Jenderal Soedirman University
