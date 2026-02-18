
# Insurance-Cost-Analysis
 Medical Insurance Charges Dataset Analysis

This project involves data cleaning, preprocessing, and correlation analysis on a Medical Insurance Charges Dataset using Python libraries like Pandas, NumPy, Seaborn, Matplotlib, and SciPy.

📁 Dataset: insurance.csv

The dataset contains information about individuals such as:

age: Age of the individual

sex: Gender (male or female)

bmi: Body Mass Index

children: Number of children/dependents

smoker: Whether the individual smokes (yes/no)

region: Region in the US (northeast, southeast, southwest, northwest)

charges: Medical insurance cost (target variable)



---

✅ Data Cleaning & Feature Engineering

1. Missing values were checked and handled (if any).


2. Categorical columns were converted to numerical format:

sex ➝ is_female (1 if female, 0 if male)

smoker ➝ is_smoker (1 if smoker, 0 if not)

Regions were one-hot encoded (e.g., region_southeast)
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/740c1319-4beb-42b4-82cb-9abf7aa2331a" />


3. BMI categories were created:

Normal

Overweight

Obese



4. Created a final cleaned dataframe final_df containing selected features for analysis and modeling:

age, is_female, bmi, children, is_smoker, charges, region dummies, and BMI categories.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4a1b5e1d-1171-49ca-a53f-229afba785ab" />




---

📈 Correlation Analysis

Performed Pearson correlation between features and the target variable (charges).

Key insight: is_smoker had the highest positive correlation with charges (≈ 0.78), indicating that smokers tend to incur much higher insurance costs.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/d049dfa4-ac5a-4620-aca3-3bca5b43da7d" />


---

🛠 Tools & Libraries Used

pandas for data manipulation

numpy for numerical operations

seaborn and matplotlib for visualization

scipy.stats for statistical correlation

Jupyter Notebook for implementation



---

📌 Objective

The main goal of this project is to explore how different factors (like smoking, BMI, age, etc.) affect medical insurance charges, which can be useful for:
Building predictive models in healthcare cost estimation

Gaining statistical insights for insurance companies

Building predictive models in healthcare cost estimation

Gaining statistical insights for insurance companies
