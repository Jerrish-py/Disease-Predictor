🫀 Heart Disease Prediction

A machine learning project that predicts the risk of heart disease using patient health data. The model preprocesses user inputs, scales features, applies one-hot encoding, and predicts outcomes using a trained Random Forest classifier.

🚀 Features

Data preprocessing (handling missing values, encoding, scaling)

Random Forest model for prediction

Easy CSV-based input and output with predictions

Supports multiple records at once

📂 Project Structure
├── Heart_user_template.csv   # Template for user input data  
├── heart_scaler.pkl          # Scaler used for feature normalization  
├── heart_rf_model.pkl        # Trained Random Forest model  
├── predict.py                # Main script for predictions  

⚙️ Installation & Usage

Clone this repo:

git clone https://github.com/yourusername/heart-disease-prediction.git
cd heart-disease-prediction


Install dependencies:

pip install -r requirements.txt


Run prediction:

python predict.py

📊 Example Output

Input (Heart_user_template.csv):

id	age	sex	chol	trestbps	...
1	63	Male	233	145	...

Output (with prediction):

id	age	sex	chol	trestbps	...	Heart_Disease_prediction
1	63	Male	233	145	...	0
🛠 Tech Stack

Python

Pandas

Scikit-learn

Joblib

🙌 Acknowledgments

Dataset and inspiration from the UCI Heart Disease dataset.
