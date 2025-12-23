## Vehicle Rental System – Database Design & SQL Queries

### Project Overview

The Vehicle Rental System is a relational database project designed to manage users, vehicles, and rental bookings.
This project demonstrates practical knowledge of database design, ERD relationships, and SQL querying based on real-world business logic.

The system supports:

- User management (Admin and Customer)
- Vehicle management with availability tracking
- Booking management connecting users and vehicles

### Objectives

- Design a proper ERD with correct relationships
- Apply primary keys and foreign keys
- Implement business rules using constraints
- Write SQL queries using JOIN, EXISTS, WHERE, GROUP BY, and HAVING
- Practice database concepts for viva and exams

### Database Tables
#### Users

- Stores all system users.
- user_id (Primary Key)
- name
- email (Unique)
- password
- phone
- role (Admin / Customer)

#### Vehicles

- Stores rental vehicle details.
- vehicle_id (Primary Key)
- name
- type (car / bike / truck)
- model
- registration_num (Unique)
- rental_price
- status (available / rented / maintenance)

#### Bookings

- Stores rental transactions.
- booking_id (Primary Key)
- user_id (Foreign Key → users.user_id)
- vehicle_id (Foreign Key → vehicles.vehicle_id)
- start_date
- end_date
- status (pending / confirmed / completed / cancelled)
- total_cost

### ERD Relationships

- Users → Bookings : One-to-Many
- Vehicles → Bookings : One-to-Many
- Each booking is linked to exactly one user and one vehicle

Foreign keys ensure referential integrity.

### Business Logic

- A user can make multiple bookings
- A vehicle can be booked multiple times
- A booking cannot exist without a valid user and vehicle
- Vehicle availability is controlled by status
- Duplicate users and vehicles are prevented using unique constraints

### SQL Queries Explanation

- The following queries are implemented in queries.sql:
- Retrieve booking details with customer and vehicle information
- Find vehicles that have never been booked
- Retrieve available vehicles of a specific type
- Find vehicles with more than two bookings
- Each query demonstrates a specific SQL concept.

### Technologies Used
- SQL(PostgreSQL)
- drawSQL
- Relational Database Concepts

### Conclusion

This project successfully applies database normalization, ERD design, and SQL querying to solve a real-world vehicle rental problem.

