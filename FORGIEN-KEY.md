CREATE TABLE student (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(50) NOT NULL,
    enrollment_date DATE,
    graduation_date DATE
);

CREATE TABLE department (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(30) NOT NULL,
    head_of_department VARCHAR(30) DEFAULT 'unassigned',
    student_id INT,
    FOREIGN KEY (student_id) REFERENCES student(student_id)
);

INSERT INTO student (student_id, student_name, enrollment_date, graduation_date) VALUES 
(1, 'Ezhil', '2023-09-01', '2027-06-30'), 
(2, 'sai', '2023-09-01', '2027-06-30');

INSERT INTO department (dept_id, dept_name, head_of_department, student_id) VALUES 
(1, 'Computer Science', 'Dr. ram', 1), 
(2, 'Business Administration', 'Dr. amal', 2);

SELECT * FROM student;

SELECT * FROM department;
<img width="410" alt="6" src="https://github.com/user-attachments/assets/725acb22-1503-4a63-ab09-0c74ea7a6f38">
<img width="410" alt="7" src="https://github.com/user-attachments/assets/c18ba107-dc6b-4f10-a7ca-b4407a8bc096">
