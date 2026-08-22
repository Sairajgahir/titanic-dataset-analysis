# 🚢 Titanic Dataset Analysis – Data Science with Python

## 📌 Project Overview

This project is part of **Task 2** of the Data Science with Python Internship at **MainCrafts Technologies**.

The objective of this project is to analyze the famous **Titanic dataset**, clean the data, answer important questions about passenger survival, and visualize the findings using Python.

## 🎯 Objectives

* Load and explore the Titanic dataset.
* Clean the dataset and handle missing values.
* Analyze passenger survival patterns.
* Compare survival rates between males and females.
* Analyze the effect of passenger class on survival.
* Calculate survival rates for different age groups.
* Create meaningful visualizations using Seaborn and Matplotlib.

## 📊 Dataset

The Titanic dataset contains information about passengers who traveled on the Titanic.

Important features include:

* `PassengerId` – Unique passenger ID
* `Survived` – Survival status (0 = No, 1 = Yes)
* `Pclass` – Passenger class (1st, 2nd, 3rd)
* `Name` – Passenger name
* `Sex` – Passenger gender
* `Age` – Passenger age
* `SibSp` – Number of siblings/spouses aboard
* `Parch` – Number of parents/children aboard
* `Fare` – Ticket fare
* `Embarked` – Port of embarkation

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Seaborn
* Matplotlib
* Jupyter Notebook

## 🧹 Data Cleaning

The following data-cleaning steps were performed:

1. Loaded the Titanic dataset using Pandas.
2. Checked the dataset structure and missing values.
3. Handled missing values in the `Age` column.
4. Checked for duplicate records.
5. Created age groups for survival analysis.

## 🔍 Analysis Questions

The project answers the following questions:

### 1. Who survived more – males or females?

Survival was compared based on passenger gender.

### 2. Did passenger class affect survival chances?

Survival rates were analyzed for 1st, 2nd, and 3rd class passengers.

### 3. What was the survival rate by age group?

Passengers were divided into different age groups and their survival rates were compared.

## 📈 Visualizations

The following visualizations were created:

* 📊 Bar chart of survival by gender
* 📊 Bar chart of survival by passenger class
* 📊 Histogram of passenger ages
* 📊 Survival rate by age group

## 💡 Key Insights

The analysis helps understand how factors such as **gender, passenger class, and age** were associated with survival on the Titanic.

The visualizations make it easier to identify patterns and communicate the results.

## 📁 Project Structure

```text
Titanic-Dataset-Analysis/
│
├── Titanic_Analysis.ipynb
├── titanic.csv
└── README.md
```

## ▶️ How to Run

1. Download or clone this repository.
2. Open the Jupyter Notebook.
3. Make sure the required Python libraries are installed.
4. Place the Titanic dataset in the correct folder.
5. Run the notebook cells step by step.

Install required libraries:

```bash
pip install pandas numpy seaborn matplotlib jupyter
```

## 👨‍💻 Author

**Sairaj Gahir**

Data Science with Python Internship – Task 2

## 📌 Conclusion

This project demonstrates the basic **data science workflow**: data loading, data cleaning, exploratory data analysis, visualization, and extracting meaningful insights from data.
