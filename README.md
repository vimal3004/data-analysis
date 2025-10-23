Student Performance Analysis — Case Study
Assignment Title:

Case Study: Student Performance of Theory and Practical Examination

🧠 Objective

The main objective of this project is to explore, analyze, visualize, and model a real-world dataset to understand the factors affecting student academic performance in both theory (Mathematics) and practical (Reading & Writing) examinations.
This study applies data analysis and deep learning techniques to extract insights, visualize trends, and build a predictive model.

📂 Dataset Description
Dataset Title:

Student Performance in Examinations

Source:

Dataset obtained from Kaggle – StudentsPerformance.csv

Total Records: 1000
Total Features: 8 main features + 3 score columns
Type: Numerical and Categorical (Mixed Data)
Feature Description
Feature Name	Type	Description
gender	Categorical	Gender of the student — male or female.
race/ethnicity	Categorical	Socio-cultural background (Group A–E).
parental level of education	Categorical	Highest education level of parents.
lunch	Categorical	Type of lunch provided — standard or free/reduced.
test preparation course	Categorical	Whether the student completed a test prep course.
math score	Numerical	Marks obtained in Mathematics (theory).
reading score	Numerical	Marks obtained in Reading (practical skill).
writing score	Numerical	Marks obtained in Writing (practical skill).
average_score (derived)	Numerical	Average of math, reading, and writing scores. Used as the target variable.
⚙️ Project Workflow
Step 1: Dataset Selection

Dataset: StudentsPerformance.csv

Chosen from Kaggle (Open Educational Dataset)

Type: Mixed (Numerical + Categorical)

Step 2: Data Preprocessing

Handled categorical encoding using LabelEncoder and OneHotEncoder

Normalized numerical columns using StandardScaler

Derived a new target feature: average_score

Split dataset into training (80%) and testing (20%)

Step 3: Data Visualization (EDA)

Used Python (Matplotlib & Seaborn) for graphical analysis:

📊 Distribution plots for each score (Math, Reading, Writing)

📈 Correlation Heatmap to identify relationships between subjects

🧩 Pairplot for visualizing multi-variable relationships

📉 Boxplots to detect outliers and score spread

🎯 Scatterplots to analyze score correlations

Each visualization was interpreted with meaningful insights.

Step 4: Model Building (Deep Learning)

Applied a Deep Learning (MLP Neural Network) model using TensorFlow/Keras

Architecture:

Input layer → Hidden layers (ReLU activation) → Output layer (Linear)

Optimizer: Adam

Loss: Mean Squared Error (MSE)

Evaluation Metric: Mean Absolute Error (MAE) and R² Score

Performed basic hyperparameter tuning for better accuracy.

Step 5: Model Evaluation & Visualization

Evaluated performance using multiple charts:

📉 Loss vs Epochs — to track model convergence

📈 Accuracy vs Epochs — to check training stability

🧮 Predicted vs Actual Score Plot — for regression evaluation

🔍 Error Distribution Chart — to visualize residual errors

Step 6: Conclusion & Future Scope
Conclusion:

Students who completed test preparation courses generally scored higher.

Parental education level had a significant impact on performance.

Female students performed slightly better in Reading and Writing, while male students excelled in Math.

The deep learning model achieved high predictive accuracy, showing good generalization.

Future Scope:

Incorporate additional features like attendance, study hours, school location, etc.

Use advanced models like LSTM or Transformer-based networks for sequential academic data.

Deploy as a web dashboard using Streamlit or Power BI for educators and analysts.