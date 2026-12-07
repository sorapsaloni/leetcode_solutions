# Product & Order Management System

A RESTful backend application built with **Java, Spring Boot, Spring
Data JPA, Hibernate, and PostgreSQL/MySQL**. It supports user
management, product management, shopping carts, and order placement with
inventory validation.

## Features

-   **User management:** User registration and retrieval, with `USER`
    and `ADMIN` role values.
-   **Product management:** Create, retrieve, update, and delete
    products; enable or disable products.
-   **Cart management:** Create a cart on first use, add multiple
    products, update quantities, remove items, and calculate subtotals
    and totals.
-   **Order placement:** Place an order using the items in a user's
    cart.
-   **Stock validation:** Check product availability and stock before
    order placement.
-   **Inventory management:** Reduce product inventory and clear the
    cart after a successful order.
-   **Transactions:** Use transactional order placement.
-   **DTOs:** Handle requests and responses using Data Transfer Objects.
-   **Validation and exception handling:** Use request validation and
    centralized exception handling.

## Technology Stack

-   Java
-   Spring Boot
-   Spring Data JPA and Hibernate
-   PostgreSQL or MySQL
-   Maven
-   ModelMapper
-   Lombok
-   Jakarta Bean Validation
-   Postman

## Project Structure

``` text
src/main/java/com/jforce/task/Product/_And/_Order_Management_System/
├── config/
├── controller/
├── dtos/
│   ├── request/
│   └── response/
├── entity/
├── exception/
├── repository/
└── service/
```

## Database Schema

The project uses six main tables:

  -----------------------------------------------------------------------
  Table                               Purpose
  ----------------------------------- -----------------------------------
  `users`                             Stores user details and role

  `products`                          Stores product name, price,
                                      quantity, and enabled status

  `cart`                              Stores a user's cart

  `cart_items`                        Stores products and quantities in a
                                      cart

  `orders`                            Stores order date, total amount,
                                      and user

  `order_items`                       Stores products, quantities, and
                                      price snapshots for an order
  -----------------------------------------------------------------------

## Setup

### Prerequisites

-   JDK compatible with the Spring Boot version used by the project
-   Maven
-   PostgreSQL or MySQL
-   Postman (recommended)

### 1. Clone the repository

``` bash
git clone https://github.com/sorapsaloni/Product_And_Order_Management_System.git
```

Open the cloned project in Eclipse, IntelliJ IDEA, or another Java IDE.

### 2. Create the database

Create a database named:

``` text
product_order_management_sys_db
```

### 3. Configure the database connection

Open `src/main/resources/application.properties`.

Example PostgreSQL configuration:

``` properties
spring.datasource.url=jdbc:postgresql://localhost:5432/product_order_management_sys_db
spring.datasource.username=postgres
spring.datasource.password=root

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

server.port=8080
```

Update the database name, username, and password to match your local
setup. Do not commit real passwords or other secrets to GitHub. For
MySQL, use the appropriate MySQL JDBC URL and driver dependency.

### 4. Build and run

From the project directory, run:

``` bash
mvn clean install
mvn spring-boot:run
```

Alternatively, run the main Spring Boot application class from your IDE.

The default base URL is:

``` text
http://localhost:8080
```

## API Endpoints

All endpoints below use `http://localhost:8080` as the base URL.

### Users

  Method   Endpoint            Description
  -------- ------------------- ------------------
  POST     `/api/users`        Create a user
  GET      `/api/users`        Get all users
  GET      `/api/users/{id}`   Get a user by ID

Example create-user request:

``` http
POST /api/users
Content-Type: application/json
```

``` json
{
  "fullName": "Test User",
  "email": "test@example.com",
  "password": "password123",
  "role": "USER"
}
```

The current development DTO accepts a role value for testing. Use
`ADMIN` to create an administrator test record in the current setup.

### Products

  Method   Endpoint               Description
  -------- ---------------------- ---------------------
  POST     `/api/products`        Create a product
  GET      `/api/products`        Get all products
  GET      `/api/products/{id}`   Get a product by ID
  PUT      `/api/products/{id}`   Update a product
  DELETE   `/api/products/{id}`   Delete a product

Example create-product request:

``` http
POST /api/products
Content-Type: application/json
```

``` json
{
  "name": "Wireless Mouse",
  "price": 870.00,
  "quantity": 20,
  "enabled": true
}
```

Example update-product request:

``` http
PUT /api/products/1
Content-Type: application/json
```

``` json
{
  "name": "Wireless Mouse",
  "price": 900.00,
  "quantity": 25,
  "enabled": true
}
```

### Cart

  -------------------------------------------------------------------------------------
  Method                  Endpoint                              Description
  ----------------------- ------------------------------------- -----------------------
  POST                    `/api/cart/{userId}/items`            Add a product to the
                                                                user's cart

  GET                     `/api/cart/{userId}`                  Get the user's cart

  PUT                     `/api/cart/{userId}/items/{itemId}`   Update a cart item's
                                                                quantity

  DELETE                  `/api/cart/{userId}/items/{itemId}`   Remove a cart item
  -------------------------------------------------------------------------------------

Example add-to-cart request:

``` http
POST /api/cart/1/items
Content-Type: application/json
```

``` json
{
  "productId": 1,
  "quantity": 2
}
```

Example update-cart-item request:

``` http
PUT /api/cart/1/items/1
Content-Type: application/json
```

``` json
{
  "productId": 1,
  "quantity": 3
}
```

The `itemId` in the URL is the cart item's ID, not the product ID.

### Orders

  Method   Endpoint                 Description
  -------- ------------------------ --------------------------------------
  POST     `/api/orders/{userId}`   Place an order using the user's cart

Example place-order request:

``` http
POST /api/orders/1
```

No request body is required. The application uses the items already
stored in the user's cart.

## Business Rules

-   Disabled products cannot be added to a cart.
-   An order cannot be placed when the cart is empty.
-   Product stock is checked before order creation.
-   An order fails if the requested quantity exceeds available stock.
-   Inventory is reduced as part of successful order placement.
-   Order placement is transactional.
-   The cart is cleared after successful order placement.
-   Order items retain the product price at the time of purchase.

## Validation and Exception Handling

-   Request DTOs use Jakarta validation annotations.
-   Custom exceptions handle missing users, products, carts, and
    insufficient stock.
-   `@RestControllerAdvice` provides centralized exception handling.

## Suggested Postman Testing Sequence

1.  Create a user.
2.  Create a product.
3.  Retrieve and update the product.
4.  Add one or more products to the user's cart.
5.  Retrieve the cart and verify subtotals and total amount.
6.  Place an order.
7.  Verify that product inventory has decreased.
8.  Verify that the cart has been cleared.
9.  Test disabled-product and insufficient-stock scenarios.

## Security Status

The core APIs have been tested with Spring Security disabled during
development. Role-based authorization (restricting product-management
operations to `ADMIN` and cart/order operations to `USER`) still needs
to be implemented and tested before the application can be considered
secured or production-ready.

## Author

-   GitHub: [sorapsaloni](https://github.com/sorapsaloni)
