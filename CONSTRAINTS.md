CREATE TABLE em (
    emp_id INT PRIMARY KEY,
    ename VARCHAR(50) NOT NULL,
    job_desc VARCHAR(50) DEFAULT 'unassigned',
    salary INT,
    pan VARCHAR(50) UNIQUE
);
INSERT INTO em (emp_id, ename, job_desc, salary, pan) VALUES
(1, 'Anand', 'Manager', 120000, 'RFFYFA63G'), 
(2, 'Bala', 'Developer', 150000, 'FGHIJ5678K'), 
(3, 'Ezhil', 'unassigned', 15000, 'RFYVUA65F');
SELECT * FROM em;
<img width="443" alt="1" src="https://github.com/user-attachments/assets/a1a2a8ec-a397-4f31-a09d-1bd7ec3722ec">