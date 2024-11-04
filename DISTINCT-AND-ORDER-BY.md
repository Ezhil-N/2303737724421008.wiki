CREATE TABLE students ( student_id INT PRIMARY KEY, student_name VARCHAR(50) );

INSERT INTO students (student_id, student_name) VALUES 
(1, 'ezhil'), 
(2, 'ram'), 
(3, 'amal'), 
(4, 'guru');

SELECT * FROM students;
<img width="296" alt="5" src="https://github.com/user-attachments/assets/9e883487-b356-4f23-bf2d-3e82f9be7282">




DISTINCT
SELECT DISTINCT student_name FROM students;
<img width="116" alt="rdtfgh" src="https://github.com/user-attachments/assets/c5da7ad0-8d8b-4897-87ac-ec7a2ef83d29">



ORDER BY
SELECT DISTINCT student_name
FROM students
ORDER BY student_name ASC;
<img width="107" alt="29" src="https://github.com/user-attachments/assets/1438095b-148f-42e3-9fb6-65d9075b0c9f">
