# Database Design

## Overview

The system follows a database-per-service approach, meaning each microservice owns its own database.

This ensures:
- clear data ownership
- loose coupling between services
- improved scalability and maintainability

## Database Separation

Each core service has its own database:

| Service      | Database Purpose              |
|--------------|------------------------------|
| Catalog      | Book data and stock          |
| Borrowing    | Loan records                 |
| Identity     | Users and authentication     |
| Notification | Notification tracking        |

## Catalog Database

### Main Entity: Book

### Design Notes

- Focused only on book and stock data  
- Does not store loan or user data  
- Acts as the source of truth for inventory  

## Borrowing Database

### Main Entity: Loan


### Design Notes

- Manages the full loan lifecycle  
- References other services using IDs  
- Contains business rules such as overdue handling and fines  

## Identity Database

### Main Entity: User


### Design Notes

- Handles authentication and roles  
- Keeps sensitive data isolated  
- Other services rely only on user IDs  

## Notification Database

### Example Entity: Notification



