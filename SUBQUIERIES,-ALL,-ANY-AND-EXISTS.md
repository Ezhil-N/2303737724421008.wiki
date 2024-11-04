CREATE TABLE product (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    category VARCHAR(50)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    product_id INT,
    amount DECIMAL(10, 2),
    FOREIGN KEY (product_id) REFERENCES product(id)
);

INSERT INTO product (id, name, category) VALUES 
(1, 'Laptop', 'Electronics'), 
(2, 'Smartphone', 'Electronics'), 
(3, 'Chair', 'Furniture');

INSERT INTO orders (order_id, product_id, amount) VALUES 
(1, 1, 500), 
(2, 1, 1500), 
(3, 2, 200), 
(4, 3, 800);

-- Using ALL:
SELECT name 
FROM product 
WHERE id > ALL (SELECT product_id FROM orders);

-- Using ANY:
SELECT name 
FROM product 
WHERE id < ANY (SELECT product_id FROM orders);

-- Using EXISTS:
SELECT name 
FROM product 
WHERE EXISTS (
    SELECT * FROM orders 
    WHERE product.id = orders.product_id 
    AND orders.amount > ALL (SELECT amount FROM orders)
);

SELECT * FROM product;
<img width="127" alt="20" src="https://github.com/user-attachments/assets/bef9b180-af37-4b56-8518-29b19e323677">
