
<!-- ================= PROFILE BANNER ================= -->

<p align="center">
  <img src="./assets/profile-banner.png"
       width="100%"
       alt="Sourodip Das Gupta - Air Quality Prediction"/>
</p>

<h1 align="center">Air Quality Prediction Using Machine Learning</h1>

<h3 align="center">
  An End-to-End Machine Learning Project for Air Quality Prediction
</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=3000&pause=1000&color=00C2FF&center=true&vCenter=true&width=650&lines=Predicting+Air+Quality+with+Machine+Learning;Data+Science+%7C+Regression+%7C+Streamlit;From+Raw+Data+to+Interactive+Predictions" alt="Typing SVG"/>
</p>

<p align="center">
  <a href="https://air-quality-prediction-using-machine-learning-dqn6exjmziwwd4ch.streamlit.app/">
    <img src="https://img.shields.io/badge/Live%20Demo-Visit%20Application-00C853?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live Demo"/>
  </a>
  <img src="https://img.shields.io/badge/Python-3.14-blue?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Machine-Learning-orange?style=for-the-badge" alt="Machine Learning"/>
</p>

---

## 🌍 Project Overview

Air pollution is a major environmental concern that affects public health and quality of life.

This project uses Machine Learning regression techniques to predict **Carbon Monoxide (CO) concentration** using environmental sensor measurements and meteorological data.

The project covers the complete machine learning workflow, starting from data preprocessing and exploratory data analysis to model development, evaluation, and interactive deployment using Streamlit.

### 🎯 Project Objectives

- Analyze environmental and air quality data.
- Perform data cleaning and preprocessing.
- Engineer meaningful features for prediction.
- Train and compare multiple regression models.
- Optimize model performance using hyperparameter tuning.
- Deploy an interactive prediction application.

---

## 📊 Model Performance

After evaluating multiple regression algorithms, the Tuned Random Forest model achieved the best performance.

<p align="center">
  <img src="https://img.shields.io/badge/Best%20Model-Tuned%20Random%20Forest-2E86C1?style=for-the-badge" alt="Best Model"/>
  <img src="https://img.shields.io/badge/R²%20Score-87.13%25-success?style=for-the-badge" alt="R2 Score"/>
</p>

| Model | MAE | MSE | RMSE | R² |
|---|---:|---:|---:|---:|
| Dummy Regressor | 1.0677 | 1.7416 | 1.3197 | -0.0299 |
| Linear Regression | 0.6254 | 0.5493 | 0.7411 | 0.6752 |
| Random Forest | 0.3292 | 0.2393 | 0.4892 | 0.8585 |
| **Tuned Random Forest** | **0.3149** | **0.2177** | **0.4666** | **0.8713** |

### Best Model Highlights

- MAE: 0.3149
- MSE: 0.2177
- RMSE: 0.4666
- R² Score: 0.8713

The model achieved an R² score of approximately 87.13% on the held-out chronological test set.

---

## ⚙️ Project Workflow

1. Dataset Collection
2. Data Understanding and Exploration
3. Data Cleaning and Missing Value Handling
4. Exploratory Data Analysis (EDA)
5. Feature Engineering
6. Train-Test Split
7. Model Development
8. Hyperparameter Optimization
9. Model Evaluation
10. Streamlit Deployment

---

## 🧠 Machine Learning Models

The following regression models were implemented and compared:

- Dummy Regressor — Baseline model
- Linear Regression
- Random Forest Regressor
- Tuned Random Forest Regressor

**Hyperparameter Optimization:** RandomizedSearchCV with 5-fold cross-validation and 25 candidate configurations.

---

## 🖥️ Interactive Web Application

The trained model is integrated into a Streamlit application.

### Application Features

| Feature | Description |
|---|---|
| Dashboard | Explore project and air quality information |
| Manual Prediction | Enter feature values to predict CO concentration |
| Batch Prediction | Generate predictions from uploaded data |
| Live Air Quality | Explore live air quality information |
| Model Insights | Understand model performance |
| Live CSV Analysis | Analyze uploaded air quality data |

<p align="center">
  <a href="https://air-quality-prediction-using-machine-learning-4ys2trgplrgqnhc6.streamlit.app/">
    <img src="https://img.shields.io/badge/OPEN%20LIVE%20APPLICATION-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Open Streamlit Application"/>
  </a>
</p>

---

## 🛠️ Tech Stack & Tools

### Programming Language

<p>
  <img src="https://skillicons.dev/icons?i=python" alt="Python"/>
</p>

### Data Science & Machine Learning

<p>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" alt="Matplotlib"/>
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge" alt="Seaborn"/>
</p>

### Web Application

<p>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit"/>
</p>

### Development Tools

<p>
  <img src="https://skillicons.dev/icons?i=git,github,vscode" alt="Git, GitHub, VS Code"/>
</p>

---

## 📂 Dataset

**Dataset:** UCI Air Quality Dataset

The dataset contains hourly air quality measurements from an array of metal oxide chemical sensors, alongside meteorological information.

The project uses environmental sensor measurements and weather-related features to predict CO concentration.

Dataset source:

[UCI Machine Learning Repository — Air Quality Dataset](https://archive.ics.uci.edu/dataset/360/air+quality)

---

## 👨‍💻 About the Developer

**Sourodip Das Gupta**

Computer Science and Engineering Student | Aspiring AI/ML Engineer

Interested in Machine Learning, Data Science, and developing practical AI-powered applications.

---

## 🤝 Connect With Me

<p align="center">
  <a href="mailto:sourodipdasgupta283@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://www.linkedin.com/in/sourodip-das-gupta-3b97a62a6">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/PARZIVAL283">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

<p align="center">
  <i>Building practical solutions through data and machine learning.</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=100&section=footer" width="100%" alt="Footer"/>
</p>
