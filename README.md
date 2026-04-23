# Full-Stack Spring Boot & React JWT Authentication

A full-stack web application demonstrating user authentication and authorization using JSON Web Tokens (JWT). The backend is built with Spring Boot and Spring Security, while the frontend is a modern React application powered by Vite.

## 🚀 Features
- **User Registration & Login**: Secure user authentication.
- **Role-Based Access Control**: Assign roles like `ROLE_USER`, `ROLE_MODERATOR`, and `ROLE_ADMIN`.
- **JWT Integration**: Stateless authentication using JSON Web Tokens.
- **H2 Database**: Zero-configuration, in-memory database for immediate testing.
- **Modern UI**: Clean, dark-mode design with smooth animations.

## 🛠 Tech Stack
- **Backend**: Java 17, Spring Boot 3, Spring Security, Spring Data JPA, H2 Database, jjwt.
- **Frontend**: React 18, React Router, Axios, Vite, Vanilla CSS.

## 🏃‍♂️ How to Run Locally

### Prerequisites
You will need **Java 17+**, **Maven**, and **Node.js** installed on your system.

### 1. Start the Backend
```bash
cd backend
mvn spring-boot:run
```
The Spring Boot server will start on `http://localhost:8080`.

### 2. Start the Frontend
Open a new terminal window and run:
```bash
cd frontend
npm install
npm run dev
```
The React application will start on `http://localhost:5173`.

## 📁 Project Structure
- `/backend`: The Spring Boot API that issues and validates JWTs.
- `/frontend`: The Vite+React single-page application.
- `standalone_frontend.html`: A bonus file that contains the entire frontend UI in a single HTML file without needing npm to run.
- `mock_backend.py`: A lightweight python server that mimics the Spring Boot backend (for testing if Java is not installed).

## 📄 License
This project is open-source and available under the MIT License.
