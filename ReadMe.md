# Weather Prediction Model

This project is a Python-based weather prediction application that:

* Fetches **current weather data** from the OpenWeatherMap API.
* Loads and processes **historical weather data**.
* Trains two types of machine learning models:

  * **Rain prediction model** (classification using RandomForestClassifier)
  * **Temperature and humidity prediction models** (regression using RandomForestRegressor)
* Predicts weather values for the **next 5 time intervals**.
* Displays a detailed weather summary for the specified city.

---

## Features

* 1) Fetches real-time weather data using `requests`.
* 2) Encodes categorical weather data for machine learning.
* 3) Builds machine learning models using scikit-learn.
* 4) Predicts rainfall, temperature, and humidity.
* 5) Supports directional wind encoding.
* 6) Automatically computes future timestamps.

---

## Project Structure

```
weather_app/
│
├── weather_data/
│   └── weather.csv     # Historical weather dataset
│
├── weather_app.py      # Main script (code provided)
└── README.md            # Documentation
```

---

## Requirements

Ensure the following Python packages are installed:

* requests
* pandas
* numpy
* scikit-learn
* pytz

You can install them using:

```bash
pip install requests pandas numpy scikit-learn pytz
```

> ⚠ If you encounter installation issues on Windows, especially with pandas/numpy, use Python **3.12** and install prebuilt wheel versions.

---

## How the Code Works

Below is a breakdown of the major functions and logic.

### **1. Fetch Current Weather Data**

The function `get_current_weather()` calls the OpenWeatherMap API and returns:

* Temperature values
* Humidity
* Pressure
* Wind direction & speed
* Weather description

### **2. Load Historical Data**

`read_historical_data()` loads a CSV containing historical weather data.

### **3. Prepare Data for Machine Learning**

`prepare_data()`:

* Encodes categorical variables (wind direction, rain labels).
* Selects model features.
* Prepares target values.

### **4. Train Rain Prediction Model**

`train_rain_model()` trains a **Random Forest Classifier** and prints the MSE.

### **5. Train Regression Models**

Used for predicting:

* Future temperature
* Future humidity

### **6. Predict Future Values**

`predict_future()` uses regression output recursively to predict the next 5 time steps.

### **7. Main Function — `weather_view()`**

Handles:

* User input
* Fetching current data
* Preparing models
* Generating predictions
* Formatting output

---

## How to Run the Project

Follow these steps to get the application running on your machine:

### **1. Clone or download the project folder.**

Ensure it contains:

* The main Python script
* A `weather_data/` folder with `weather.csv`

### **2. Create and activate a virtual environment (recommended)**

```bash
python -m venv venv
source venv/bin/activate       # macOS / Linux
venv\Scripts\activate          # Windows
```

### **3. Install dependencies**

```bash
pip install requests pandas numpy scikit-learn pytz
```

### **4. Add your OpenWeatherMap API key**

In the script:

```python
API_KEY = "YOUR_API_KEY_HERE"
```

### **5. Run the script**

```bash
python weather_app.py
```

When prompted, enter a city name (e.g., `London`).

---

## Example Output

The program prints:

* Current weather conditions
* Rain prediction (Yes/No)
* Temperature for next 5 intervals
* Humidity for next 5 intervals

Example:

```
City: UK
Current temperature: 13°C
Feels like: 11°C
Rain Prediction: No
Future Temperature Predictions:
14:00 → 14.2°C
15:00 → 14.7°C
...
```

---

## Notes

* Make sure `weather.csv` contains clean historical data.
* API calls require an internet connection.
* The prediction accuracy depends on data quality and model tuning.

---


## Author

Calvin
