# book-store
Abstract : 
This document describes the structure and functionality of a database designed for an e-commerce system. The database includes several key tables: Users, Products, Cart, Orders, and Messages, each serving a distinct function in the system. The Users table manages user information, including both customer and admin accounts. The Products table stores details about the products available for purchase, while the Cart table tracks items selected by users for potential purchase. The Orders table records the details of confirmed purchases, including payment status and shipping information. Finally, the Messages table facilitates communication between customers and the platform, allowing users to send inquiries or feedback. This database structure supports key e-commerce operations such as user management, product catalog management, order processing, and customer support.
________________________________________

Introduction :

the modern digital marketplace, efficient data management is crucial to ensure seamless interaction between the system and its users. This database schema has been developed to support an e-commerce platform where users can browse products, add items to a shopping cart, place orders, and communicate with customer support.
The Users table serves as the foundation for user management, distinguishing between admin users who have elevated privileges and regular customers who interact with the platform to make purchases. The Products table allows admins to manage the inventory of products available for sale, detailing each product's name, price, and associated image.
The Cart table enables customers to select products and manage quantities before placing an order. Once an order is confirmed, the Orders table records the transaction, storing critical details such as the shipping address, payment method, and total cost of the order. Lastly, the Messages table provides a means for customers to send feedback or inquiries to the platform, ensuring that users can interact with support when necessary.
This e-commerce database schema is designed to support essential functionality for both customers and administrators, enabling a smooth and efficient shopping experience. The system ensures secure user authentication, tracks product selection and orders, and facilitates communication between users and the platform.

Requirements :
1.	User Management:
1.	Users can register an account (name, email, password, user type).
2.	Users can log in and authenticate using email and password.
3.	Admin users can manage the system, including approving orders, managing products, etc.
4.	Users can update their profile (e.g., name, email).

2.	Product Management:
1.	The system must allow an admin to add, edit, and remove products (name, price, image).
2.	Products can be viewed by users in the catalog.
3.	Each product should have a unique ID, name, price, and image



3.	Cart Management:
1.	Users can add products to their cart, specifying the quantity of each product.
2.	The cart will store information like product name, price, quantity, and image.
3.	The cart should display the total price and quantity for the products.
4.	Users should be able to update the quantity of items or remove items from their cart.

4.	Order Management:
1.	Users can place an order, specifying their name, number, email, address, payment method (e.g., cash on delivery).
2.	Admins can view orders, including user information, total price, and payment status.
3.	Admins can update the order status (e.g., confirm, pending, shipped).
4.	The order should contain a list of all the products in the order with their quantities.
5.	Users can track the status of their orders.

5.	Message System:
1.	Users can send inquiries to the system, providing their name, email, number, and message.
2.	Admins should be able to read and respond to these messages.

6.	Security:
1.	Passwords should be stored in a secure manner (e.g., hashed with bcrypt or a similar method).
2.	Sensitive data such as email and address should be properly secured.

7.	Payment Integration:
1.	Implement payment status for each order (pending, completed, failed).
2.	Integrate a payment gateway (if required, like PayPal, Stripe, or Cash on Delivery).


8.	Admin Features:
1.	Admins should have access to all users, orders, products, and messages.
2.	Admins can add, delete, or modify products.
3.	Admins can view and update order statuses.

9.	User Features:
1.	Users can view products, add them to their cart, and place an order.
2.	Users can view their order history.
3.	Users can send messages or queries to the admin.

10.	Notifications:
1.	Email notifications for users when their order status changes.
2.	Notification for users when their messages receive responses.

11.	Additional Features:
1.	Product search and filtering (by category, price, etc.).
2.	Pagination for product lists and order history.
3.	Order history view for users, showing past orders and their status.
________________________________________




Tools :

1_ web course with Dr. Sufyan Samara.
2_ Phpstorm.
3_ XAMPP control panel.
4_ Stack overflow.
5_ Bookstrop.
6_Online tutorial.

Reference :

1_  https://www.w3schools.com/
2_https://harmash.com/tutorials/html/overview

