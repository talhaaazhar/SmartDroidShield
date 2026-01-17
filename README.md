# 🔐 SmartDroidShield  
### Android Malware Detection using Machine Learning

SmartDroidShield is a Machine Learning–based Android malware detection system that analyzes application permissions and metadata to identify malicious apps **before installation**.  
Unlike traditional antivirus solutions that rely on known signatures, this project focuses on **risk-based detection** using statistical and ML techniques.

---

## 📌 Introduction

Android powers nearly 70% of mobile devices worldwide, but its open ecosystem makes it a prime target for malware. Malicious apps often disguise themselves as legitimate applications and exploit permissions to steal data, spy on users, or damage devices.

Traditional signature-based antivirus systems struggle against modern malware that constantly changes its code.  
**SmartDroidShield** addresses this problem by leveraging **Machine Learning models** to analyze permission patterns and app behavior, enabling proactive malware detection.

---

## 📊 Dataset & Security Context

- **Source:** Kaggle Android Malware Dataset  
- **Size:** ~30,000 Android applications  
- **Class Distribution:**
  - Malware: 67%
  - Safe Apps: 33%
- **Features:** 183 attributes  
  - App permissions (Camera, Contacts, SMS, etc.)
  - App ratings and metadata

### 🔍 Key Observations
- **Safe Apps**
  - Average rating ≈ 4.2
  - Fewer than 5 dangerous permissions
- **Malware Apps**
  - Average rating ≈ 3.1
  - More than 10 dangerous permissions
- Finance and utility-related categories were found to be **high-risk targets**

---

## ⚙️ Approach & Implementation

The system was developed in **Python**, primarily using **Scikit-learn** and **XGBoost**.

### 1️⃣ Data Preprocessing
- Missing values handled using imputation
- Dataset imbalance resolved using:
  - Random Over-Sampling
  - Random Under-Sampling
- Data split:
  - 80% training
  - 20% testing

### 2️⃣ Exploratory Data Analysis (EDA)
- Heatmaps used to identify permissions strongly linked to malware
- Category-wise analysis to detect high-risk app types
- Visualization showed strong correlation between:
  - Low ratings
  - Excessive permissions
  - Malicious behavior

### 3️⃣ Feature Engineering
- **PCA (Principal Component Analysis)** applied:
  - Reduced features from 183 → 100
  - Improved performance and reduced noise
- **K-Means Clustering** used to group apps by risk level
  - Reduced false positives by ~12%

### 4️⃣ Modeling & Evaluation
Models evaluated:
- Logistic Regression
- Random Forest
- XGBoost
- Support Vector Machine (SVM)
- Multi-Layer Perceptron (MLP)

**Evaluation Metrics:**
- Precision
- Recall
- Accuracy
- ROC-AUC

---

## 📈 Results & Security Implications

### ✅ Optimized Models (PCA + Sampling)

| Model | Test Precision | Accuracy | Recall | ROC-AUC |
|------|---------------|----------|--------|---------|
| **XGBoost** | **0.905** | 0.832 | 0.837 | 0.830 |
| Random Forest | 0.854 | 0.848 | 0.933 | 0.806 |
| SVM | 0.845 | 0.848 | **0.945** | 0.798 |
| MLP | 0.845 | 0.846 | 0.943 | 0.798 |

### ❌ Unsampled (Raw Data)

Significant drop in precision and ROC-AUC observed across all models.

---

## 🚀 Key Findings

- **Best Precision:**  
  - XGBoost → **90.5%** (low false positives)
- **Best Recall:**  
  - SVM & MLP → **~94%** (rarely miss malware)
- **Impact of Preprocessing:**  
  - PCA + sampling improved performance by **10–15%**
- Raw data without balancing produced unreliable results


---

## 📂 Project Structure

SmartDroidShield/
│
├── notebook/ # Jupyter Notebook (.ipynb)
├── report/ # Project report (PDF)
├── results/ # Graphs & evaluation outputs
├── requirements.txt
└── README.md


---

## ▶️ How to Run

```bash
pip install -r requirements.txt
jupyter notebook



> This project was developed using Google Colab.  
> Minor version differences across environments may exist.

---

## 📄 Report & Trained Models

The complete project report, trained models, and results are available here:  
🔗 [Google Drive Link](https://drive.google.com/drive/folders/1R56HzQablRjuX4a87QPnMoSEaTAib6aQ)

---

## 🏁 Conclusion

SmartDroidShield demonstrates that **Machine Learning can significantly enhance Android security**.  
By focusing on meaningful permission patterns and applying PCA-based feature reduction, the system achieved **over 90% detection precision**.

- **XGBoost** proved best for accuracy  
- **SVM** ensured maximum threat coverage  

This project highlights how **data-driven security solutions can outperform traditional signature-based defenses**.
