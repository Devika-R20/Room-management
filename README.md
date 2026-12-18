# Room Management System

## 1. Project Overview

The Room Management System is a web-based application designed to manage room information and related operations. It consists of a frontend application and a backend REST API.

The backend is developed using Java and Spring Boot, with MongoDB used for data storage. The frontend and backend are maintained in separate GitHub repositories and deployed independently.

## 2. Project Links

| Description | Link |
|---|---|
| Live Frontend | [Room Management Application](https://room-management-frontend-pzv6bi817-project-cdc8.vercel.app/) |
| Deployed Backend | [Room Management Backend](https://room-management-backend-ms2f.onrender.com) |
| Frontend Source Code | [GitHub – Frontend](https://github.com/Devika-R20/Room-management-FrontEnd) |
| Backend Source Code | [GitHub – Backend](https://github.com/Devika-R20/Room-management-BackEnd) |
| Swagger API Documentation | [Open Swagger UI](https://room-management-backend-ms2f.onrender.com/swagger-ui/index.html) |

## 3. Technologies Used

- Java
- Spring Boot
- Spring Web
- Spring Data MongoDB
- MongoDB
- Maven
- Swagger UI / OpenAPI
- JavaScript and frontend technologies used in the frontend repository

## 4. Backend Architecture

The backend follows a layered architecture:

- **Controller Layer:** Receives HTTP requests and returns API responses.
- **Service Layer:** Implements application business logic.
- **Repository Layer:** Performs database operations through Spring Data.
- **Entity / Model Layer:** Defines the data stored in MongoDB.
- **DTO Layer:** Transfers data between the client and backend, where applicable.
- **Exception Handling:** Handles errors and returns appropriate responses.
- **Configuration:** Contains application and API documentation configuration.

## 5. Application Workflow

1. A user performs an action in the frontend.
2. The frontend sends an HTTP request to the backend REST API.
3. The controller receives the request.
4. The service layer processes the request and applies business rules.
5. The repository interacts with MongoDB when database access is required.
6. The backend sends an HTTP response to the frontend.
7. The frontend displays the result to the user.

## 6. API Documentation

Swagger UI is used to view and test the backend API endpoints.

When the deployed backend is available, open:

https://room-management-backend-ms2f.onrender.com/swagger-ui/index.html

## 7. Deployment

- **Frontend Hosting:** Vercel
- **Backend Hosting:** Render
- **Database:** MongoDB

The frontend and backend are deployed separately and communicate through REST API requests.

## 8. Running the Backend Locally

1. Clone the backend repository:

   ```bash
   git clone https://github.com/Devika-R20/Room-management-BackEnd.git
   ```

2. Open the project in your IDE.
3. Configure the MongoDB connection and any required environment variables.
4. Build the project using Maven:

   ```bash
   mvn clean install
   ```

5. Run the Spring Boot application from your IDE or use:

   ```bash
   mvn spring-boot:run
   ```

6. Open Swagger UI at the locally configured address, usually:

   ```text
   http://localhost:8080/swagger-ui/index.html
   ```

## 9. Future Enhancements

Possible future improvements include:

- User authentication and role-based authorization.
- Advanced room search and filtering.
- Booking history and reporting.
- Improved room availability tracking.
- Additional frontend enhancements.

## 10. Conclusion

The Room Management System demonstrates full-stack application development by combining a frontend application with a Spring Boot REST API and MongoDB database. It provides a foundation for managing room-related information through a web interface and backend services.

---

**Note:** Keep this README aligned with the features and API endpoints actually implemented in the project. Remove any section that does not apply to the current implementation.
