# Lost & Found Intelligence System

## Project Overview

Lost & Found Intelligence System is a Java-based desktop application developed using Java Swing and MySQL. It helps users report lost and found items, search for reported items, and manage item reports through an admin dashboard.

The main objective of this project is to provide a centralized platform where users can report missing belongings and check whether someone has reported them as found.

## Technologies Used

- Java
- Java Swing (GUI)
- MySQL Database
- JDBC (Java Database Connectivity)
- SQL
- Eclipse / Spring Tool Suite / IntelliJ IDEA

## Features

### 1. User Registration
- Create a new user account.
- Register using name, email, and password.
- Passwords are stored using SHA-256 hashing.
- Prevent duplicate email registration.

### 2. User Login
- Secure login using registered email and password.
- Role-based access for users and administrators.

### 3. Dashboard
- View total lost items.
- View total found items.
- View personal lost and found reports.

### 4. Report Lost Items
- Submit details of lost items.
- Enter item name, description, location, and date.

### 5. Report Found Items
- Submit details of found items.
- Enter item name, description, location, and date.

### 6. Browse and Search
- Browse all lost and found reports.
- Search items using item name or location.
- View item details and reporting user.

### 7. My Reports
- View personal lost item reports.
- View personal found item reports.

### 8. Admin Management
- Admin can view all lost and found reports.
- Update report status.
- Manage item report progress.

## Project Structure

```text
LostFoundIntelligence/
│
├── Dbconnection.java
├── LostFoundApp.java
└── README.md
```

## Database Configuration

1. Install and start MySQL Server.
2. Create a database named `lost_found_db`.
3. Create the required tables:
   - users
   - lost_items
   - found_items
4. Configure the database connection in `Dbconnection.java`.

```java
private static final String URL =
    "jdbc:mysql://localhost:3306/lost_found_db";

private static final String USER = "root";
private static final String PASSWORD = "admin";
```

Update the username and password according to your MySQL configuration.

## How to Run the Project

1. Clone the repository:

```bash
git clone <your-repository-url>
```

2. Open the project in your Java IDE.

3. Add the MySQL Connector/J library to the project.

4. Create and configure the MySQL database.

5. Run `Dbconnection.java` to test the database connection.

6. Run `LostFoundApp.java` to launch the application.

7. Register a new account or log in using an existing account.

## Admin Login

The application includes the following demo admin credentials:

- Email: admin@lostfound.com
- Password: Admin@123

Make sure the corresponding admin account exists in the database.

## Future Enhancements

- Automatic matching of lost and found items.
- Image upload for reported items.
- Email notifications.
- Advanced search and filtering.
- Improved security and password management.
- Mobile and web application support.

## Conclusion

The Lost & Found Intelligence System provides a simple and user-friendly platform for managing lost and found belongings. It demonstrates the practical implementation of Java Swing, JDBC, MySQL, database operations, and role-based access control.

## Author

Developed as an academic project using Java and MySQL.
