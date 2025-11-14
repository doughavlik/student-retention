# 📊 Ascender Student Enrollment & Withdrawal Data Files

This documentation defines the structure of `.csv` and `.xlsx` files exported from Ascender for a Texas public charter school district. These files capture **student enrollment, withdrawal, and attendance data**. Accurate interpretation is essential for generating retention reports for district stakeholders and bond holders.

---

## 1800 - Attendance & Status Report (example filename: `DRptSat1800_2025_001.xlsx`)

**Purpose:**  
Summarizes student status, withdrawal counts, and attendance counts.

**Columns:**

- Student ID: Unique Ascender student identifier.  
- Last Name: Student last name.  
- First Name: Student first name.  
- MI: Middle initial.  
- Grade: Numeric grade level.  
- WD Counts: Number of withdrawal events recorded.  
- Abs Counts: Number of absences recorded.  
- Track: Track code (program variation).  
- Active Status: Indicates if student is currently active (`1`) or withdrawn (`2`).  
- Original Entry Date: First date of enrollment in district.

**Filename format:**

- The final three characters at the end of the filename (but before the `.xlsx` file extention) is the Campus identifier (for example, for the filename `DRptSat1800_2025_001.xlsx` the Campus identifier is `"001"`

---

## 2100 - Withdrawal Detail Report (example filename: `DRptSrg2100_2025_001.xlsx`)

**Purpose:**  
Provides detailed withdrawal records for each student, including compliance codes.

**Columns:**

- Student Name: Full name.  
- Grade: Numeric grade level.  
- Track: Track code.  
- Student ID: Unique Ascender student identifier.  
- Orig Date: Original enrollment date.  
- Entry Date: Campus entry date.  
- WD Date: Withdrawal date.  
- WD Cd: Local withdrawal code.  
- PEIMS Cd: State PEIMS withdrawal code.  
- Campus: Campus identifier.

---

## 2200 - Students that Withdrew in the Start of the Year (example filename: `DRptSrg2200_2025.xlsx`)

**Purpose:**  
Lists students that withdrew in the start of the year.

**Columns:**

- Student Name: Full name.  
- Grade: Numeric grade level.  
- Track: Track code.  
- Student ID: Unique Ascender student identifier.  
- Actv Cd: Active code (`2` = enrolled, other values may indicate status changes).  
- Orig Entry Date: Original enrollment date.  
- WD Code: Withdrawal code (blank if active).  
- WD Date: Withdrawal date (blank if active).  
- PEIMS Code: State PEIMS code (blank if active).  
- Campus: Campus identifier.

---

# Normalizing Data in `Student Data`

**Columns:**

- Campus: format as an integer. For example, normalize "001" to 1, and normalize "041" to 41.
- Grade: format as a two character string. For example, normalize 5 to "05"
- Last Name, First Name, MI: combine these three columns into the column `Student Name` in the format "Lastname, Firstname MI". Then remove then those columns (Last Name, First Name, MI)

---

# Directions for Combining Ascender Export Files

## Combining `1800 - Attendance & Status Report` and `2100 - Withdrawal Detail Report`

Left join these files using the pair of Student ID and School Year as the key. The main purpose of the join is to obtain the Withdrawal date for the students that withdrew.

## Append to the above the `2200 - Students that Withdrew in the Start of the Year`

Append to the above the `Students that Withdrew in the Start of the Year`

--- 

# 🔎 Usage Notes for Replit App

- Key Identifiers:  
  
  - Catenate the Student ID and school year for the primary key across all files.  
  - Campus allows filtering by location.  
  - PEIMS Cd ensures compliance with Texas Education Agency reporting.

- Retention Analysis:  
  
  - Track WD Cd vs. PEIMS Cd for local vs. state reporting alignment.

# Key Dates for Retention Calculations

| School Year | Start of School Year | Snapshot Date    | End of School Year |
| ----------- | -------------------- | ---------------- | ------------------ |
| 2020        | August 12, 2019      | October 25, 2019 | May 21, 2020       |
| 2021        | August 17, 2020      | October 30, 2020 | May 27, 2021       |
| 2022        | August 16, 2021      | October 29, 2021 | May 26, 2022       |
| 2023        | August 11, 2022      | October 28, 2022 | May 26, 2023       |
| 2024        | August 10, 2023      | October 27, 2023 | May 29, 2024       |
| 2025        | August 19, 2024      | October 25, 2024 | May 23, 2025       |
| 2026        | August 12, 2025      | October 31, 2025 | May 22, 2026       |

# Snapshot Date in Texas Public Charter Schools

## Definition

The Snapshot Date refers to the last Friday in October each school year. On this date, Texas public schools—including charter districts—report official enrollment data to the Texas Education Agency (TEA).

## Purpose

This date anchors the Fall PEIMS (Public Education Information Management System) submission and serves as the baseline for various TEA accountability reports, including:

- Snapshot District Profiles

## Data Captured

On Snapshot Date, schools report:

- Total student enrollment
- Campus and district-level identifiers

## Relevance to Retention Metrics

- **Baseline Cohort**: Students enrolled on Snapshot Date form the cohort for Fall-to-Fall Retention analysis.
- **Bond Reporting**: Charter school bond holders often require metrics tied to stable enrollment and demographic trends. Using Snapshot Date ensures consistency with TEA standards.
- **Comparability**: Enables benchmarking against other districts or charters using TEA’s Snapshot Profiles and TAPR data.

## Strategic Use in Reporting

To align retention dashboards with TEA standards:

- Track **Fall-to-Fall retention**: Percentage of students who remain enrolled from one Snapshot Date to the next.
- Analyze **withdrawal trends**: Breakdown of students who exited after Snapshot Date.

# Definitions

- FTYER: Fall-to-Year-End Retention
- FTFR: Fall-to-Fall Retention
- YETYSR: Year-End-to-Year-Start Retention
- SD: Snapshot Date
- WD Date: Withdrawal Date
- ED: Enrollment Date - may be the same as Entry Date, Orig Date, or Original Entry Date columns in various Ascender exports
- YS: Year Start - the start of the School Year
- EOY: End Of Year - specifically the end of the School Year
- Campus 1: Morton Road
- Campus 2: Cypress
- Campus 41: Eleventh Street
- KG: as a Grade, this means kindergarten, sometime abbreviated as `K`

# Reporting Requirements

The app needs to supply the following reports at a minimum. 

## FTYER

### Business Logic

| Condition                                                  | Result              |
| ---------------------------------------------------------- | ------------------- |
| If WD Date is on or before SD                              | FTYER is blank      |
| If ED is on or before SD and WD Date is on or before EOY   | FTYER is "CHURNED"  |
| If ED is on or before SD and WD Date is blank or after EOY | FTYER is "RETAINED" |

## FTFR

### Business Logic

| Earlier Year                                                                   | Subsequent Year ED                                                                           | Subsequent Year WD Date                                           | Fall-to-Fall Retention                    |
| ------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------- |
| If in the earlier school year the student was a fall-to-year-end **retention** | and in the subsequent year the student's **<mark>ED</mark> was on or before SD**             | and in the subsequent year the student had **no WD Date**         | then enter `Retained` in the earlier year |
| If in the earlier school year the student was a fall-to-year-end **retention** | and in the subsequent year the student's **<mark>ED</mark> was on or before SD**             | and in the subsequent year the student's **WD Date was after SD** | then enter `Retained` in the earlier year |
| If in the earlier school year the student was a fall-to-year-end **retention** | and in the subsequent school year the student's **<mark>WD Date</mark> was on or before SD** |                                                                   | then enter `Churned` in the earlier year  |
| If in the earlier school year the student was a fall-to-year-end **retention** | and in the subsequent school year, the student's **<mark>ED</mark> was after SD**            |                                                                   | then enter `Churned` in the earlier year  |
| If in the earlier school year the student was a fall-to-year-end **retention** | and the student does not appear in the subsequent year                                       |                                                                   | then enter `Churned` in the earlier year  |
| If in the earlier school year the student was a fall-to-year-end **churn**     |                                                                                              |                                                                   | then enter `Churned` in the earlier year  |

## YETYSR

### Definition

The number of students re-enrolling (at the beginning of each school year) divided by the number of students enrolled (as of the last day of the prior school year).

### Business Logic

| Earlier Year                                                                         | Subsequent Year ED                                                  | Subsequent Year WD Date                                                    | Year-End-to-Year-Start Retention          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------- |
| If in the earlier school year the student's **ED was before EOY and had no WD Date** | and in the subsequent year the student's **ED was on or before YS** | and in the subsequent year the student's **WD Date was blank or after YS** | then enter `Retained` in the earlier year |
| If in the earlier school year the student's **ED was before EOY and had no WD Date** | and in the subsequent year the student's **ED was after YS**        |                                                                            | then enter `Churned` in the earlier year  |
| If in the earlier school year the student's **ED was before EOY and had no WD Date** |                                                                     | and in the subsequent year the student's **WD Date was on or before YS**   | then enter `Churned` in the earlier year  |
| If in the earlier school year the student's **ED was before EOY and had no WD Date** | and in the subsequent year **there in no data on the student**      |                                                                            | then enter `Churned` in the earlier year  |
| If in the earlier school year the student's **WD Date was before EOY**               |                                                                     |                                                                            | then enter a blank in the earlier year    |

---

# Add Columns in `Student Data`

**Add Columns:**

- Fall-to-Year-End Retention
- Fall-to-Fall Retention
- Year-End-to-Year-Start Retention

# Reorder the Columns

**Place the columns in this order in the table:**

| Column Header                    | Example Value                      |
| -------------------------------- | ---------------------------------- |
| Student ID                       | 103466                             |
| School Year                      | 2025                               |
| Student Name                     | EVERETT, DANIEL J                  |
| Fall-to-Year-End Retention       | Churned                            |
| Fall-to-Fall Retention           |                                    |
| Year-End-to-Year-Start Retention |                                    |
| Orig Date                        | 2024-08-19 00:00:00                |
| WD Date                          | 2024-11-11 00:00:00                |
| Grade                            | 05                                 |
| Campus                           | 1                                  |
| WD Description                   | Transfer to other TX public school |
| WD Counts                        | 1                                  |
| Abs Counts                       | 11                                 |
| Track                            | 0                                  |
| Source File Type                 | attendance_status                  |
| WD Cd                            | 78                                 |
| PEIMS Cd                         | 78.0                               |
| Entry Date                       | 2024-08-19 00:00:00                |
| Active Status                    |                                    |

**Use the same order in the Student Data tab of the Generate Excel Report output.**

# Grade and School Year Martrix Reporting Format

**Instructions:** 

- Make this one of the available formats for viewing the retention numbers. 
- In the **Generate Excel Report** option, include one tab each in this format for:
  - FTYER
  - FTFR
  - YETYSR
  - In each tab, repeat the matrix for each of the campuses. Repeat the column headers on each matrix.
- The column header lists only one school year (the earlier of the two school years being compared in the case of FTFR and YETYSR).
- Do not include the Grade 12 row for any of the matrices.
- Show matrix values with the `%` sign in every cell.
- This is an example for illustrative purposes:

## Eleventh Street Campus - Year-End-to-Year-Start Retention

| Grade | 2021-2022 School Year | 2022-2023 School Year | 2023-2024 School Year | 2024-2025 School Year |
| ----- | --------------------- | --------------------- | --------------------- | --------------------- |
| K     | 72%                   | 77%                   | 77%                   | 77%                   |
| 1     | 78%                   | 85%                   | 77%                   | 87%                   |
| 2     | 63%                   | 81%                   | 75%                   | 82%                   |
| 3     | 69%                   | 71%                   | 75%                   | 82%                   |
| 4     | N/A                   | N/A                   | N/A                   | N/A                   |
| 5     | N/A                   | N/A                   | N/A                   | N/A                   |
| 6     | N/A                   | N/A                   | N/A                   | N/A                   |
| 7     | N/A                   | N/A                   | N/A                   | N/A                   |
| 8     | N/A                   | N/A                   | N/A                   | N/A                   |
| 9     | N/A                   | N/A                   | N/A                   | N/A                   |
| 10    | N/A                   | N/A                   | N/A                   | N/A                   |
| 11    | N/A                   | N/A                   | N/A                   | N/A                   |

## Morton Road Campus - Year-End-to-Year-Start Retention

| Grade | 2021-2022 School Year | 2022-2023 School Year | 2023-2024 School Year | 2024-2025 School Year |
| ----- | --------------------- | --------------------- | --------------------- | --------------------- |
| K     | 72%                   | 77%                   | 77%                   | 77%                   |
| 1     | 78%                   | 85%                   | 77%                   | 87%                   |
| 2     | 63%                   | 81%                   | 75%                   | 82%                   |
| 3     | 69%                   | 71%                   | 75%                   | 82%                   |
| 4     | N/A                   | N/A                   | N/A                   | N/A                   |
| 5     | N/A                   | N/A                   | N/A                   | N/A                   |
| 6     | N/A                   | N/A                   | N/A                   | N/A                   |
| 7     | N/A                   | N/A                   | N/A                   | N/A                   |
| 8     | N/A                   | N/A                   | N/A                   | N/A                   |
| 9     | N/A                   | N/A                   | N/A                   | N/A                   |
| 10    | N/A                   | N/A                   | N/A                   | N/A                   |
| 11    | N/A                   | N/A                   | N/A                   | N/A                   |

## Cypress Campus - Year-End-to-Year-Start Retention

| Grade | 2021-2022 School Year | 2022-2023 School Year | 2023-2024 School Year | 2024-2025 School Year |
| ----- | --------------------- | --------------------- | --------------------- | --------------------- |
| K     | 72%                   | 77%                   | 77%                   | 77%                   |
| 1     | 78%                   | 85%                   | 77%                   | 87%                   |
| 2     | 63%                   | 81%                   | 75%                   | 82%                   |
| 3     | 69%                   | 71%                   | 75%                   | 82%                   |
| 4     | N/A                   | N/A                   | N/A                   | N/A                   |
| 5     | N/A                   | N/A                   | N/A                   | N/A                   |
| 6     | N/A                   | N/A                   | N/A                   | N/A                   |
| 7     | N/A                   | N/A                   | N/A                   | N/A                   |
| 8     | N/A                   | N/A                   | N/A                   | N/A                   |
| 9     | N/A                   | N/A                   | N/A                   | N/A                   |
| 10    | N/A                   | N/A                   | N/A                   | N/A                   |
| 11    | N/A                   | N/A                   | N/A                   | N/A                   |
