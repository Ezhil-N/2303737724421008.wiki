CREATE TABLE employee (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(50),
    department VARCHAR(50),
    age INT,
    salary INT
);

INSERT INTO employee (employee_id, employee_name, department, age, salary) VALUES 
(1, 'Ezhil', 'Marketing', 28, 50000), 
(2, 'Ram', 'Engineering', 32, 70000), 
(3, 'Ravi', 'HR', 29, 60000); 

SELECT * FROM employee;
<img width="423" alt="8" src="https://github.com/user-attachments/assets/42f21d8a-7ef0-4291-929d-20d5c2551d4a">

1. Aggregate Functions
These functions perform calculations on multiple values and return a single value. Common aggregate functions include:

COUNT: Returns the number of rows.
SUM: Returns the sum of a numeric column.
AVG: Returns the average value of a numeric column.
MAX: Returns the maximum value.
MIN: Returns the minimum value.

Example:
SELECT department, AVG(salary) AS average_salary
FROM employee
GROUP BY department;
<img width="424" alt="9" src="https://github.com/user-attachments/assets/9b048db3-72aa-406c-9009-d919a8b99d28">

2. String Functions
UPPER: Converts a string to uppercase.
LOWER: Converts a string to lowercase.
CONCAT: Concatenates two or more strings.
SUBSTRING: Extracts a substring from a string.

Example:
SELECT CONCAT(employee_name, ' - ', department) AS employee_info
FROM employee;
<img width="166" alt="10" src="https://github.com/user-attachments/assets/04d57dc7-8478-4df9-b4a2-dd658862e61c">


3. Mathematical Functions

ROUND: Rounds a number to a specified number of decimal places.
FLOOR: Returns the largest integer value that is less than or equal to a number.
CEIL: Returns the smallest integer value that is greater than or equal to a number.
Example:

sql
Copy code
SELECT employee_name, ROUND(salary * 1.1, 2) AS updated_salary
FROM employee;
<img width="204" alt="11" src="https://github.com/user-attachments/assets/d5bee205-e616-479f-966d-55bd99c7920c">

