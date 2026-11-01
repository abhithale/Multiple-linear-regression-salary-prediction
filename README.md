# Multiple Linear Regression – Salary Prediction

## Project Overview

This project uses Multiple Linear Regression, a supervised Machine Learning algorithm, to predict an individual's salary based on three important factors:

- Years of Experience
- Education Years
- Study Hours Per Week

The objective is to understand how multiple independent variables influence salary and build a model that can predict salary using these factors.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset Information

The dataset contains 98 records and 4 columns.

| Column            | Description                           |
| ----------------- | ------------------------------------- |
| YearsExperience   | Total years of work experience        |
| EducationYears    | Number of years of education          |
| StudyHoursPerWeek | Weekly study hours                    |
| Salary_k          | Target variable (salary in thousands) |

## Project Workflow

1. Imported required Python libraries.
2. Loaded the dataset using Pandas.
3. Explored the dataset using head(), shape(), info(), and columns.
4. Checked for missing values.
5. Performed data visualization using Seaborn.
6. Selected independent and dependent variables.
7. Split the dataset into training and testing sets (80:20).
8. Trained the Multiple Linear Regression model.
9. Predicted salary using test data.
10. Evaluated model performance using the R² score.
11. Created an interactive user-input-based salary prediction.

## Model Performance

- Algorithm: Multiple Linear Regression
- Train-Test Split: 80:20
- Random State: 42
- Evaluation Metric: R² Score
- R² Score: 0.8671 (86.71%)

The model achieved an R² score of approximately 86.71% on the test dataset.

## Sample Prediction

The model also accepts user inputs:

- Years of Experience
- Education Years
- Study Hours Per Week

It then predicts the estimated salary based on the trained regression model.

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Navigate to the project folder:

   ```bash
   cd multiple-linear-regression-salary-prediction
   ```

3. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter
   ```

4. Open Jupyter Notebook:

   ```bash
   jupyter notebook or VS code 
   ```

5. Open the notebook and run the cells.

## Key Learnings

- Understanding Multiple Linear Regression.
- Working with independent and dependent variables.
- Data exploration and visualization.
- Training and testing Machine Learning models.
- Evaluating model performance using R² Score.
- Making predictions using a trained model.

## Author

Abhishek Thale

**Aspiring Data Analyst | Machine Learning Enthusiast**
