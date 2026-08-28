# DormSync Architecture

DormSync follows a Service-Oriented and Microservices Architecture.

## Current Services

### Eureka Server
Provides service discovery and allows microservices to register and locate each other.

### API Gateway
Acts as the entry point for requests and routes requests to the appropriate microservice.

### Authentication Service
Handles authentication-related functionality and communicates with the MySQL database.

## Planned Services

- Student Service
- Hostel Service
- Room Allocation Service
- Complaint Management Service

## Current Architecture

Client
   |
API Gateway
   |
-------------------------
|           |           |
Auth      Student     Hostel
Service   Service     Service
   |
Eureka Server for Service Discovery