## Prerequisites

Ensure you have the following installed on your machine:

1. **Node.js** (v14 or higher) and **npm** (Node Package Manager)
   - [Download Node.js](https://nodejs.org/)
2. **Docker** and **Docker Compose** (for database setup)
   - [Install Docker](https://docs.docker.com/get-docker/)
3. **Git** (for cloning the repository)
   - [Install Git](https://git-scm.com/)

---

## Steps to Set Up the Project

### 1. Clone the Repository

Clone the repository to your local machine:

```bash
git clone https://github.com/NadavMozeson/simple-flight-booking-website
cd simple-flight-booking-website
```

---

### 2. Set Up the Database

Navigate to the `database` directory and start the PostgreSQL database using Docker Compose:

```bash
cd database
docker-compose up -d
```

- This will create a PostgreSQL container and initialize the database using the `db_dump.sql` file.
- Verify the database is running:
  ```bash
  docker ps
  ```
- If you need to reset the database:
  ```bash
  docker-compose down -v
  docker-compose up -d
  ```

---

### 3. Set Up the Backend

Navigate to the `backend` directory, install dependencies, and start the server:

```bash
cd backend
npm install
npm start
```

- The ExpressJS app will run. Can perform requests from URL: `http://localhost:3001`.

---

### 4. Set Up the Frontend

Navigate to the `frontend` directory, install dependencies, and start the React development server:

```bash
cd frontend
npm install
npm start
```

- The React app will open automatically in your default browser. If not, navigate to `http://localhost:3000`.

---

## Optional: Running Tests

To run the automated tests for the backend and frontend:

### Backend Tests
```bash
cd backend
npm test
```

### Frontend Tests
```bash
cd frontend
npm test
```