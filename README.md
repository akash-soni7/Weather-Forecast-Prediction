# 🌦️ Bhopal Weather Forecasting using LSTM & TensorFlow 🚀

> Predict future temperatures of **Bhopal, India** using historical weather data and Deep Learning (LSTM).

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge\&logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?style=for-the-badge\&logo=tensorflow)
![Keras](https://img.shields.io/badge/Keras-DeepLearning-red?style=for-the-badge\&logo=keras)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen?style=for-the-badge)

---

# 📌 Overview

This project uses **historical weather data of Bhopal** collected from the **Meteostat API** and trains an **LSTM (Long Short-Term Memory)** neural network to forecast future temperatures.

The model learns from past temperature patterns and predicts future values for custom dates such as:

📅 **30-04-2026**
🌡️ Example Output: **39.2 °C**

---

# ✨ Features

✅ Historical Weather Data Collection
✅ Data Cleaning & Preprocessing
✅ Time-Series Sequence Creation
✅ LSTM Deep Learning Model
✅ Actual vs Predicted Visualization
✅ RMSE Accuracy Evaluation
✅ Save & Load Model
✅ Predict Any Future Date
✅ Forecast Table + Graphs

---

# 🧰 Tech Stack

| Category         | Tools                  |
| ---------------- | ---------------------- |
| Language         | Python 🐍              |
| Data Handling    | Pandas, NumPy          |
| Visualization    | Matplotlib 📊          |
| Machine Learning | Scikit-learn           |
| Deep Learning    | TensorFlow, Keras 🧠   |
| Data Source      | Meteostat API 🌍       |
| Environment      | Google Colab / Jupyter |

---

# 🏗️ Project Architecture

```text id="5qf25a"
                ┌──────────────────────┐
                │   Meteostat API 🌍   │
                │ Historical Weather   │
                └──────────┬───────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │   Data Collection    │
                │   Bhopal Dataset     │
                └──────────┬───────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │ Data Preprocessing 🧹│
                │ Clean + Scale Data   │
                └──────────┬───────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │ Sequence Creation 🔁 │
                │ Last 30 Days Input   │
                └──────────┬───────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │   LSTM Model 🧠      │
                │ Train on Patterns    │
                └──────────┬───────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │ Model Evaluation 📉  │
                │ RMSE + Graphs        │
                └──────────┬───────────┘
                           │
                           ▼
                ┌──────────────────────┐
                │ Future Prediction 🔮 │
                │ Custom Date Output   │
                └──────────────────────┘
```

---

# 📂 Project Structure

```text id="udj4hm"
bhopal-weather-forecast/
│── bhopal_weather_upgraded_full_project.ipynb
│── bhopal_weather_model.h5
│── requirements.txt
│── README.md
│── images/
```

---

# ⚙️ Installation

## 1️⃣ Clone Repository

```bash id="11q32g"
git clone https://github.com/yourusername/bhopal-weather-forecast.git
cd bhopal-weather-forecast
```

## 2️⃣ Install Dependencies

```bash id="vixc1g"
pip install -r requirements.txt
```

---

# ▶️ How It Works

## 📥 Step 1: Download Data

Historical weather data is fetched for **Bhopal** using latitude and longitude.

## 🧹 Step 2: Preprocess

* Keep average temperature (`tavg`)
* Remove missing values
* Normalize values using `MinMaxScaler`

## 🔁 Step 3: Create Sequences

Use previous **30 days** temperature data to predict the next day.

## 🧠 Step 4: Train LSTM Model

A stacked LSTM network learns time-series patterns.

## 📊 Step 5: Evaluate

Compare real vs predicted values using:

* RMSE
* Line Graphs

## 🔮 Step 6: Forecast Future Date

Predict temperatures for any future target date.

---

# 🧠 Model Architecture

```text id="4g2k6j"
Input Layer (30 Days Sequence)
        ↓
LSTM Layer (64 Units)
        ↓
Dropout (20%)
        ↓
LSTM Layer (64 Units)
        ↓
Dropout (20%)
        ↓
Dense Layer (1 Output)
        ↓
Predicted Temperature
```

---

# 📈 Example Output

## 📅 Target Date:

30-04-2026

## 🌡️ Predicted Temperature:

39.2 °C *(sample output)*

---

# 📊 Evaluation Metric

```text id="6v63sl"
RMSE = Lower is Better
```

Used to measure average prediction error.

---

# 💾 Save & Load Model

## Save

```python id="g1hv2s"
model.save("bhopal_weather_model.h5")
```

## Load

```python id="0psj4r"
from tensorflow.keras.models import load_model
model = load_model("bhopal_weather_model.h5")
```

---

# 🚀 Future Enhancements

🔹 Add Humidity Prediction
🔹 Add Rainfall Forecasting
🔹 Streamlit Web App Deployment
🔹 Hyperparameter Tuning
🔹 GRU / Bidirectional LSTM
🔹 Real-Time Dashboard

---

# 💼 Resume Value

**Bhopal Weather Forecasting using LSTM & TensorFlow**
Developed a deep learning model to forecast future temperatures using historical time-series weather data.

---

# 👨‍💻 Author

**Akash Soni**

⭐ If you found this project useful, give it a star!
