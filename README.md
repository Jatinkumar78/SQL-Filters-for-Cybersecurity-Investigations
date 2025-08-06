# SQL-Filters-for-Cybersecurity-Investigations
SQL queries using AND, OR, NOT, and LIKE operators to investigate suspicious login attempts, filter employee data, and support cybersecurity incident analysis. 
---
Cybersecurity-SQL-Filtering-Queries/
│
├── README.md        <-- Put the Markdown portfolio content here
├── screenshots/     <-- Folder to store query result screenshots
│     ├── after_hours_failed_logins.png
│     ├── login_attempts_dates.png
│     ├── outside_mexico_logins.png
│     ├── marketing_east_employees.png
│     ├── finance_sales_employees.png
│     └── non_it_employees.png
├── queries/         <-- Optional folder to store .sql files
│     ├── after_hours_failed_logins.sql
│     ├── login_attempts_dates.sql
│     └── ...

````markdown
# SQL Filters for Cybersecurity Investigations

## 📌 Project Description
As a security professional in a large organization, I investigated suspicious login activities and identified patterns that could indicate security threats. This project demonstrates the use of **SQL filtering techniques** (`AND`, `OR`, `NOT`, `LIKE`) to retrieve and analyze relevant data from organizational databases for security purposes.

---

## 1️⃣ Retrieve After-Hours Failed Login Attempts
**Query:**
```sql
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00:00'
  AND success = 0;
````

**Explanation:**
Filters all failed (`success = 0`) login attempts made after **6:00 PM** to identify potential brute-force or unauthorized activity.

**Screenshot:**
![After Hours Failed Logins](screenshots/after_hours_failed_logins.png)

---

## 2️⃣ Retrieve Login Attempts on Specific Dates

**Query:**

```sql
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-09'
   OR login_date = '2022-05-08';
```

**Explanation:**
Displays all login attempts made on **May 9, 2022**, or **May 8, 2022**, to investigate a specific suspicious incident.

**Screenshot:**
![Login Attempts on Dates](screenshots/login_attempts_dates.png)

---

## 3️⃣ Retrieve Login Attempts Outside of Mexico

**Query:**

```sql
SELECT *
FROM log_in_attempts
WHERE country NOT LIKE 'MEX%';
```

**Explanation:**
Excludes login attempts from **MEX** or **MEXICO** to focus investigation on attempts originating outside Mexico.

**Screenshot:**
![Outside Mexico Logins](screenshots/outside_mexico_logins.png)

---

## 4️⃣ Retrieve Employees in Marketing (East Building)

**Query:**

```sql
SELECT *
FROM employees
WHERE department LIKE '%Marketing%'
  AND office LIKE 'East%';
```

**Explanation:**
Finds employees in the Marketing department located in any East building office for targeted system updates.

**Screenshot:**
![Marketing East Employees](screenshots/marketing_east_employees.png)

---

## 5️⃣ Retrieve Employees in Finance or Sales

**Query:**

```sql
SELECT *
FROM employees
WHERE department LIKE '%Finance%'
   OR department LIKE '%Sales%';
```

**Explanation:**
Retrieves employees in either Finance or Sales departments for bulk updates.

**Screenshot:**
![Finance or Sales Employees](screenshots/finance_sales_employees.png)

---

## 6️⃣ Retrieve All Employees Not in IT

**Query:**

```sql
SELECT *
FROM employees
WHERE department NOT LIKE '%Information Technology%';
```

**Explanation:**
Lists all employees **except** those in Information Technology, as IT machines have already been updated.

**Screenshot:**
![Non-IT Employees](screenshots/non_it_employees.png)

---

## 📄 Summary

In this project, I used **SQL filtering** to:

* Detect suspicious login attempts by **time**, **date**, and **country**.
* Identify specific employees based on **department** and **office location**.
* Exclude irrelevant records for focused security actions.

These techniques are essential in **cybersecurity incident response** and **data-driven decision-making**.

---

## 🛠️ Skills Demonstrated

* SQL Filtering (`AND`, `OR`, `NOT`, `LIKE`)
* Cybersecurity Incident Investigation
* Database Query Optimization
* Data Analysis for Security Operations

```

---

```

