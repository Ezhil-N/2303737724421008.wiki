CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100),
    age INT,
    major VARCHAR(100),
    enrollment_date DATE
);

INSERT INTO Students (student_id, student_name, age, major, enrollment_date) VALUES 
(1, 'ezhil', 20, 'Computer Science', '2022-08-15'), 
(2, 'amal', 22, 'Mathematics', '2021-09-01');

SELECT * FROM Students;
<img width="437" alt="12" src="https://github.com/user-attachments/assets/fbce6ba9-b014-4665-98f5-a3fa66d0a9d5">



GROUP BY

CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100),
    age INT,
    major VARCHAR(100),
    enrollment_date DATE
);

INSERT INTO Students (student_id, student_name, age, major, enrollment_date) VALUES 
(1, 'Ezhil', 20, 'Computer Science', '2022-08-15'), 
(2, 'Amal', 22, 'Mathematics', '2021-09-01'); 
SELECT major, COUNT(*) AS total_students
FROM Students
GROUP BY major;
<img width="444" alt="13" src="https://github.com/user-attachments/assets/8b303db6-cd21-4a64-bb6c-8940c1ffecd0">



HAVING

CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100),
    age INT,
    major VARCHAR(100),
    enrollment_date DATE
);

INSERT INTO Students (student_id, student_name, age, major, enrollment_date) VALUES 
(1, 'Ezhil', 20, 'Computer Science', '2022-08-15'), 
(2, 'Amal', 22, 'Mathematics', '2021-09-01'), 
(3, 'Ravi', 21, 'Computer Science', '2022-09-20'); 
SELECT major, COUNT(*) AS total_students
FROM Students
GROUP BY major
HAVING COUNT(*) > 1; 
<img width="443" alt="14" src="https://github.com/user-attachments/assets/f832a29c-f136-4115-a125-c16a41467420">
