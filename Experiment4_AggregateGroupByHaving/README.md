# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
What is the average dosage prescribed for each medication?

Sample tablePrescriptions Table
```
Medication     AvgDosage
-------------  ----------
Ciprofloxacin  500.0
Doxorubicin    60.0
Ibuprofen      400.0
Levothyroxine  50.0
Lisinopril     10.0
MMR            0.5
Pending        0.0
Prenatal vita  1.0
Sertraline     50.0
Topiramate     25.0
```

```sql
SELECT
  Medication,
  AVG(Dosage) AS AvgDosage
FROM
  Prescriptions
GROUP BY
  Medication;

```

**Output:**

<img width="688" height="791" alt="image" src="https://github.com/user-attachments/assets/cff82e72-e3b7-479a-9e8f-84aed894b240" />

**Question 2**
---
How many patients are there in each city?
```
Sample table: Patients Table

Address     TotalPatients
----------  -------------
Berlin      3
Chicago     4
Mexico      3
```

```sql
select Address,count(*)
as TotalPatients
from Patients
group by Address
```

**Output:**

<img width="733" height="441" alt="image" src="https://github.com/user-attachments/assets/421258be-e361-4d51-802f-e15db4342e0c" />


**Question 3**

Write a SQL Query to find how many medications are prescribed for each patient?

Sample table:MedicalRecords Table
```
PatientID   AvgMedications
----------  --------------
4           5
6           1
7           1
8           3
```

```sql
SELECT PatientID,COUNT(*) AS 
AvgMedications
FROM MedicalRecords
GROUP BY PatientID;
```

**Output:**

<img width="737" height="670" alt="image" src="https://github.com/user-attachments/assets/e4f06bb3-6b8f-4fb6-85bf-251bee2157ec" />

**Question 4**
---
Write a SQL query to find the maximum purchase amount.

Sample table: orders
```
ord_no      purch_amt   ord_date    customer_id  salesman_id

----------  ----------  ----------  -----------  -----------

70001       150.5       2012-10-05  3005         5002

70009       270.65      2012-09-10  3001         5005

70002       65.26       2012-10-05  3002         5001
```

```sql
SELECT
  MAX(purch_amt) AS MAXIMUM
FROM
  orders;
```

**Output:**

<img width="717" height="542" alt="image" src="https://github.com/user-attachments/assets/0775c8fe-7661-4a4b-8d50-0df820a8b040" />

**Question 5**
---
Write a SQL query to find the total income of employees aged 40 or above.

Table: employee
```
name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
```

```sql
SELECT
  SUM(income) AS total_income
FROM
  employee
WHERE
  age >= 40;—
```

**Output:**

<img width="716" height="502" alt="image" src="https://github.com/user-attachments/assets/1215dbad-9a12-483f-b08a-777fd4732dea" />


**Question 6**
---
Write a SQL query to find the number of employees whose age is greater than 32.

Sample table: employee

```sql
SELECT
  COUNT(*) AS COUNT
FROM
  employee
WHERE
  age > 32;
```

**Output:**

<img width="742" height="540" alt="image" src="https://github.com/user-attachments/assets/f327d5cc-f66b-47a3-82e2-637c79f0199a" />

**Question 7**
---
Write a SQL query to find the average length of names for people living in Chennai?

Table: customer
```
name        type
----------  ----------
id          INTEGER
name        TEXT   
city        TEXT
email       TEXT
phone       INTEGER
```

```sql
SELECT
  AVG(LENGTH(name)) AS avg_name_length
FROM
  customer
WHERE
  city = 'Chennai';
```

**Output:**

<img width="738" height="491" alt="image" src="https://github.com/user-attachments/assets/7b69ade1-244c-4e7b-a572-b18a8513781e" />

**Question 8**
---
Write the SQL query that accomplishes the grouping of data by joining date (jdate), calculates the maximum work hours for each date, and excludes dates where the maximum work hour is not greater than 12.

Sample table: employee1

```
jdate       MAX(workhour)
----------  -------------
2004.0      15
2006.0      15
```

```sql
SELECT
  jdate,
  MAX(workhour) AS "MAX(workhour)"
FROM
  employee1
GROUP BY
  jdate
HAVING
  MAX(workhour) > 12;
```

**Output:**

<img width="747" height="406" alt="image" src="https://github.com/user-attachments/assets/aabaa594-d829-4545-a30b-713eee2ac174" />

**Question 9**
---
Write the SQL query that achieves the grouping of data by occupation, calculates the total work hours for each occupation, and excludes occupations where the total work hour sum is not greater than 20.

Sample table: employee1
```
occupation  SUM(workhour)
----------  -------------
Business    30
Doctor      30
Engineer    24
Teacher     27
```

```sql
SELECT
  occupation,
  SUM(workhour) AS "SUM(workhour)"
FROM
  employee1
GROUP BY
  occupation
HAVING
  SUM(workhour) > 20;
```

**Output:**

<img width="737" height="516" alt="image" src="https://github.com/user-attachments/assets/cf885459-8705-48d0-b6d5-0855e0caa11a" />

**Question 10**
---
Write the SQL query that achieves the grouping of data by occupation, calculates the average work hours for each occupation, and includes only those occupations where the average work hour falls between 10 and 12.

Sample table: employee1
```
occupation  AVG(workhour)
----------  -------------
Business    10.0
Engineer    12.0
```

```sql
SELECT
  occupation,
  AVG(workhour) AS "AVG(workhour)"
FROM
  employee1
GROUP BY
  occupation
HAVING
  AVG(workhour) BETWEEN 10 AND 12;
```

**Output:**

<img width="730" height="382" alt="image" src="https://github.com/user-attachments/assets/e58963b2-ac43-4c5a-827e-808509898e3f" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
