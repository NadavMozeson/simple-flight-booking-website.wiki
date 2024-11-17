## Overview

| Method | Endpoint                | Description                                      |
|--------|-------------------------|--------------------------------------------------|
| GET    | `/ping`                 | Health check for the server.                    |
| GET    | `/flights/get/all`      | Retrieves a list of all available flights.      |
| POST   | `/flights/search`       | Searches flights based on criteria.             |
| POST   | `/flights/book`         | Books a flight for a passenger.                 |

---

## Endpoint Details

### 1. **GET `/ping`**

- **Description**: Used to check if the server is running.
- **Response**:
  - **200 OK**: Returns `"Pong!"`.
- **Example Request**:
  ```bash
  curl -X GET http://localhost:3001/ping
  ```
- **Example Response**:
  ```json
  "Pong!"
  ```

---

### 2. **GET `/flights/get/all`**

- **Description**: Retrieves all flights with their details, including origin, destination, pricing, and seat availability.
- **Response**:
  - **200 OK**: A list of all flights.
  - **400/500**: Error message if the operation fails.
- **Example Request**:
  ```bash
  curl -X GET http://localhost:3001/flights/get/all
  ```
- **Example Response**:
  ```json
  {
    "status": "successful",
    "data": [
      {
        "flight_id": 1,
        "flight_number": "FL001",
        "origin_city": "New York",
        "destination_city": "Los Angeles",
        "departure_time": "2024-12-01T10:00:00Z",
        "arrival_time": "2024-12-01T13:00:00Z",
        "price": 300,
        "remaining_seats": 50
      }
    ]
  }
  ```

---

### 3. **POST `/flights/search`**

- **Description**: Searches for flights based on origin, destination, and other criteria.
- **Request Body**:
  ```json
  {
    "origin": "New York",
    "destination": "Los Angeles"
  }
  ```
- **Response**:
  - **200 OK**: A list of matching flights.
  - **400/500**: Error message if the operation fails.
- **Example Request**:
  ```bash
  curl -X POST http://localhost:3001/flights/search \
    -H "Content-Type: application/json" \
    -d '{
      "origin": "New York",
      "destination": "Los Angeles"
    }'
  ```
- **Example Response**:
  ```json
  {
    "status": "successful",
    "data": [
      {
        "flight_id": 1,
        "flight_number": "FL001",
        "origin_city": "New York",
        "destination_city": "Los Angeles",
        "departure_time": "2024-12-01T10:00:00Z",
        "arrival_time": "2024-12-01T13:00:00Z",
        "price": 300,
        "remaining_seats": 50
      }
    ]
  }
  ```

---

### 4. **POST `/flights/book`**

- **Description**: Books a flight for a passenger. Requires flight ID, full name, and personal ID (e.g., passport or ID number).
- **Request Body**:
  ```json
  {
    "flight": 1,
    "fullName": "John Doe",
    "tz": "123456789"
  }
  ```
- **Response**:
  - **200 OK**: Booking confirmation or an error message.
  - **400/500**: Error message if the operation fails.
- **Example Request**:
  ```bash
  curl -X POST http://localhost:3001/flights/book \
    -H "Content-Type: application/json" \
    -d '{
      "flight": 1,
      "fullName": "John Doe",
      "tz": "123456789"
    }'
  ```
- **Example Response**:
  ```json
  {
    "status": "successful"
  }
  ```

---

## Error Responses

For all endpoints, the following error responses may occur:

```json
  {
    "status": "failed"
  }
```
