# Project Overview

## E-Library Management System

The E-Library Management System is a microservices-based application designed to support the core operations of a university library. The system allows users to browse books, check availability, borrow and return books, and receive notifications related to their loans.

The system is designed using Domain-Driven Design (DDD) principles, where each major area of responsibility is separated into its own bounded context and service.

## Purpose

The goal of the project is to create a scalable and maintainable architecture for a library system.

Instead of building a monolithic system, the application is split into independent services, making it easier to develop, maintain, and scale while aligning with modern software architecture practices.

## Core Bounded Contexts

### Catalog Context

Responsible for managing book data:
- book records
- metadata (title, author, ISBN, category)
- stock availability
- search and browsing

### Borrowing Context

Handles the loan lifecycle:
- borrowing books
- returning books
- tracking due dates
- managing overdue items and fines

### Identity Context

Manages users and authentication:
- user registration
- login
- role management (student, admin, etc.)

### Notification Context

Handles communication triggered by events:
- borrow confirmations
- return confirmations
- overdue reminders

## Architecture

The system follows a microservices architecture, where each bounded context is implemented as an independent Spring Boot service.

### Key Technologies

- Spring Boot – backend services
- PostgreSQL – databases
- Eureka Server – service discovery
- Spring Cloud Config – configuration management
- RabbitMQ – asynchronous messaging
- Feign Clients – inter-service communication
- Swagger UI – API testing

## Example Flow (Borrow Book)

1. User requests to borrow a book  
2. Borrowing service checks availability via Catalog  
3. Loan is created if available  
4. Catalog stock is updated  
5. Event is published  
6. Notification service sends confirmation  

## Project Scope

The current system includes:
- book browsing and management
- loan handling
- microservice communication
- event-based notifications

Out of scope:
- advanced recommendations
- production-level security
- mobile applications
- multi-library integration