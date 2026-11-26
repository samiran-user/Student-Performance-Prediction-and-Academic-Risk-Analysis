# Student Performance Prediction and Academic Risk Analysis 

A machine learning project that predicts student exam results and finds students who are at risk of failing, so teachers can help them early.

## What it does
- Predicts final exam marks
- Predicts Pass or Fail
- Shows academic risk level (Low, Medium, High)
- Groups students into High Performing, Average and At-Risk
- Finds the main factors that affect performance

## Models used
- Linear Regression: predicts final marks
- Logistic Regression: predicts Pass/Fail
- KNN: finds similar students
- K-Means: groups students into segments

## Results
| Model | Score |
|---|---|
| Linear Regression | R² = 0.88 |
| Logistic Regression | Accuracy = 88% |
| KNN | Accuracy = 91% |

Top factors: Previous Marks, Study Hours, Assignment/Internal Marks, Attendance.

## Dataset
`student_performance_data.csv` has attendance, study hours, previous marks, assignment marks, internal marks and final exam marks. The data is synthetic (created for demonstration).

## How to run
1. Open [Google Colab](https://colab.research.google.com/)
2. Upload `Student_Performance_Risk_Analysis.ipynb`
3. Run all cells
4. Upload `student_performance_data.csv` when asked

## Files
- `Student_Performance_Risk_Analysis.ipynb` - main notebook
- `student_performance_data.csv` - dataset

## Tools
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn

## Author
Samiran Chanak
