# Customer Segmentation using K-Means Clustering

## 📌 Project Overview

Customer Segmentation is one of the most important applications of Unsupervised Machine Learning. This project uses the **K-Means Clustering** algorithm to group mall customers based on their purchasing behavior.

The model analyzes customer data using **Annual Income** and **Spending Score** to create meaningful customer segments that businesses can use for targeted marketing, personalized recommendations, and business strategy.

---

## 🎯 Objective

The objective of this project is to:

- Analyze customer purchasing behavior
- Segment customers into similar groups
- Visualize customer clusters
- Help businesses identify high-value customers

---

## 📂 Dataset

**Dataset Name:** Mall Customers Dataset

The dataset contains information about mall customers including:

- Customer ID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1–100)

Dataset Source:
https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📚 Machine Learning Algorithm

- K-Means Clustering (Unsupervised Learning)

---

## 📋 Project Workflow

1. Import Libraries
2. Load Dataset
3. Explore Dataset
4. Data Cleaning
5. Select Important Features
6. Determine Optimal Number of Clusters using Elbow Method
7. Train K-Means Model
8. Predict Cluster Labels
9. Visualize Customer Segments

---

## 📊 Features Used

The clustering model uses:

- Annual Income (k$)
- Spending Score (1-100)

---

## 📈 Elbow Method

The Elbow Method is used to determine the optimal number of clusters by calculating the Within Cluster Sum of Squares (WCSS).

The optimal number of clusters selected is:

**K = 5**

---

## 📊 Customer Segments

The model divides customers into five different groups such as:

- High Income - High Spending
- High Income - Low Spending
- Low Income - High Spending
- Low Income - Low Spending
- Average Income - Average Spending

These customer groups can help businesses improve marketing strategies.

---

## 📁 Project Structure

```
Customer-Segmentation/
│
├── Customer Segmentation.ipynb
├── Mall_Customers.csv
├── README.md
└── requirements.txt
```

---

## ▶️ Installation

Clone the repository

```bash
git clone https://github.com/anjith66/Customer-Segmentation.git
```

Move into the project directory

```bash
cd Customer-Segmentation
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the Jupyter Notebook

```bash
jupyter notebook
```

---

## 📦 Required Libraries

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

or install manually

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
```

---

## 📊 Results

- Successfully identified customer groups using K-Means Clustering.
- Used the Elbow Method to determine the optimal number of clusters.
- Visualized all customer segments using scatter plots.
- Displayed cluster centroids for better interpretation.

---

## 💼 Business Applications

- Customer Segmentation
- Targeted Marketing
- Personalized Product Recommendations
- Customer Relationship Management (CRM)
- Sales Strategy
- Marketing Campaign Optimization
- Retail Analytics

---

## 📸 Output

The project generates:

- Elbow Method Graph
- Customer Cluster Visualization
- Cluster Centroids

---

## 🚀 Future Improvements

- Use additional customer features
- Apply DBSCAN and Hierarchical Clustering
- Compare clustering algorithms
- Perform cluster profiling
- Build an interactive dashboard using Streamlit

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push your branch
5. Open a Pull Request

---

## ⭐ Support

If you found this project useful, don't forget to **Star** the repository.

---

## 👨‍💻 Author

**Anjith Shetty**

If you liked this project, consider following me on GitHub and giving this repository a ⭐.
