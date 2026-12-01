
# Data Cleaning and Preprocessing

## Swynex Tech Data Science Internship – Task 1

### Project Objective
The objective of this project is to clean and preprocess a publicly available dataset by identifying missing values, handling incorrect data types, removing duplicate records, and validating the final dataset.

### Dataset
Adult Census Income Dataset

Source: UCI Machine Learning Repository

https://archive.ics.uci.edu/dataset/2/adult

### Technologies Used
- Python
- Pandas
- NumPy
- Jupyter Notebook

### Project Workflow
1. Loaded the dataset.
2. Inspected dataset structure and data types.
3. Identified missing values.
4. Replaced '?' with proper missing values.
5. Handled missing numerical values using median.
6. Handled missing categorical values using mode.
7. Converted numerical columns to appropriate data types.
8. Removed duplicate records.
9. Validated the cleaned dataset.
10. Exported the cleaned dataset as CSV.

### Assumptions
- '?' represents missing information.
- Median imputation is used for numerical columns.
- Mode imputation is used for categorical columns.
- Duplicate records are removed.
- Data types are checked and corrected where necessary.

### Repository Structure
- data/: Cleaned dataset
- notebooks/: Jupyter Notebook
- src/: Python scripts
- README.md: Project documentation
- requirements.txt: Required libraries

### How to Run

Install dependencies:

pip install -r requirements.txt

Launch Jupyter Notebook:

jupyter notebook

Open notebooks/data_cleaning.ipynb.

### Output
The project produces a cleaned CSV dataset after preprocessing and validation.

### Dataset Citation
Becker, B. and Kohavi, R. (1996).
Adult Census Income Dataset.
UCI Machine Learning Repository.
https://doi.org/10.24432/C5XW20
