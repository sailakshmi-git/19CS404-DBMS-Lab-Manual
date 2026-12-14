# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**

Create a table named Products with the following constraints: ProductID as INTEGER should be the primary key. ProductName as TEXT should be unique and not NULL. Price as REAL should be greater than 0. StockQuantity as INTEGER should be non-negative.
```
-- create table Products(
ProductID integer primary key,
ProductName text not null unique,
Price real check(Price>0),
StockQuantity integer check(StockQuantity>=0)
);
```

**Output:**

<img width="722" height="577" alt="image" src="https://github.com/user-attachments/assets/aef32d16-9d75-4192-bb0e-723616211cfb" />


**Question 2**
---
Write a SQL Query for inserting the below values in the table Customers

ID NAME AGE ADDRESS SALARY

```
insert into Customers(ID,NAME,AGE,ADDRESS,SALARY)
values(1,"Ramesh",32,"Ahmedabad",2000),(2,"Khilan",25,"Delhi",1500),(3,"Kaushik",23,"Kota",2000)
```

**Output:**

<img width="732" height="586" alt="image" src="https://github.com/user-attachments/assets/24917ce4-26b2-4292-a2db-f927f234d58b" />


**Question 3**
---
Write a SQL Query to change the name of attribute "name" to "first_name" and add mobilenumber as number ,DOB as Date in the table Companies.

```sql
alter table Companies rename column name to first_name;
alter table Companies add mobilenumber number;
alter table Companies add column DOB Date;
```

**Output:**

<img width="740" height="595" alt="image" src="https://github.com/user-attachments/assets/94a82928-f118-45c1-afdc-2117502b372d" />

**Question 4**
---
Write a SQL query to Add a new column Mobilenumber as number in the Student_details table.

Sample table: Student_details

cid name type notnu dflt_value pk


```sql
alter table Student_details add column Mobilenumber number;
```

**Output:**

<img width="732" height="593" alt="image" src="https://github.com/user-attachments/assets/c1763f86-6307-4287-b45a-ddc416391857" />

**Question 5**
---
Create a table named Customers with the following columns:

CustomerID as INTEGER Name as TEXT Email as TEXT JoinDate as DATETIME

```sql
create table Customers(
CustomerID INTEGER,
Name TEXT,
Email TEXT,
JoinDate DATETIME);
```

**Output:**

<img width="726" height="588" alt="image" src="https://github.com/user-attachments/assets/044f6d3f-d12e-4fac-aa00-8c0f865b638a" />

**Question 6**
---
create a table named jobs including columns job_id, job_title, min_salary and max_salary, and make sure that, the default value for job_title is blank and min_salary is 8000 and max_salary is NULL will be entered automatically at the time of insertion if no value assigned for the specified columns.

```sql
create table jobs(
job_id,
job_title default"",
min_salary integer default 8000,
max_salary integer);
```

**Output:**

<img width="742" height="592" alt="image" src="https://github.com/user-attachments/assets/7c8bab39-9b4c-4bf3-a61f-487d4856cfef" />

**Question 7**
Create a table named Shipments with the following constraints: ShipmentID as INTEGER should be the primary key. ShipmentDate as DATE. SupplierID as INTEGER should be a foreign key referencing Suppliers(SupplierID). OrderID as INTEGER should be a foreign key referencing Orders(OrderID).
```sql
create table Shipments (
ShipmentID integer primary key,
ShipmentDate date,
SupplierID integer,
OrderID integer,
FOREIGN KEY (SupplierID) references Suppliers(SupplierID),
FOREIGN KEY (OrderID) references Orders(OrderID)
);
```

**Output:**

<img width="740" height="585" alt="image" src="https://github.com/user-attachments/assets/138bdb6e-de6e-4d68-b4a9-db379a732e9c" />


**Question 8**
---
Insert the below data into the Employee table, allowing the Department and Salary columns to take their default values.

EmployeeID Name Position

```sql
insert into Employee(EmployeeID,Name,Position)
values(4,"Emily White","Analyst");
```

**Output:**

<img width="725" height="592" alt="image" src="https://github.com/user-attachments/assets/b72a9c0c-b9d6-459f-a177-9bd29297eeda" />

**Question 9**
---
Create a table named Invoices with the following constraints: InvoiceID as INTEGER should be the primary key. InvoiceDate as DATE. Amount as REAL should be greater than 0. DueDate as DATE should be greater than the InvoiceDate. OrderID as INTEGER should be a foreign key referencing Orders(OrderID).
```sql
create table Invoices(
InvoiceID integer primary key,
InvoiceDate fate,
Amount real check(Amount>0),
DueDate date check(DueDate>InvoiceDate),
OrderID integer,
foreign key (OrderID) references Orders(OrderID));
```

**Output:**

<img width="737" height="587" alt="image" src="https://github.com/user-attachments/assets/22cbd987-3e8d-4cb6-a08e-bc901b3a777a" />


**Question 10**
---
Insert all books from Out_of_print_books into Books

Table attributes are ISBN, Title, Author, Publisher, YearPublished

```sql
insert into Books select * from Out_of_print_books
```

**Output:**

<img width="732" height="578" alt="image" src="https://github.com/user-attachments/assets/0494f706-31ad-4cc5-941d-26a64d82bdd9" />

## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
