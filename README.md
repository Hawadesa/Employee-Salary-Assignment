Employee Salary Data Processing (Python & R)
Project Overview
This project demonstrates a complete data processing workflow using Python and R. The goal is to extract, process, and export employee salary information from a dataset, and then use R to unzip and display the exported data.
The dataset used in this project is sourced from Kaggle.
 Objectives
•	Import salary data into Python
•	Process data using a Python dictionary
•	Retrieve employee details using a custom function
•	Implement error handling
•	Export selected employee details to a CSV file
•	Compress the output into a ZIP folder
•	Use R to unzip and display the exported data
 Technologies Used
•	Python (Jupyter Notebook)
•	R 
•	Libraries:
o	pandas
o	csv
o	os
o	zipfile
Project Structure
Employee-Salary-Assignment/
│
├── employee_salary_assignment.ipynb   # Main Python notebook
├── view_employee.R                   # R script for unzipping and displaying data
├── README.md                         # Project documentation
├── Employee_Profile.zip              # Zipped output folder
└── data/
    └── Salaries.csv                  # Dataset from Kaggle
Setup Instructions
1. Install Python Dependencies
Run the following command:
pip install pandas kaggle
2. Download Dataset from Kaggle
Use the Kaggle API:
kaggle datasets download -d kaggle/sf-salaries
Unzip the dataset into a folder named data/
3. Run the Jupyter Notebook
1.	Open the notebook:
employee_salary_assignment.ipynb
2.	Run all cells step-by-step.
3.	When prompted, enter an employee name (e.g., NATHANIEL FORD).
 Key Features
 Data Processing
•	Converts dataset into a Python dictionary for fast lookup
Employee Search Function
•	Retrieves employee details using their name
 Error Handling
•	Handles:
o	Missing files
o	Invalid inputs
o	Employee not found cases
 Data Export
•	Saves selected employee details into:
Employee Profile/employee_profile.csv
File Compression
•	Creates:
Employee_Profile.zip

Example Output
Name,JobTitle,TotalPay
NATHANIEL FORD,GENERAL MANAGER,567595.43

R Script Execution
Run the R script:
view_employee.R
What it does:
•	Unzips Employee_Profile.zip
•	Reads the CSV file
•	Displays employee data in the console
Error Handling
The project includes error handling for:
•	Missing dataset file
•	Incorrect column names
•	Invalid employee input
•	Missing exported files
 How to Run (Quick Summary)
1.	Install dependencies
2.	Download dataset
3.	Run Jupyter Notebook
4.	Export employee data
5.	Run R script to unzip and display

Notes
•	Ensure all files are in the correct directory before running the code
•	The dataset is large; loading may take a few seconds
•	Employee names must match dataset entries (case-insensitive handling included)

Author
LUCY HAWADESA MOROA

