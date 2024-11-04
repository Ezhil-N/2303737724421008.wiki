CREATE TABLE Departments ( DeptID INT PRIMARY KEY, DeptName VARCHAR(50) );

CREATE TABLE Students ( StudentID INT PRIMARY KEY, Name VARCHAR(50), DeptID INT, FOREIGN KEY (DeptID) REFERENCES Departments(DeptID) );

INSERT INTO Departments (DeptID, DeptName) VALUES 
(1, 'cse'), 
(2, 'it'), 
(3, 'csbs');

INSERT INTO Students (StudentID, Name, DeptID) VALUES 
(1, 'ezhil', 1), 
(2, 'amal', 2), 
(3, 'hari', NULL), 
(4, 'mani', 3);

SELECT * FROM Students; 
SELECT * FROM Departments;
<img width="178" alt="15" src="https://github.com/user-attachments/assets/07c71406-12b8-4cf7-be24-c75873b08e4b">





INNER JOIN


CREATE TABLE Departments ( DeptID INT PRIMARY KEY, DeptName VARCHAR(50) );

CREATE TABLE Students ( StudentID INT PRIMARY KEY, Name VARCHAR(50), DeptID INT, FOREIGN KEY (DeptID) REFERENCES Departments(DeptID) );

INSERT INTO Departments (DeptID, DeptName) VALUES 
(1, 'cse'), 
(2, 'it'), 
(3, 'csbs');

INSERT INTO Students (StudentID, Name, DeptID) VALUES 
(1, 'ezhil', 1), 
(2, 'amal', 2), 
(3, 'hari', NULL), 
(4, 'mani', 3);

SELECT 
    Students.StudentID, 
    Students.Name AS StudentName, 
    Departments.DeptName AS DepartmentName
FROM 
    Students
INNER JOIN 
    Departments ON Students.DeptID = Departments.DeptID;
<img width="269" alt="16" src="https://github.com/user-attachments/assets/36de17a4-3a66-4591-a310-16a04aa1f31f">





LEFT JOIN

CREATE TABLE Departments ( DeptID INT PRIMARY KEY, DeptName VARCHAR(50) );

CREATE TABLE Students ( StudentID INT PRIMARY KEY, Name VARCHAR(50), DeptID INT, FOREIGN KEY (DeptID) REFERENCES Departments(DeptID) );

INSERT INTO Departments (DeptID, DeptName) VALUES 
(1, 'cse'), 
(2, 'it'), 
(3, 'csbs');

INSERT INTO Students (StudentID, Name, DeptID) VALUES 
(1, 'ezhil', 1), 
(2, 'amal', 2), 
(3, 'hari', NULL), 
(4, 'mani', 3);

SELECT 
    Students.StudentID, 
    Students.Name AS StudentName, 
    Departments.DeptName AS DepartmentName
FROM 
    Students
LEFT JOIN 
    Departments ON Students.DeptID = Departments.DeptID;
<img width="261" alt="17" src="https://github.com/user-attachments/assets/def7d488-d75e-4149-bcbd-491bc6623e33">




RIGHT JOIN
CREATE TABLE Departments ( DeptID INT PRIMARY KEY, DeptName VARCHAR(50) );

CREATE TABLE Students ( StudentID INT PRIMARY KEY, Name VARCHAR(50), DeptID INT, FOREIGN KEY (DeptID) REFERENCES Departments(DeptID) );

INSERT INTO Departments (DeptID, DeptName) VALUES 
(1, 'cse'), 
(2, 'it'), 
(3, 'csbs');

INSERT INTO Students (StudentID, Name, DeptID) VALUES 
(1, 'ezhil', 1), 
(2, 'amal', 2), 
(3, 'hari', NULL), 
(4, 'mani', 3);

SELECT 
    Students.StudentID, 
    Students.Name AS StudentName, 
    Departments.DeptName AS DepartmentName
FROM 
    Students
RIGHT JOIN 
    Departments ON Students.DeptID = Departments.DeptID;
<img width="268" alt="18" src="https://github.com/user-attachments/assets/eb2327b6-530b-4742-88ac-eeb2f571b1a0">

