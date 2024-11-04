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
(3, 'Ravi', 'HR', 29, 60000);  -- Added the closing parenthesis here

SELECT * FROM employee;
<img width="423" alt="8" src="https://github.com/user-attachments/assets/42f21d8a-7ef0-4291-929d-20d5c2551d4a">
