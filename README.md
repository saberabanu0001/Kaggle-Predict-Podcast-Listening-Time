# 🎧 Kaggle - Predict Podcast Listening Time

This repository contains a complete machine learning pipeline for predicting podcast listening time, built for the [Kaggle Playground Series S5E4](https://www.kaggle.com/competitions/playground-series-s5e4) competition.

## 📌 Project Overview

The goal is to predict how long users will listen to a podcast episode based on features like genre, host popularity, number of ads, and more. This is a regression problem evaluated using Root Mean Squared Error (RMSE).

## 🛠️ Workflow

- Data Cleaning & Imputation  
- Feature Engineering (including binary flags and categorical encoding)  
- Model Training using RandomForestRegressor  
- Evaluation with RMSE  
- Submission file generation

## 📁 Dataset

The original `train.csv` and `test.csv` files are **included** in this repository, you can download from here.  
Also you can download them directly from the [Kaggle competition page](https://www.kaggle.com/competitions/playground-series-s5e4/data).

## 🚀 How to Run

1. Download the dataset from Kaggle or my github and place it in your working directory.
2. Run the notebook `Predict_Podcast_Listening_Time.ipynb` step-by-step.
3. Submit the generated `submission.csv` to Kaggle to evaluate your model.

## 📈 Results

- Public Score: **13.48967**  
- Private Score: **13.45087**  
*(Baseline model using Random Forest)*

## 🧠 Next Steps

- Try advanced models like XGBoost or LightGBM  
- Tune hyperparameters for better performance  
- Explore feature importance and stacking

---

Made with 💻 by SABERA  
