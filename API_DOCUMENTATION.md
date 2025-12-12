# Customer API Documentation

## Base URL
`http://localhost:8080/api/customers`

---

## Endpoints

### 1. Get All Customers (Pagination + Sorting)
**GET** `/api/customers?page=0&size=10&sortBy=id&sortDir=asc`

**Success Response:** 200 OK
```json
{
  "customers": [
    {
      "id": 1,
      "customerCode": "C001",
      "fullName": "John Doe",
      "email": "john.doe@example.com",
      "phone": "+6591234567",
      "address": "Singapore",
      "status": "ACTIVE",
      "createdAt": "2025-12-12T10:00:00"
    }
  ],
  "currentPage": 0,
  "totalItems": 1,
  "totalPages": 1,
  "sortBy": "id",
  "sortDir": "asc"
}

---

#### 2. Get Customer by ID 
**GET** `/api/customers/{id}`

**Success Response:** 200 OK
```json
{
  "customers": [
    {
      "id": 1,
      "customerCode": "C001",
      "fullName": "John Doe",
      "email": "john.doe@example.com",
      "phone": "+6591234567",
      "address": "Singapore",
      "status": "ACTIVE",
      "createdAt": "2025-12-12T10:00:00"
    }
  ]
}

**Error response: 404 Not Found
{
  "customers": [
    {
        "timestamp": "2025-12-12T10:05:00",
        "status": 404,
        "error": "Not Found",
        "message": "Customer not found with id: 999",
        "path": "/api/customers/999",
        "details": null
    }
  ]
}

##Example for each status

### 200 OK
Returned when a request is processed successfully

***Example Response:**
```json
{
    "id": 1,
    "customerCode": "C001",
    "fullName": "John Doe",
    "email": "john.doe@example.com",
    "phone": "+6591234567",
    "address": "Singapore",
    "status": "ACTIVE",
    "createdAt": "2025-12-12T10:00:00"
}


### 201 CREATED
Returned only when creating a customer

***Example Response:**
```json
{
    "id": 56,
    "customerCode": "C056",
    "fullName": "Ashley Thompson",
    "email": "ashley.thomp@example.com",
    "phone": "+6591111111",
    "address": "Vietnam",
    "status": "ACTIVE",
    "createdAt": "2025-12-12T10:15:00"
}


### 400 Bad Request (validation)
Returned when request data is not matched with @ExceptionHandler(MethodArgumentNotValidException.class)

***Example Response:**
```json
{
    "timestamp": "2025-12-12T10:20:00",
    "status": 400,
    "error": "Validation Failed",
    "message": "Invalid input data",
    "path": "/api/customers",
    "details": [
        "email: Invalid email format",
        "customerCode: Customer code must start with C followed by numbers"]
}

###404 NOT FOUND
Returned when a request of a customer does not exist

**Example Response:**
```json
{
    "timestamp": "2025-12-12T10:25:00",
    "status": 404,
    "error": "Not Found",
    "message": "Customer not found with id: 999",
    "path": "/api/customers/999",
    "details": null
}


### 409 Conflict (duplicate)
Returned when the values of any input is matched with the existing customer data

**Example Response:**
```json
{
  "timestamp": "2025-12-12T10:30:00",
  "status": 409,
  "error": "Conflict",
  "message": "Email already exists: john.doe@example.com",
  "path": "/api/customers",
  "details": null
}

### 500 Internal Server Error
Returned when internal error appears on the server

{
  "timestamp": "2025-12-12T10:35:00",
  "status": 500,
  "error": "Internal Server Error",
  "message": "Unexpected error occurred",
  "path": "/api/customers",
  "details": null
}