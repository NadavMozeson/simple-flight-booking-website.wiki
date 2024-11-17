## Overview
The database schema supports a flight booking system. It comprises three main tables:

1. **Airports**: Contains information about various airports.
2. **Flights**: Tracks flight details, such as schedule, origin, destination, pricing, and available seats.
3. **Bookings**: Records passenger bookings, linking them to flights.

Additionally, sequences are used for auto-incrementing primary keys, and relationships ensure data consistency.

---

## Schema Details

### Table: `airports`

| Column Name  | Data Type     | Constraints          | Description                               |
|--------------|---------------|----------------------|-------------------------------------------|
| `airport_id` | `integer`     | Primary Key          | Unique identifier for each airport.       |
| `code`       | `character(3)`| Unique, Not Null     | IATA airport code (e.g., "JFK").          |
| `name`       | `varchar(100)`| Not Null            | Name of the airport.                      |
| `city`       | `varchar(50)` | Not Null            | City where the airport is located.        |
| `country`    | `varchar(50)` | Not Null            | Country where the airport is located.     |

**Indexes and Constraints:**
- `airports_pkey`: Primary key on `airport_id`.
- `airports_code_key`: Unique constraint on `code`.

---

### Table: `flights`

| Column Name           | Data Type       | Constraints          | Description                               |
|-----------------------|-----------------|----------------------|-------------------------------------------|
| `flight_id`           | `integer`      | Primary Key          | Unique identifier for each flight.        |
| `flight_number`       | `varchar(10)`  | Not Null             | Flight number (e.g., "EL101").            |
| `origin_airport_id`   | `integer`      | Foreign Key          | Links to `airports.airport_id` (origin).  |
| `destination_airport_id` | `integer`   | Foreign Key          | Links to `airports.airport_id` (destination). |
| `departure_time`      | `timestamp`    | Not Null             | Scheduled departure time.                 |
| `arrival_time`        | `timestamp`    | Not Null             | Scheduled arrival time.                   |
| `duration`            | `interval`     |                      | Duration of the flight.                   |
| `price`               | `numeric(10,2)`| Not Null             | Ticket price in USD.                      |
| `available_seats`     | `integer`      | Not Null             | Total number of available seats.          |
| `created_at`          | `timestamp`    | Default: `now()`     | Record creation timestamp.                |

**Indexes and Constraints:**
- `flights_pkey`: Primary key on `flight_id`.
- Foreign keys: `origin_airport_id`, `destination_airport_id`.

---

### Table: `bookings`

| Column Name    | Data Type       | Constraints          | Description                               |
|----------------|-----------------|----------------------|-------------------------------------------|
| `booking_id`   | `integer`       | Primary Key          | Unique identifier for each booking.       |
| `flight_id`    | `integer`       | Foreign Key          | Links to `flights.flight_id`.             |
| `full_name`    | `varchar(100)`  | Not Null             | Passenger's full name.                    |
| `personal_id`  | `varchar(20)`   | Not Null             | Passenger's personal ID (e.g., passport). |
| `booking_date` | `timestamp`     | Default: `now()`     | Booking timestamp.                        |
| `status`       | `varchar(20)`   | Default: "Pending"   | Status of the booking (e.g., "Confirmed").|

**Indexes and Constraints:**
- `bookings_pkey`: Primary key on `booking_id`.
- Foreign key: `flight_id`.

---

## Relationships

## Database Relationships

```
[Airports] ----< [Flights] >---- [Bookings]
```

1. **Airports and Flights**:
   - `origin_airport_id` and `destination_airport_id` in the `flights` table reference `airport_id` in the `airports` table.

2. **Flights and Bookings**:
   - `flight_id` in the `bookings` table references `flight_id` in the `flights` table.

---

## Sample Data

### Airports

| airport_id | code | name                              | city         | country    |
|------------|------|-----------------------------------|--------------|------------|
| 1          | TLV  | Ben Gurion International Airport | Tel Aviv     | Israel     |
| 2          | JFK  | John F. Kennedy International    | New York     | USA        |

### Flights

| flight_id | flight_number | origin_airport_id | destination_airport_id | departure_time       | arrival_time         | duration | price  | available_seats |
|-----------|---------------|-------------------|-------------------------|----------------------|----------------------|----------|--------|-----------------|
| 1         | EL101         | 1                 | 2                       | 2024-12-15 08:00:00 | 2024-12-15 13:00:00 | 05:00:00 | 500.00 | 150             |

### Bookings

| booking_id | flight_id | full_name     | personal_id | booking_date         | status     |
|------------|-----------|---------------|-------------|----------------------|------------|
| 1          | 1         | John Doe      | 123456789   | 2024-12-01 10:00:00 | Confirmed  |

---

## Sequences

### `airports_airport_id_seq`
- Used for auto-incrementing `airport_id` in the `airports` table.

### `flights_flight_id_seq`
- Used for auto-incrementing `flight_id` in the `flights` table.

### `bookings_booking_id_seq`
- Used for auto-incrementing `booking_id` in the `bookings` table.

---

## Constraints and Indexes

### Unique Constraints
- `airports.code`: Ensures unique airport codes.

### Primary Keys
- `airports.airport_id`, `flights.flight_id`, `bookings.booking_id`.

### Foreign Keys
- `flights.origin_airport_id`, `flights.destination_airport_id` reference `airports.airport_id`.
- `bookings.flight_id` references `flights.flight_id`.