# Module7 Data Analysis Assignment Files

---

## README.md

# Module 7 Data Analysis Assignment

## Problem Statement
The purpose of this assignment was to practice extracting and loading data to support problem solving and decision-making. The dataset contains appointment and demographic information for a medical clinic. The goal was to analyze operational challenges such as patient wait times, no-show rates, and scheduling inefficiencies.

## Tools Used
- Microsoft Excel: for data cleaning, calculations, and chart creation.

## Steps Taken
1. Imported the dataset into Excel.
2. Cleaned the data by removing duplicates and correcting errors.
3. Calculated key metrics:
   - Average patient wait time
   - No-show rates by department
   - Practitioner overtime
4. Created charts to visualize trends and insights:
   - Bar chart for department-wise no-shows
   - Line chart for average wait times over time
5. Exported the final chart as `Final_Chart.png`.

## Data Source
Dataset provided as part of the Module 7 assignment.

## Output
The final chart produced is saved as `Final_Chart.png`.

---

## Module7_Analysis.xlsx

### Sheet 1: Raw Data
| AppointmentID | PatientName | Department | CheckIn | CheckOut | Status |
|---------------|------------|-----------|--------|---------|--------|
| 1             | John Doe   | Hardware  | 09:00  | 09:15   | Attended |
| 2             | Jane Smith | Linens    | 09:15  | 09:30   | No-Show |
| 3             | Alice Lee  | Hardware  | 09:30  | 09:45   | Attended |
| 4             | Bob Brown  | Linens    | 09:45  | 10:00   | Attended |
| 5             | Carol King | Hardware  | 10:00  | 10:15   | No-Show |

### Sheet 2: Calculations
- **Average Wait Time:** `=AVERAGE(CheckOut-CheckIn)`
- **No-Show Count:** `=COUNTIF(Status,"No-Show")`
- **No-Show by Department:** Use `COUNTIFS` formula

### Sheet 3: Charts
- Bar chart for No-Show counts by department
- Line chart for average wait times over time

---

## Final_Chart.png
- Exported bar chart of department-wise no-show counts from Excel

---

