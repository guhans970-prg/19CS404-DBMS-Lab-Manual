# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
What is the average dosage prescribed for each medication?
```
Sample tablePrescriptions Table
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
```
SELECT
  Medication,
  AVG(Dosage) AS AvgDosage
FROM
  Prescriptions
GROUP BY
  Medication;
```
**Output:**

<img width="697" height="745" alt="438733614-cbf06455-04ba-4d64-899c-19b9f6285e48" src="https://github.com/user-attachments/assets/50daafd9-b340-4b1a-8cd6-f3a8ba01e0ce" />


**Question 2**
How many patients are there in each city?
```
Sample table: Patients Table

Address     TotalPatients
----------  -------------
Berlin      3
Chicago     4
Mexico      3
```
```
select Address,count(*)
as TotalPatients
from Patients
group by Address
```

**Output:**
<img width="661" height="396" alt="438736526-8d4957fe-fb4f-4c02-a28e-1f6c65c3430c" src="https://github.com/user-attachments/assets/2f065341-3917-4c58-ad0a-ceb663dc6bd3" />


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
```
SELECT PatientID,COUNT(*) AS 
AvgMedications
FROM MedicalRecords
GROUP BY PatientID;
```
**Output:**
<img width="679" height="614" alt="438736832-03cd9d50-06b5-4812-9c53-729d7557944f" src="https://github.com/user-attachments/assets/8e4d1306-47de-4379-8677-7684e20dde34" />


**Question 4**
Write a SQL query to find the maximum purchase amount.

Sample table: orders
```
ord_no      purch_amt   ord_date    customer_id  salesman_id

----------  ----------  ----------  -----------  -----------

70001       150.5       2012-10-05  3005         5002

70009       270.65      2012-09-10  3001         5005

70002       65.26       2012-10-05  3002         5001
```
```
SELECT
  MAX(purch_amt) AS MAXIMUM
FROM
  orders;
```

**Output:**
<img width="408" height="298" alt="438737116-3b0552ba-cb0f-47b2-a14f-4f41e3f13b8a" src="https://github.com/user-attachments/assets/429b83fa-7782-4baf-9019-0c8c7b5c01c8" />


**Question 5**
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
```
SELECT
  SUM(income) AS total_income
FROM
  employee
WHERE
  age >= 40;
```


**Output:**
<img width="442" height="308" alt="438737389-7dd0627c-5b47-45cd-9da2-b4c8b2308c33" src="https://github.com/user-attachments/assets/2623e6ff-1fd3-4f5c-9b9f-bce354f728d2" />



**Question 6**
Write a SQL query to find the number of employees whose age is greater than 32.

Sample table: employee
```
SELECT
  COUNT(*) AS COUNT
FROM
  employee
WHERE
  age > 32;
```



**Output:**
<img width="439" height="321" alt="438737785-facbdbb0-4fdf-4680-a2f2-05496c32ebde" src="https://github.com/user-attachments/assets/0e65d583-05b4-42fd-85a7-d57d776e05ec" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
