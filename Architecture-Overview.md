## Architecture Layers

### 1. Frontend (React)
The **frontend** is built using React, providing users with an interactive and modern interface to browse, search, and book flights.

- **Key Features**:
  - Displays flight details (origin, destination, schedule, pricing).
  - Allows users to search for flights by origin and destination.
  - Handles flight booking through a simple form.
- **Communication**:
  - The frontend interacts with the backend via RESTful API calls using `fetch`.

### 2. Backend (Express.js)
The **backend** is a RESTful API built using Express.js. It acts as the intermediary between the frontend and the database.

- **Key Responsibilities**:
  - **Flight Management**:
    - Retrieve all flights.
    - Filter flights based on search criteria.
  - **Booking Management**:
    - Record bookings and validate data.
    - Ensure available seats are correctly updated.
  - **Error Handling**:
    - Returns appropriate HTTP status codes and error messages.
- **Endpoints**:
  - `GET /flights/get/all`: Retrieves all flights.
  - `POST /flights/search`: Searches flights by criteria.
  - `POST /flights/book`: Books a flight.

### 3. Database (PostgreSQL)
The **PostgreSQL database** stores all flight, airport, and booking data in a structured format.

- **Schema**:
  - **Airports**: Stores airport metadata (name, city, country, etc.).
  - **Flights**: Manages flight details, schedules, and pricing.
  - **Bookings**: Tracks passenger bookings and their statuses.
- **Key Relationships**:
  - Flights are linked to Airports via `origin_airport_id` and `destination_airport_id`.
  - Bookings are linked to Flights via `flight_id`.

---

## Component Interaction

### Request Flow

1. **Frontend**:
   - Sends API requests (e.g., to fetch flights or book a flight) to the backend.

2. **Backend**:
   - Processes the request, validates input, and queries the database.
   - Returns a response to the frontend in JSON format.

3. **Database**:
   - Responds to queries from the backend for flight data or booking updates.

---

## Sequence Diagram

```plaintext
User
 |
 | Interacts with Frontend (React)
 |
 v
Frontend (React)
 |
 | Sends API requests via HTTP (e.g., GET /flights/get/all)
 |
 v
Backend (Express.js)
 |
 | Executes SQL queries via Database Manager
 |
 v
Database (PostgreSQL)
 |
 | Returns queried data to the Backend
 |
 v
Backend (Express.js)
 |
 | Sends JSON response back to the Frontend
 |
 v
Frontend (React)
 |
 | Updates the UI with data
 v
User
```

---

## Technology Stack

| Layer       | Technology          | Purpose                                         |
|-------------|---------------------|-------------------------------------------------|
| Frontend    | React               | User Interface                                  |
| Backend     | Express.js          | REST API and Business Logic                     |
| Database    | PostgreSQL, Docker  | Persistent Storage, and Database platform       |

---

## Summary

The **Flight Booking System** architecture ensures:
- **Scalability**: Modular components that can scale independently.
- **Maintainability**: Clearly defined layers for ease of debugging and enhancements.
- **Reliability**: Data consistency ensured by a relational database and robust backend logic.

For more details, visit the [Database Schema](./Database-Schema-Architecture) or [API Endpoints](./API-Endpoints) pages.