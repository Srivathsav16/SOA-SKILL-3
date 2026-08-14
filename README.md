Skill Experiment 3: User Registration System with Validation

Project Structure
SOA-SKILL-3
│
└── UserRegistrationSystem

1. Start the Application
UserRegistrationSystemApplication.java
Run As
→ Spring Boot App

The application runs on:
http://localhost:8080

2. Verify Application Startup

The server is available at:
http://localhost:8080

3. Test User Registration
   
Open Postman.
Select:
POST

Enter:
http://localhost:8080/register

Select:
Body
→ raw
→ JSON

Send:

{
    "username": "john",
    "email": "john@gmail.com",
    "password": "password123"
}

Expected response:

User registered successfully

Expected HTTP status:

201 Created

4. Test Duplicate Registration

Send the same request again:

{
    "username": "john",
    "email": "john@gmail.com",
    "password": "password123"
}

Expected response:

{
    "error": "Username already exists"
}

Expected HTTP status:

409 Conflict

This verifies the unique username constraint.

5. Test Duplicate Email

Use a different username but the same email:

{
    "username": "john2",
    "email": "john@gmail.com",
    "password": "password123"
}

Expected response:

{
    "error": "Email already exists"
}

Expected HTTP status:

409 Conflict

This verifies the unique email constraint.

6. Test Invalid Email

Send:

{
    "username": "alice",
    "email": "alice-invalid",
    "password": "password123"
}

Expected response:

{
    "email": "Invalid email format"
}

Expected HTTP status:

400 Bad Request

This verifies email format validation.

7. Test Missing Fields

Send:

{
    "username": "",
    "email": "",
    "password": ""
}

Expected response:

{
    "username": "Username is required",
    "email": "Email is required",
    "password": "Password is required"
}

Expected HTTP status:

400 Bad Request

This verifies non-empty field validation.

8. Test Login API

First register a user:

{
    "username": "john",
    "email": "john@gmail.com",
    "password": "password123"
}

Then create a login request.

Select:
POST

URL:
http://localhost:8080/login

Body:

{
    "username": "john",
    "password": "password123"
}

Expected response:

Login successful

Expected HTTP status:

200 OK

9. Test Invalid Login

Send:

{
    "username": "john",
    "password": "wrongpassword"
}

Expected response:

{
    "error": "Invalid username or password"
}

Expected HTTP status:

401 Unauthorized

10. Verify H2 Database

Open the H2 Console:

http://localhost:8080/h2-console

Use the following connection details:

JDBC URL:
jdbc:h2:file:./data/userdb

User Name:
sa

Password:

Click Connect.

Execute:

SELECT * FROM USERS;

The registered users should be displayed.

The password should be stored as a BCrypt hash rather than plain text.

11. Complete Testing Sequence

Execute the tests in the following order:

1. Start UserRegistrationSystem
        ↓
2. POST /register
        ↓
3. Test duplicate username
        ↓
4. Test duplicate email
        ↓
5. Test invalid email
        ↓
6. Test missing fields
        ↓
7. POST /login
        ↓
8. Test invalid login
        ↓
9. Verify data in H2 database
