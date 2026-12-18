# 🎓 Student Result Prediction Using Naive Bayes

## 📌 Project Overview

This project is a machine learning-based Student Result Prediction application developed using the **Naive Bayes classification algorithm**.

The application predicts whether a student will **Pass or Fail** based on the number of study hours entered by the user. It is built with Python and presented through an interactive Streamlit web application.

## 🎯 Objectives

- Understand and implement the Naive Bayes classification algorithm.
- Train a machine learning model using student study-hour data.
- Predict a student's result based on study hours.
- Build a simple, interactive application using Streamlit.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas** – Data handling
- **Scikit-learn** – Machine learning model and preprocessing
- **Streamlit** – Web application interface

## 🤖 Machine Learning Algorithm

**Categorical Naive Bayes**

Naive Bayes is a supervised machine learning algorithm based on Bayes' Theorem. In this project, the model classifies the result into two categories:

- Pass
- Fail

## ⚙️ Project Workflow

1. Prepare the student study-hours training data.
2. Encode the input and target labels.
3. Train the Categorical Naive Bayes model.
4. Accept study hours from the user.
5. Transform the input using the fitted encoder.
6. Predict and display the result in the Streamlit application.

## 📂 Project Structure

```text
Naive-Bayes-Student-Result-Prediction/
├── naive_bayes_streamlit.py
├── requirements.txt
└── README.md
```

## 🚀 Run the Project Locally

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open the project folder

```bash
cd Naive-Bayes-Student-Result-Prediction
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit application

```bash
streamlit run naive_bayes_streamlit.py
```

## 💻 Application Features

- Displays the training dataset.
- Accepts study hours as input.
- Predicts Pass or Fail.
- Displays the prediction in an easy-to-understand interface.

## 📊 Example

**Input:** 5 study hours

**Output:** Predicted result based on the trained model.

*Note: The prediction depends on the sample training data included in this educational project. It should not be treated as a real-world assessment of a student's academic performance.*

## 🌐 Deployment

The application can be deployed using [Streamlit Community Cloud](https://share.streamlit.io/). After deployment, add the public application URL here:

**Live App:** Add your deployed Streamlit URL.

## 👩‍💻 Author

**Prathiyanka Radhakrishnan**

Machine Learning Mini Project

---

⭐ If you find this project useful, feel free to explore the repository!
