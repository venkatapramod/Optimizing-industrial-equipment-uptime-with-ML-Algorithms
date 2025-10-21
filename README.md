# 🏭 Predictive Maintenance using Machine Learning

## 📌 Project Overview
This project focuses on **optimizing industrial equipment uptime** through an **ML-based Predictive Maintenance (PdM)** system. By leveraging **real-time IoT sensor data** and advanced machine learning algorithms, the system accurately predicts equipment faults and estimates Remaining Useful Life (RUL), enabling **proactive maintenance** strategies.
Traditional maintenance approaches are either **reactive** (fix after failure) or **preventive** (scheduled checks). This project represents a **paradigm shift** towards **predictive and data-driven maintenance**, resulting in reduced downtime, cost savings, and improved operational efficiency.

## 🚀 Key Features
* 📊 **Real-time fault prediction** with up to **94.8% accuracy** (LSTM model).
* ⏳ **Remaining Useful Life (RUL)** estimation using streaming IoT sensor data.
* 📉 **Downtime reduction** by **30–40%** through proactive maintenance actions.
* 🔁 **Modular data pipeline** for collection, preprocessing, training, and inference.
* 🧠 Comparative analysis of ML/DL algorithms:
  * Random Forest (RF)
  * Support Vector Machine (SVM)
  * Long Short-Term Memory (LSTM)

## 🧰 Tech Stack
* **Programming Language:** Python
* **Libraries & Frameworks:** Scikit-learn, TensorFlow, Keras, Pandas, NumPy
* **Data Sources:** Real-time IoT sensor data (vibration, temperature, pressure, humidity)
* **Visualization:** Matplotlib, Seaborn
* **Deployment (Optional):** Flask / FastAPI (for real-time inference)

## 🧪 Methodology
1. **Data Ingestion:** Collecting streaming sensor data from IoT devices.
2. **Data Preprocessing:** Cleaning, normalization, feature engineering, and time series formatting.
3. **Model Training:** Training RF, SVM, and LSTM models for fault detection.
4. **Model Evaluation:** Accuracy, precision, recall, F1-score, and RUL estimation metrics.
5. **Real-time Inference:** Integration with IoT for live predictions and alerts.
6. **Model Comparison:** Identified **LSTM** as the best performer with **94.8% accuracy**.

## 📈 Results
* ✅ **LSTM achieved 94.8% accuracy** in fault prediction.
* ⚡ Equipment downtime reduced by **30–40%**.
* 💰 Significant cost optimization and improved operational efficiency.
* 🌱 Enhanced **safety** and **sustainability** in industrial operations.

## 📊 Model Performance Summary
| Model         | Accuracy  | Precision | Recall   | F1-Score |
| ------------- | --------- | --------- | -------- | -------- |
| Random Forest | 89.6%     | 0.88      | 0.87     | 0.87     |
| SVM           | 91.2%     | 0.90      | 0.90     | 0.90     |
| **LSTM**      | **94.8%** | **0.95**  | **0.94** | **0.94** |

## 🏭 Use Cases
* Manufacturing plants
* Energy and utilities
* Oil & gas industry
* Heavy machinery & automotive
