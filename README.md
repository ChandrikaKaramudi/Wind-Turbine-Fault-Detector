# Wind Turbine Fault Detector

An intelligent predictive maintenance system that uses Machine Learning to detect potential faults in wind turbines before they occur. This project leverages sensor data (scada) to predict "Normal" vs "Abnormal" states, helping to reduce downtime and maintenance costs.

## 🚀 Features

*   **Real-Time Prediction**: Instant fault detection using a web-based interface.
*   **Comprehensive Sensor Analysis**: Analyzes 40 different sensor inputs (V1-V40), including Wind Speed, Gearbox Temperature, Rotor Speed, and more.
*   **Explainable AI (XAI)**: Integrated **SHAP (SHapley Additive exPlanations)** values to visualize *why* a fault was predicted and which sensors contributed most to the anomaly.
*   **Bulk/Batch Processing**: Support for pasting CSV rows for quick batch analysis.
*   **Interactive Dashboard**: User-friendly Flask web application.

## 🛠️ Technology Stack

*   **Python**: Core programming language.
*   **Flask**: Web framework for the user interface.
*   **Scikit-Learn**: Used for the Random Forest Classifier model.
*   **SHAP**: For model interpretability and feature importance.
*   **Pandas & NumPy**: For data manipulation and processing.

## 📂 Project Structure

*   `final_app.py`: Main Flask application file.
*   `app.py`: Model training script (includes SMOTE balancing and evaluation).
*   `final_model.joblib`: Pre-trained Random Forest model.
*   `scaler.joblib`: Scaler object for normalizing input data.
*   `shap_explainer.joblib`: Pre-computed SHAP explainer for real-time insights.
*   `templates/`: HTML templates for the web interface.

## 🔧 Installation & Usage

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/YourUsername/Wind-Turbine-Fault-Detector.git
    cd Wind-Turbine-Fault-Detector
    ```

2.  **Install Dependencies**
    Ensure you have Python installed, then run:
    ```bash
    pip install -r requirements.txt
    ```

3.  **Run the Application**
    ```bash
    python final_app.py
    ```

4.  **Access the Dashboard**
    Open your browser and navigate to: `http://127.0.0.1:5000/`

## 📊 Model Performance

The model uses a Random Forest Classifier trained on sensor data. It has been optimized using SMOTE to handle class imbalance (rare fault occurrences) and achieves high precision and recall for fault detection.
