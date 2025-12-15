# Food_delivry-sql-project

# 🍽️ Food Delivery Database Management System
A well-structured SQL-based Food Delivery Project that demonstrates real-world database design concepts such as normalization, parent-child relationships, foreign keys, joins, and workflows. This project is suitable for college submissions, viva, interviews, and GitHub portfolios.


# 🗂️ Key Objects (Tables) in the Project
1️⃣ customers

Stores customer information.
customer_id (primary key)
customer_name
phone
address
Role: identifies who places the order


2️⃣ restaurants

Stores restaurant details.
restaurant_id (primary key)
restaurant_name
location
Role: identifies food providers


4️⃣ orders

Stores order-level information.
order_id (primary key)
customer_id (foreign key)
order_date
total_amount
Role: records each order placed by customers

5️⃣ order_items
Stores item-level details inside each order.
order_item_id (primary key)
order_id (foreign key)
item_id (foreign key)
quantity
price
Role: manages multiple items per order (bridge table)



# 🔄 Workflow Steps (How the System Works)

1)restaurants are registered in the system

2)menu items are added for each restaurant

3)customers register with basic details

4)customer selects restaurant and menu items

5)order is created in the orders table

6)selected items are stored in order_items table

7)total bill amount is calculated and stored

8)order details can be viewed using joins




# ✅ Advantages of This Project

simple and clean database design
follows database normalization rules
avoids data redundancy
supports multiple orders per customer
supports multiple items per order
easy to scale and enhance
interview and viva friendly
realistic real-world use case




# ❌ Disadvantages of This Project

no payment tracking module
no delivery partner information
no order status tracking (pending, delivered)
no user authentication system
no real-time updates





# -- Step 1: Create database
create database 
      Food_delevery_project;



# -- Step 2: use database
 use Food_delevery_project;
        Database changed



# -- step 3: Create Table Customers
    create table customers (customer_id int primary key,customer_name varchar(50),phone varchar(15),address varchar(100));

# -- Step 4: Create Table restaurants
    create table restaurants (restaurant_id int primary key,restaurant_name varchar(50),location varchar(100));


# -- Step 5 Create Table menu_items
    create table menu_items (item_id int primary key,restaurant_id int,item_name varchar(50),price decimal(10,2),foreign key (restaurant_id) references restaurants(restaurant_id));

# -- Step 6: Create Table orders
    create table orders (order_id int primary key,customer_id int,restaurant_id int,order_date datetime,total_amount decimal(10,2),delivery_status varchar(20),foreign key (customer_id) references customers(customer_id),foreign key (restaurant_id) references restaurants(restaurant_id));



# -- Step 7: Create Table order_items
    create table order_items (order_item_id int primary key,order_id int,item_id int,quantity int,price decimal(10,2),foreign key (order_id) references orders(order_id),foreign key (item_id) references menu_items(item_id));


# -- Step 8: insert values into Customers Table

insert into customers values (101, 'arun', '9876543210', 'hsr layout'),
(102, 'sruthi', '9898989898', 'btm layout'),(103, 'mahesh', '9000011111', 'indiranagar'),
(104, 'divya', '9123456789', 'whitefield'),(105, 'kiran', '9988776655', 'bellandur'),
(106, 'suresh', '9090909090', 'kgf road'),(107, 'reshma', '7878787878', 'rajajinagar'),
(108, 'pradeep', '9098765432', 'hebbal'),(109, 'madhu', '9911223344', 'yelahanka'),
(110, 'raman', '9801234567', 'marathahalli'),(111, 'keerthi', '9512345678', 'ecity'),
(112, 'anil', '9900112233', 'kengeri'),(113, 'swathi', '9811112222', 'banashankari'),
(114, 'goutham', '9022334455', 'jayanagar'),(115, 'lavanya', '9666332211', 'rt nagar');

# -- Step 9: insert values into restaurants Table

insert into restaurants values(201, 'udupi cafe', 'hsr layout'),
(202, 'andhra spice', 'btm layout'),(203, 'biryani house', 'marathahalli'),
(204, 'mumbai tawa', 'whitefield'),(205, 'tamil tiffins', 'bellandur'),
(206, 'north feast', 'hebbal'),(207, 'kerala foods', 'indiranagar'),
(208, 'punjab da dhaba', 'yelahanka'),(209, 'momo world', 'ecity'),
(210, 'pizza mania', 'rajajinagar');


# -- Step 10: insert values into menu_items Table
insert into menu_items values(301, 201, 'masala dosa', 80),
(302, 201, 'idli vada', 60),(303, 202, 'andhra meals', 150),
(304, 202, 'chicken fry', 200),(305, 203, 'chicken biryani', 240),
(306, 203, 'veg biryani', 180),(307, 204, 'paneer tawa', 220),
(308, 204, 'mumbai pav bhaji', 140),(309, 205, 'mini meals', 120),
(310, 205, 'pongal vada', 90),(311, 206, 'veg thali', 160),
(312, 206, 'roti curry', 130),(313, 207, 'kerala parotta', 90),
(314, 207, 'beef fry', 250),(315, 208, 'punjab thali', 180),
(316, 208, 'lassi', 70),(317, 209, 'veg momos', 110),
(318, 209, 'chicken momos', 150),(319, 210, 'margherita pizza', 250),
(320, 210, 'paneer pizza', 300);



# -- Step 11: insert values into orders Table

insert into orders values
(401, 101, 201, '2025-01-01 10:30', 160, 'delivered'),
(402, 102, 203, '2025-01-01 11:10', 240, 'delivered'),
(403, 101, 201, '2025-01-02 09:00', 80, 'delivered'),
(404, 103, 202, '2025-01-02 13:50', 350, 'delivered'),
(405, 104, 204, '2025-01-03 18:30', 220, 'out_for_delivery'),
(406, 105, 203, '2025-01-03 20:10', 480, 'delivered'),
(407, 103, 202, '2025-01-04 12:45', 150, 'preparing'),
(408, 106, 205, '2025-01-04 08:40', 120, 'delivered'),
(409, 107, 209, '2025-01-05 19:30', 260, 'delivered'),
(410, 108, 210, '2025-01-05 20:00', 300, 'cancelled'),
(411, 109, 208, '2025-01-06 14:00', 180, 'delivered'),
(412, 110, 207, '2025-01-06 21:15', 340, 'delivered'),
(413, 111, 205, '2025-01-07 09:20', 210, 'delivered'),
(414, 101, 210, '2025-01-07 11:50', 550, 'delivered'),
(415, 112, 203, '2025-01-08 18:00', 240, 'preparing'),
(416, 113, 209, '2025-01-08 19:40', 150, 'out_for_delivery'),
(417, 114, 206, '2025-01-09 12:10', 160, 'delivered'),
(418, 115, 208, '2025-01-09 13:50', 250, 'delivered'),
(419, 111, 210, '2025-01-10 17:40', 300, 'delivered'),
(420, 105, 203, '2025-01-10 20:30', 420, 'delivered');


# -- Step 12: insert values into order_items Table

insert into order_items values(501, 401, 301, 2, 160),
(502, 402, 305, 1, 240),(503, 403, 301, 1, 80),
(504, 404, 303, 1, 150),(505, 404, 304, 1, 200),
(506, 405, 307, 1, 220),(507, 406, 305, 2, 480),
(508, 407, 303, 1, 150),(509, 408, 309, 1, 120),
(510, 409, 317, 2, 220),(511, 409, 318, 1, 150),
(512, 410, 319, 1, 250),(513, 411, 315, 1, 180),
(514, 412, 313, 2, 180),(515, 412, 314, 1, 250),
(516, 413, 309, 1, 120),(517, 413, 310, 1, 90),
(518, 414, 319, 1, 250),(519, 414, 320, 1, 300),
(520, 415, 305, 1, 240);





# -- Step 13: Queries and outputs


# 1. Find orders placed by customer 101.
    mysql> select * from orders where customer_id = 101;


# 2. Show all delivered orders.
    mysql> select * from orders where delivery_status='delivered';


# 3. Count total customers.
    mysql> select count(*) as total_customers from customers;


# 4. List restaurants located in ‘btm layout’.
    mysql> select * from restaurants where location = 'btm layout';


# 5. Find menu items priced above 200.
    mysql> select * from menu_items where price > 200;


# 6. Get order details with customer names.
    mysql> select o.order_id,c.customer_name,o.total_amount from orders o join customers c on o.customer_id=c.customer_id;


# 7. List all orders with restaurant names.
    mysql> select r.restaurant_name,o.order_id,o.order_date,o.total_amount from restaurants r join orders o on r.restaurant_id=o.restaurant_id ;


# 8. Show each order with items purchased.
    mysql> select o.order_id,m.item_name,oi.quantity from orders o join order_items oi on o.order_id=oi.order_id join menu_items m on m.item_id=oi.item_id;


# 9. Find total items ordered in order 401.
    mysql> select sum(quantity) as total_items from order_items where order_id=401;


# 10. Show full customer order history (name + item).
    mysql> select c.customer_name,m.item_name,oi.quantity,o.order_date from customers c join orders o on c.customer_id=o.customer_id join order_items oi on oi.order_id=o.order_idjoin menu_items m on m.item_id=oi.item_id;


# 11. Count orders of each customer.
     mysql> select customer_id,count(*) from orders group by customer_id;


# 12. Show restaurants offering items above 250.
    mysql> select r.restaurant_name,m.item_name,m.price from restaurants r join menu_items m on r.restaurant_id=m.restaurant_id where m.price>250;


# 13. Show total revenue generated by each item.
    mysql> select m.item_name, sum(oi.price) as revenue from order_items oi join menu_items m on m.item_id = oi.item_id group by m.item_name;


# 14. Show order count per delivery status.
    mysql> select delivery_status, count(*) as total from orders group by delivery_status;


# 15. Restaurant that earned the highest revenue.
    mysql> select r.restaurant_name, sum(o.total_amount) as revenue from orders o join restaurants r on o.restaurant_id = r.restaurant_id group by r.restaurant_id order by revenue desc;



 # 🧾 Conclusion

The Food Delivery Database Management System successfully demonstrates how a real-world food delivery platform can be modeled using a relational database. By dividing the system into well-structured tables such as customers, restaurants, menu_items, orders, and order_items, the project ensures proper data organization, reduced redundancy, and strong data integrity through primary and foreign keys.










