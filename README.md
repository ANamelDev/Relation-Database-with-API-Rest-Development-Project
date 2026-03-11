E-Commerce API Project

Overview

This project is a simple RESTful API built with Flask that simulates a basic e-commerce system. The API manages users, products, and orders while demonstrating how relational databases work with Python using SQLAlchemy.

The goal of the project is to practice building a backend API that connects to a MySQL database, defines relationships between tables, and allows data to be created, retrieved, updated, and deleted through HTTP requests.

Technologies Used

Python
Flask
Flask-SQLAlchemy
Flask-Marshmallow
MySQL
Postman (for testing)
python-dotenv (for environment variables)

Database Structure

The API uses three main database tables.

Users
Stores customer information including name, address, and email.

Products
Stores product information such as product name and price.

Orders
Represents a purchase made by a user.

Relationships

One-to-Many
A single user can place multiple orders.

Many-to-Many
Orders can contain multiple products, and products can appear in multiple orders. This is handled using an association table that links orders and products.

Features

Create, retrieve, update, and delete users
Create, retrieve, update, and delete products
Create orders for users
Add products to orders
Remove products from orders
View all orders for a specific user
View all products in a specific order

Environment Variables

For security reasons, the database password is not stored directly in the source code. Instead, the project uses a .env file to store database credentials locally.

Create a file named .env in the project root and add the following variables:

DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=ecommerce_api
DB_HOST=localhost

These variables are loaded by the application using python-dotenv.

The .env file is excluded from version control using .gitignore so sensitive information is not uploaded to GitHub.

Running the Application

1. Install required packages.

pip install Flask Flask-SQLAlchemy Flask-Marshmallow marshmallow-sqlalchemy mysql-connector-python python-dotenv

2. Create the MySQL database.

CREATE DATABASE ecommerce_api;

3. Add your database credentials to the .env file.

4. Run the Flask server.

python app.py

5. Use Postman to test the API endpoints.

Testing

Postman was used to test all API endpoints. A Postman collection containing the requests for users, products, and orders is included in the project for easier testing.

Learning Goals

Understand how Flask APIs interact with relational databases
Practice designing database models with relationships
Use SQLAlchemy as an ORM to manage database tables
Serialize data using Marshmallow
Build and test RESTful API endpoints
