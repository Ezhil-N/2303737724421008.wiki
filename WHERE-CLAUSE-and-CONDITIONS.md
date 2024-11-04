CREATE TABLE product (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    category VARCHAR(50),
    price DECIMAL(10, 2),
    stock_quantity INT
);

INSERT INTO product (id, name, category, price, stock_quantity) VALUES 
(1, 'Laptop', 'Electronics', 1200.00, 50), 
(2, 'Smartphone', 'Electronics', 800.00, 100), 
(3, 'Chair', 'Furniture', 150.00, 200), 
(4, 'Desk', 'Furniture', 300.00, 75), 
(5, 'Headphones', 'Accessories', 100.00, 150);

SELECT * FROM product;
<img width="358" alt="23" src="https://github.com/user-attachments/assets/1d5659bf-ac76-44e5-8940-efa67b2ff8eb">



AND
SELECT * FROM product
WHERE category = 'Electronics' AND price < 1000;
<img width="355" alt="25" src="https://github.com/user-attachments/assets/4a3ea79d-ba6d-4932-a305-599393b9394d">


WHERE
SELECT * FROM product WHERE price > 500;
<img width="356" alt="24" src="https://github.com/user-attachments/assets/d7201b8a-a62e-427b-993e-99eed099512d">


OR
SELECT * FROM product
WHERE category = 'Furniture' OR (price < 200 AND stock_quantity > 20);
<img width="350" alt="26" src="https://github.com/user-attachments/assets/52ee4ec5-dff2-4451-a762-f902d7e76450">

IN
SELECT * FROM product
WHERE category IN ('Electronics', 'Furniture');
<img width="353" alt="27" src="https://github.com/user-attachments/assets/3046dc08-02c6-4451-b111-9ac2015a9909">



UPDATE
UPDATE product
SET price = 1100.00
WHERE id = 1;
<img width="348" alt="28" src="https://github.com/user-attachments/assets/ede6804d-138c-4c8a-81f0-2beed9bd1de4">

