# 📈 Tesla Stock Prediction using LSTM

## 📌 Project Overview
This project implements a **modular LSTM-based deep learning pipeline** to predict Tesla stock prices.

The code is structured into reusable functions including data loading, preprocessing, model building, training, evaluation, and future forecasting.

---

## 🎯 Objectives
- Build a modular stock prediction pipeline  
- Train an LSTM model on historical Tesla data  
- Evaluate prediction accuracy using metrics  
- Forecast next 30 days of stock prices  

---

## 📂 Project Structure


stock_prediction.py

### File Description

- `stock_prediction.py` → Main script containing the full pipeline

---

## ⚙️ Workflow Pipeline

### 1. Data Loading
- Loads dataset using Pandas
- Uses Date as index

### 2. Preprocessing
- Handles missing values  
- Scales data using MinMaxScaler  

### 3. Sequence Creation
- Converts time series into supervised learning format  
- Uses sliding window (time_step = 120)

### 4. Train-Test Split
- Splits data for training and testing  

### 5. Model Building
- LSTM layers with Dense output  
- Suitable for time-series prediction  

### 6. Model Training
- Uses EarlyStopping  
- Prevents overfitting  

### 7. Evaluation
- Mean Squared Error (MSE)  
- Mean Absolute Error (MAE)  

### 8. Visualization
- Prediction vs Actual graph  
- Loss curve  

### 9. Future Forecasting
- Predicts next **30 days**  
- Uses recursive prediction method  

---

## 🧠 Model Architecture

- LSTM Layers  
- Dropout layers (to reduce overfitting)  
- Dense output layer  

---

## 📊 Features Used
- Open  
- High  
- Low  
- Close ✅ (Primary Target)  
- Volume  

---

## 📈 Output

The model generates:

- ✅ Actual vs Predicted prices  
- ✅ Loss curve  
- ✅ Future 30-day forecast  

---

## 📁 Output Directories

The script automatically creates:


../models   → Saved models
../outputs  → Generated plots/results

---

## ⚠️ Limitations

- Stock data is highly volatile  
- LSTM produces smooth predictions  
- Long-term forecasts may drift  
- External factors not included (news, events)

---

## 🔮 Future Improvements

- Use return-based prediction  
- Add technical indicators (MA, RSI, etc.)  
- Use Bidirectional LSTM  
- Implement Transformer models  
- Hyperparameter tuning  

---

## ▶️ How to Run


python stock_prediction.py

---

## 📌 Conclusion
This project demonstrates how LSTM can be applied to time-series forecasting using a modular pipeline.

While it captures overall trends, stock predictions remain inherently uncertain.
