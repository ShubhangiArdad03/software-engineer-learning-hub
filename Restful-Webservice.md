# RESTFUL WEBSERVICE

### 1) What is Resful webservice?

1. A RESTful Web Service is a web service that follows REST architectural principles.
2. REST stands for Representational State Transfer.
3. It enables communication between client and server using HTTP methods.
4. They use resource-based URLs and exchange data in JSON format.
5. REST is stateless because the server does not store client information between requests.
6. Each request contains all the data needed to process it.

### 2) Explain Restful web service methods?

**HTTP methods** are used by RESTful web services to perform operations on resources.

HTTP Methods are:

1) **GET**: When we want to read/fetch data from database then we use get method.

   **Status Code: 200 OK**

2) **POST**: When we want to insert the data into the database then we use post method.

   **Status Code: 201 Created**

3) **PUT**: When we want to update entire fields in the database then we use put method.

   If updation data is not present then put method will create it.

   **PUT is idempotent.**

   **Status Code: 200 OK or 204 No Content**

4) **PATCH**: When we want to update specific fields in the database then we use patch method.

   If updation data is not present then patch method will return 404 Not Found.

   **PATCH is idempotent if implemented correctly.**

   **Status Code: 200 OK**

For example, if I want to update all employee details, I use **PUT**. If I want to update only the salary, I use **PATCH**.

5) **DELETE**: When we want to delete the data from the database then we use delete method.

   **Status Code: 200 OK or 204 No Content**

### 3) What is idempotent?

1. If we send the same request multiple times, then the result remains the same.
2. In REST, GET, PUT, and DELETE are idempotent methods, and PATCH is idempotent if implemented correctly.

### 4) What are HTTP status codes?

HTTP status codes are standard 3-digit response codes.

It is sent by the server to indicate the outcome of an HTTP request.

| Range | Category |
| --- | --- |
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client Error |
| 5xx | Server Error |

### 1xx – Informational

Rarely used in Spring Boot applications.

The Server is ready to receive the request.

### 2xx – Success Codes

It indicates successful requests.

### 3xx – Redirection Codes

It indicates the client should take another action.

### 4xx – Client Error Codes

It indicate the client made a mistake.

### 5xx – Server Error Codes

It indicates the Problem is occurred on the server.

## Most Important Status Codes

| Code | Meaning |
| --- | --- |
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 500 | Internal Server Error |
| 503 | Service Unavailable |
