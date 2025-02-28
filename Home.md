# Order and Inventory Service Logs - System Flow

This page explains the log outputs and the interaction between Order Service and Inventory Service, ensuring seamless order processing and inventory validation.

## Order Creation Flow

### Step 1: Sending a Request to Create an Order
A new order is created by sending a POST request to the /api/v1/orders endpoint.

Request Payload: 

![payload-createOrder](https://github.com/user-attachments/assets/ae65e426-1bd3-4965-8996-b2bd6b6876bb)

### Step 2: Order Event Produced by Order Service

Once the order is created, Order Service produces an order-event to Kafka.

Log Output:

![log-sucess-createOrder](https://github.com/user-attachments/assets/6e9d0258-0469-4881-921b-eb71456515ad)

 Kafka Producer initializes and sends the event successfully.

## Inventory Validation Flow

### Step 3: Order Event Consumed by Inventory Service

The Inventory Service consumes the order-event from Kafka and begins stock validation.

Received Order Object:

![object-received-createOrder](https://github.com/user-attachments/assets/dad07cb1-edcb-4914-8db6-35dc57ade0e2)

Inventory Service logs the order data before proceeding with stock validation.

### Step 4: Checking Inventory Stock

Inventory Service queries the PostgreSQL database to check if enough stock is available.

Log Output:

![checking-stock](https://github.com/user-attachments/assets/4b850659-91ca-4af1-94e5-e282036f497f)


SQL queries are executed to check stock availability for the requested product(s).

### Step 5: Inventory Update & Confirmation

If stock is available, Inventory Service updates the inventory and sends a confirmation event.

Log Output inventory-service-v1:

![inventory-updated](https://github.com/user-attachments/assets/efcb4c68-c736-4c28-a9f9-d3f90cd7a06a)

Log Output order-service-v1:

![order-confirmed](https://github.com/user-attachments/assets/0586d085-b4e7-449d-9498-8817a947e03a)

The system confirms that the stock has been updated.

Order Confirmation and Database Update

### Step 6: Order Status Update in Database

Once the inventory update is complete, Order Service updates the order status in the PostgreSQL database.

Before Processing - Order in PENDING Status:

![order-saved-db](https://github.com/user-attachments/assets/0e169277-9c8a-48cf-9912-65bc9096f13e)

After Processing - Order in CONFIRMED Status:

![order-updated](https://github.com/user-attachments/assets/e4cffef4-c356-4f9e-9aa8-3add38bb5a7e)

The order status is updated to CONFIRMED, completing the process.

## Final Summary of the Flow

### 1 - Order Service receives a request and creates an order.

### 2 - The order is sent as an event to Kafka.

### 3 - Inventory Service consumes the event and checks stock availability.

### 4 - If stock is available:
- Inventory is updated.
- A confirmation message is sent back.
- Order status is updated to CONFIRMED.

### 5 - If stock is insufficient:
- The order is marked CANCELLED.

This ensures event-driven communication between the services, maintaining a robust and scalable order management system.



# API Endpoints Documentation - Inventory Service & Order Service

This document describes the REST API endpoints for both Inventory Service and Order Service, including their request payloads, responses, and expected behavior.

## Inventory Service Endpoints

The Inventory Service manages product stock and availability.

### Create a Product

Endpoint:

`POST /api/v1/products
`

Request Body:

`
{
  "name": "Laptop",
  "description": "High-end gaming laptop",
  "price": 2500.00,
  "quantity": 10
}
`

Response:

![image](https://github.com/user-attachments/assets/6f568add-2bb8-42dd-aee3-e8a8fffda94d)

* Creates a new product in the inventory.

### List All Products

Endpoint:

`GET /api/v1/products`

Response: 

![image](https://github.com/user-attachments/assets/92e83720-8733-43d2-9817-c740a698ff8d)

* Retrieves a list of all available products.

### Get Product by ID

Endpoint:

`GET /api/v1/products/{productId}`

Response: 

![image](https://github.com/user-attachments/assets/07e017ca-17cd-4008-b156-4167935d2801)

* Fetches details of a specific product based on its ID.

### Update a Product

Endpoint:

`PUT /api/v1/products/{productId}`

Request Body:

`
{
    "name": "Monitor LG UltraWide 29\"",
    "description": "Monitor LED Full HD 21:9, ideal para produtividade e jogos",
    "price": 2499.99,
    "quantity": 40
}
`

Response:

![image](https://github.com/user-attachments/assets/d8d98f94-40f5-4dde-aae9-699aa885c0bd)

* Updating product price and amount.

### Delete a Product

Endpoint:

`DELETE /api/v1/products/{productId}`

Response: 

![image](https://github.com/user-attachments/assets/685ebb81-7c1d-4909-9004-1ba5e7938071)

![image](https://github.com/user-attachments/assets/5dae36de-290a-4fb3-8098-6fc44299b989)


* Removes a product from the inventory.


## Order Service Endpoints

The Order Service is responsible for managing customer orders.

### Create an Order

Endpoint:

`POST /api/v1/orders`

Request Body:

`{
  "customerId": "1",
  "items": [
    {
      "productId": "ce966d82-9a5c-41f2-aed2-8d75eac2d883",
      "quantity": 2
    },
    {
      "productId": "2d57d99d-4690-43a8-8b12-ccd9ea7ff982",
      "quantity": 1
    }
  ]
}
`


![image](https://github.com/user-attachments/assets/d37df6b1-3696-4d0c-ace8-d20c08723c76)


Response:


![image](https://github.com/user-attachments/assets/64d71a4b-4013-431b-84f2-fd6969dc4150)


* Creates a new order, which will be validated by the Inventory Service.

### Update an Order

Endpoint: 

`PUT /api/v1/orders/{orderId}`

Request Body:

`
{
  "customerId": "1",
  "status": "CONFIRMED",
  "items": [
    {
      "productId": "ce966d82-9a5c-41f2-aed2-8d75eac2d883",
      "quantity": 2
    }
  ]
}
`


![image](https://github.com/user-attachments/assets/94ab7a96-5ea6-4666-9100-ac28605a9c2a)


Response:


![image](https://github.com/user-attachments/assets/7afd472a-d316-4499-b87f-bf26e0a8d898)


* Updating item quantity and order status.


### Get Order by ID

Endpoint: 


`GET /api/v1/orders/{orderId}`


Response: 

![image](https://github.com/user-attachments/assets/eace70d0-66f1-4320-be10-b9766e59c696)


*Retrieves details of a specific order.


###  Get All Orders

Endpoint:

`GET /api/v1/orders`

Response:

![image](https://github.com/user-attachments/assets/eaf0ccbf-56e1-4e8f-a2c8-315d5fb7d4d6)

* Retrieves all orders in the system.


### Delete an Order by ID

Endpoint:

`DELETE /api/v1/orders/{orderId}`

Response: 

![image](https://github.com/user-attachments/assets/6d67cdc8-9c8e-4e32-b62c-253f58a7278c)


![image](https://github.com/user-attachments/assets/b7e34e99-449c-488a-8568-299f89b72b16)


* Removes an order from the system.

# Swagger API Documentation to the Microservices

## Overview

Swagger is integrated into the Order Service and Inventory Service to provide interactive API documentation. It allows developers and stakeholders to visualize, test, and understand the endpoints exposed by each microservice.

### How to Access Swagger Documentation

Once the microservices are running, Swagger UI can be accessed at:

- Order Service: http://localhost:8080/swagger-ui.html

- Inventory Service: http://localhost:8081/swagger-ui.html

# Unit Testing in the Project

## Overview

This project incorporates unit testing to ensure the reliability, correctness, and robustness of the Order Service and Inventory Service. The tests validate core business logic, simulate various scenarios, and verify expected behaviors without external dependencies.

inventory-service-v1

![image](https://github.com/user-attachments/assets/f9aee7df-7f04-44ba-8336-d32bc4ad42f1)

order-service-v1

![image](https://github.com/user-attachments/assets/13bb45d2-06d3-46b6-858c-8fb9034819aa)