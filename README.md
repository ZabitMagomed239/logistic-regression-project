# College Placement Prediction (Logistic Regression)

## Overview
This project uses a student placement dataset to build a classification model for predicting whether a student will be placed based on academic, personal, and extracurricular features such as:

CGPA

Previous Semester Result

Academic Performance

IQ

Communication Skills

Internship Experience

Extra Curricular Score

Projects Completed

Two machine learning techniques were utilized throughout the workflow:

Data Preprocessing Pipeline

Logistic Regression Classification

The core model implemented was Logistic Regression using a Scikit-learn Pipeline integrated with feature scaling.

---

## Dataset Information

Rows: 10,000

Target variable: Placement (Yes/No)

Key features include:

CGPA

Prev_Sem_Result

Academic_Performance

IQ

Communication_Skills

Internship_Experience

Extra_Curricular_Score

Projects_Completed

College_ID

---

## Exploratory Data Analysis

The notebook includes:

Summary statistics

Data structure inspection

Outlier detection

Feature distribution analysis

Data preprocessing

Feature scaling

Feature-target relationship analysis

---

## Modeling Approach

The below model was implemented and evaluated:

Logistic Regression

Additional preprocessing steps included:

StandardScaler for feature scaling

Scikit-learn Pipeline integration

Outlier handling techniques

The project demonstrates a complete machine learning classification workflow from preprocessing to model implementation.

---

## Project Structure

College-Placement-Prediction/

│── College Logistic Regression.ipynb

│── README.md

│── CollegePlacement.csv

---

## Installation

Clone the repository:

```bash
$ git clone https://github.com/ZabitMagomed239/College-Placement-Prediction.git

$ cd College-Placement-Prediction
