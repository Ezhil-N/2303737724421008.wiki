CREATE TABLE product (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    category VARCHAR(50),
    status VARCHAR(10)
);

INSERT INTO product (id, name, category, status) VALUES 
(1, 'Laptop', 'Electronics', 'active'), 
(2, 'Chair', 'Furniture', 'inactive'), 
(3, 'Smartphone', 'Electronics', 'active');

SELECT * FROM product;
<img width="271" alt="21" src="https://github.com/user-attachments/assets/b939d240-ddd9-42b6-8722-f5e2ecaad62c">

VIEW
CREATE TABLE product (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    category VARCHAR(50),
    status VARCHAR(10)
);

INSERT INTO product (id, name, category, status) VALUES 
(1, 'Laptop', 'Electronics', 'active'), 
(2, 'Chair', 'Furniture', 'inactive'), 
(3, 'Smartphone', 'Electronics', 'active');

CREATE VIEW active_products AS
SELECT id, name, category
FROM product
WHERE status = 'active';

SELECT * FROM active_products;


<img width="226" alt="22" src="https://github.com/user-attachments/assets/1a25ced4-37cd-4b36-8f91-7fc7f056d6c5">



