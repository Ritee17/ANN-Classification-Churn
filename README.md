# Customer Churn Prediction (ANN Classification Model)

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://ann-classification-churn-jvhutc3hhfmgymskrvpb9f.streamlit.app/)

This project implements an **Artificial Neural Network (ANN) Classification Model** to predict customer churn for a bank. By analyzing customer demographics and financial behavior, the model classifies customers as either "Likely to Churn" or "Unlikely to Churn".

## 🔗 Live Demo
Check out the deployed application here:
👉 **[Customer Churn Prediction App](https://ann-classification-churn-jvhutc3hhfmgymskrvpb9f.streamlit.app/)**

## 📌 Project Overview
Customer churn is a binary classification problem. This project builds a deep learning classifier to predict the probability of a customer leaving the bank based on input features such as credit score, geography, gender, age, and balance.

**Key Features:**
* **ANN Classification Model:** A deep learning model with two hidden layers (ReLU) and a final output layer (Sigmoid) for binary classification.
* **Real-time Prediction:** A Streamlit web application that takes user input and outputs the churn probability.
* **Data Preprocessing:** Handles categorical data using Label Encoding (Gender) and One-Hot Encoding (Geography).
* **Model Training:** Trained using TensorFlow/Keras with the Adam optimizer and Binary Crossentropy loss function.

## 🛠️ Tech Stack
* **Python**
* **TensorFlow & Keras** (ANN Construction)
* **Pandas & NumPy** (Data Manipulation)
* **Scikit-learn** (Preprocessing)
* **Streamlit** (Web Interface)
* **Pickle** (Object Serialization)

## 📂 Project Structure

```text
Churn-Prediction-Project/
│
├── README.md                      # Project documentation
├── requirements.txt               # List of python libraries needed
│
├── Churn_Modelling.csv            # The dataset
├── experiments.ipynb              # Notebook for training the classification model
├── app.py                         # The Streamlit web application
│
├── # --- Generated Files (Created after training) ---
├── model.h5                       # The trained ANN Classification model
├── scaler.pkl                     # Saved StandardScaler
├── label_encoder_gender.pkl       # Saved LabelEncoder
└── onehot_encoder_geo.pkl         # Saved OneHotEncoder

```

## 🚀 Installation & Setup

1. **Clone the repository:**
```bash
git clone [https://github.com/yourusername/churn-classification-ann.git](https://github.com/yourusername/churn-classification-ann.git)
cd churn-classification-ann

```


2. **Create a virtual environment:**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

```


3. **Install dependencies:**
Create a `requirements.txt` file with the following content:
```text
streamlit
tensorflow
pandas
numpy
scikit-learn

```


Then run:
```bash
pip install -r requirements.txt

```



## 🏃‍♂️ How to Run Locally

1. **Train the Classifier:**
Run the `experiments.ipynb` notebook. This script will:
* Preprocess the `Churn_Modelling.csv` dataset.
* Train the ANN classification model.
* Save the `model.h5` and preprocessing files (`.pkl`) required by the app.


2. **Run the App:**
```bash
streamlit run app.py

```


3. **Make Predictions:**
Open the browser link (e.g., `http://localhost:8501`). Enter customer details like Credit Score, Age, and Balance to see if they are likely to churn.

## 📊 Model Architecture

The ANN Classifier is structured as follows:

* **Input Layer:** Accepts 12 preprocessed features.
* **Hidden Layer 1:** 64 neurons, ReLU activation.
* **Hidden Layer 2:** 32 neurons, ReLU activation.
* **Output Layer:** 1 neuron, **Sigmoid** activation (Probability 0.0 - 1.0).
* **Loss Function:** Binary Crossentropy.
* **Optimizer:** Adam (Learning Rate = 0.01).

## 📝 Usage Results

The model outputs a probability score.

* **Probability > 0.5:** The customer is **Likely to Churn**.
* **Probability ≤ 0.5:** The customer is **Unlikely to Churn**.
