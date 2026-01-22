# Date / Calendar Table Generator (Power Query M & DAX)

This repository contains multiple methods to generate a Date/Calendar table for Power BI reports. The same approaches can also be used in Excel (Power Pivot).

M language and DAX code examples are available in the repository in the corresponding numbered folders.

Video walkthrough: `YoutubeLink` (replace with the actual URL).

A calendar table can be generated either using Power Query (M language) or DAX (Power BI Table view).

The calendar table includes the following columns:
- Date (between two dates)
- Year
- MonthName
- MonthNo
- Quarter
- WeekOfYear
- WeekOfMonth
- DayName
- Day
- DayOfYear

---

## Core logic (applies to all methods)

1. Enter / create / assign `StartDate` and `EndDate` for the Date column (either as parameters, function inputs, or derived from a fact table).  
2. Calculate how many days are in the range.  
3. Generate a date list starting from `StartDate` to `EndDate`.  
4. Convert the list to a table.  
5. Add all derived attributes: Year, MonthName, MonthNo, Quarter, WeekOfYear, WeekOfMonth, DayName, Day, DayOfYear.

---

## Repository structure (high level)

- `1 - Date/Calendar table - Using Parameters (Power Query – M Language)`  
  This folder contains the M code saved as `.txt` files. Use these files to copy/paste into Power BI or Excel Power Query Advanced Editor.

- `2 - Date/Calendar table - Using Functions (Power Query – M Language)`  
  M function examples (`.txt`) that you can load and invoke with StartDate and EndDate.

- `3 - Date/Calendar table - Using Dynamic Parameters (Power Query – M Language)`  
  Examples showing parameters that reference the min/max dates from a fact table.

- `4 - Date/Calendar table - Dynamic Table (Power Query – M Language)`  
  M scripts that create a dynamic calendar table referencing the fact table (no parameters required).

- `5 - Date/Calendar table - Dynamic Table (Power BI Table View – DAX)`  
  DAX table creation examples (created in Power BI Desktop Table view).

---

## Methods (step summaries)

### 1 - Date/Calendar table — Using Parameters (Power Query – M Language)  
Folder: `1 - Date/Calendar table - Using Parameters (Power Query – M Language)` (contains `.txt` files)

- Create parameters named `StartDate` and `EndDate`.  
- Open a blank query and paste the M code from the `.txt` file.  
- The script reads the `StartDate` and `EndDate` parameters and calculates the number of days in the range.  
- Generate a date list from `StartDate` to `EndDate`.  
- Convert the list to a table and add attributes: Year, MonthName, MonthNo, Quarter, WeekOfYear, WeekOfMonth, DayName, Day, DayOfYear.



---

### 2 - Date/Calendar table — Using Functions (Power Query – M Language)  
Folder: `2 - Date/Calendar table - Using Functions (Power Query – M Language)`

- Write an M function that accepts `StartDate` and `EndDate` as inputs.  
- Function calculates the day count, generates the date list, converts to a table, and adds attributes.  
- Save the M code as a function (`.txt` file -> load into Power Query).  
- Invoke the function and provide `StartDate` and `EndDate` when running.

---

### 3 - Date/Calendar table — Using Dynamic Parameters (Power Query – M Language)  
Folder: `3 - Date/Calendar table - Using Dynamic Parameters (Power Query – M Language)`

- Create parameters for `StartDate` and `EndDate` referencing the first date (min) and last date (max) from your fact table.  
- Use a blank query and paste the M script that reads these parameters, generates the date list, converts to table, and adds attributes.

---

### 4 - Date/Calendar table — Dynamic Table (Power Query – M Language)  
Folder: `4 - Date/Calendar table - Dynamic Table (Power Query – M Language)`

- Write an M script that determines `StartDate` and `EndDate` by reading the fact table (store them in variables).  
- Calculate the number of days in the range.  
- Generate the date list from `StartDate` to `EndDate`, convert it to a table, and add all calendar attributes.

---

### 5 - Date/Calendar table — Dynamic Table (Power BI Table View – DAX)  
Folder: `5 - Date/Calendar table - Dynamic Table (Power BI Table View – DAX)`

- In Power BI Desktop, go to Table view → Home → New table.  
- Paste the DAX code (replace `Customers_Northwind[date]` with your date column) and save the table.


---

## How to test / use the M code (Power BI Desktop or Excel)

1. Open Power BI Desktop (or Excel with Power Query).  
2. Home → Get Data → Blank Query.  
3. In Power Query Editor: Home → Advanced Editor.  
4. Open the corresponding `.txt` file in the relevant folder and copy the M code.  
5. If the script uses parameters, create `StartDate` and `EndDate` in Power Query (Manage Parameters) or ensure referenced query names exist.  
6. Paste the M code into Advanced Editor and click Done.  
7. Close & Apply to load the calendar table. Validate columns and values.

Notes:
- For `.txt` files in Folder 1: each file contains a complete query that uses parameters named `StartDate` and `EndDate`. Create those parameters and then run the query.  
- For Function-based files (Folder 2): load the function into Power Query, then Invoke the function and pass StartDate and EndDate values.

---

## Notes and troubleshooting

- Ensure parameter and query names in the M code match exactly the names you create in Power Query.  
- Week and quarter calculations may be affected by locale and first-day-of-week settings—verify results for your locale.  
- If you get errors about missing queries, load the required fact table first or adjust the script to the correct query name.  

---

