## 🧪 Experiments & Key Results

This project evaluates multiple machine learning models on a healthcare stroke dataset using **iterative preprocessing, class balancing, and refinement** to measure performance improvements.

---

## 🛠️ Tech Stack

- **Language:** Python  
- **Environment:** Jupyter Notebook  
- **Data Processing:** Pandas, NumPy  
- **Visualization:** Matplotlib, Seaborn  
- **Machine Learning:** Scikit-learn  
- **Imbalance Handling:** SMOTE (imblearn)  
- **Models:** Random Forest, Naive Bayes, Support Vector Machine (SVM)

---

### Exploratory Data Analysis (EDA)
- Dataset contains **5,110 records**
- Severe class imbalance in stroke cases
- Mixed feature types (numerical + categorical)
- Findings informed feature dropping, scaling, and SMOTE usage

---

### Data Preprocessing
- Cleaned missing values
- Encoded categorical variables
- Established baseline model performance

---

### Preprocessing I&R (Drop → Scaling)
- Removed low-impact features
- Applied feature scaling
- Result: Improved stability for SVM and Naive Bayes

---

### SMOTE (Class Balancing)
- Applied to training data only
- Reduced majority-class bias
- Result: Improved minority-class recall across all models

---

### Model Performance Summary

#### 🔹 Random Forest
- **Test Accuracy:** **77.7%**
- Strong baseline performance
- Robust to unscaled features

---

#### 🔹 Naive Bayes (I&R)
- **Test Accuracy:** **83.5%**
- Improved after SMOTE and feature selection
- Lightweight and efficient, but limited by independence assumption

---

#### 🔹 Support Vector Machine (SVM I&R)
- **Best Parameters:** Linear kernel, C=1, γ=1
- **Test Accuracy:** **96.4%**
- Highest overall performance
- Benefited most from scaling and balanced data

---

### EDA I&R
- Post-SMOTE distributions validated
- Feature relevance confirmed
- Data fully optimized for modeling

---

### Final Analysis & Results (A&R)
- Preprocessing and scaling significantly impacted results
- SMOTE improved recall for minority stroke cases
- **SVM achieved the highest accuracy and F1-score**
- Naive Bayes showed moderate gains
- Random Forest provided a strong but lower-performing baseline

---

### Conclusion
Iterative preprocessing and class balancing were critical for model performance.  
Among all models tested, **SVM with refined preprocessing achieved the best results**, making it the most effective approach for this dataset.

---

### Terminology
- **EDA**: Exploratory Data Analysis  
- **I&R**: Improvement & Refinement  
- **A&R**: Analysis & Results  
