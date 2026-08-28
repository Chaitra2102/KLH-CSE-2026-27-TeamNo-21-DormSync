# DormSync: Integrated Hostel and Student Management System

## Team Members

| University ID | Name |
|---|---|
| 2420030533 | Chaitra |
| 2420030059 | V. Mohana |
| 2420030555 | B. Snigdha |

## Supervisor

K. Venkateswari

## Abstract

DormSync is an Integrated Hostel and Student Management System designed to simplify and digitalize hostel-related activities. The system provides a centralized platform for managing student information, room allocation, complaints, hostel administration, and other student services.

The project follows a Service-Oriented and Microservices Architecture. Different functionalities are implemented as independent services to improve scalability, maintainability, and flexibility. Spring Boot is used for microservice development, Eureka Server for service discovery, API Gateway for request routing, and MySQL for data storage.

## Technologies Used

- Java
- Spring Boot
- Spring Cloud
- Eureka Server
- API Gateway
- REST APIs
- MySQL
- Maven
- Microservices Architecture

## Project Structure

- `/src` - Application source code
- `/docs` - Project documentation
- `/data` - Data and database information
- `/results` - Testing results and screenshots
- `/reports` - Abstract, presentations, and reports

## Setup and Execution

1. Clone the repository.
2. Configure MySQL.
3. Set the required database environment variables.
4. Start Eureka Server.
5. Start API Gateway.
6. Start Authentication Service.
7. Start the remaining microservices.
8. Access the services through the API Gateway.

## Current Phase Status

### Review 1

Completed:
- Project topic finalized
- Problem statement identified
- Microservices architecture planned
- Eureka Server created
- API Gateway created
- Authentication Service created

In Progress:
- Authentication functionality
- Student management service
- Hostel management service
- Room allocation service
- Integration and testing