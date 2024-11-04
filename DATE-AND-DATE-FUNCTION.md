CREATE TABLE CustomerDetails (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    contact_number VARCHAR(15),
    email VARCHAR(100),
    registration_date DATE DEFAULT CURRENT_DATE
);

INSERT INTO CustomerDetails (customer_id, customer_name, contact_number, email) VALUES 
(1, 'Ezhil', '1234567890', 'ezhil@example.com'),  
(2, 'Guru', '2345678901', 'guru@example.com'); 

SELECT * FROM CustomerDetails;
<img width="446" alt="3" src="https://github.com/user-attachments/assets/f1fd01e1-335d-4b24-b593-ed8906849645">
