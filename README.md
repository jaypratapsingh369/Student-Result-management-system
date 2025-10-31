# Student Result Management System

A web-based application built with Java, JSP, and Servlets for managing student results. Teachers can add students, enter marks, and generate report cards with grades and percentages.

## Features

- Add students with name, roll number, and class
- Enter marks for subjects and automatically calculate grades
- View all students and generate individual report cards
- Calculate overall percentage
- MySQL database integration

## Prerequisites

- Java 11 or higher
- Apache Tomcat 9 or higher
- MySQL 8.0 or higher
- Maven 3.6 or higher

## Setup Instructions

1. **Install Dependencies:**
   - Download and install Java JDK
   - Download and install Apache Tomcat
   - Download and install MySQL
   - Download and install Maven

2. **Database Setup:**
   - Start MySQL service
   - Create database: Run the `schema.sql` script in MySQL
   - Update `src/main/resources/db.properties` with your MySQL credentials

3. **Build the Project:**
   ```bash
   mvn clean package
   ```

4. **Deploy to Tomcat:**
   - Copy the generated WAR file from `target/` to Tomcat's `webapps/` directory
   - Start Tomcat server

5. **Access the Application:**
   - Open browser and go to `http://localhost:8080/student-result-management`

## Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/example/
│   │       ├── dao/
│   │       │   ├── StudentDAO.java
│   │       │   └── ResultDAO.java
│   │       ├── model/
│   │       │   ├── Student.java
│   │       │   └── Result.java
│   │       ├── servlet/
│   │       │   ├── AddStudentServlet.java
│   │       │   ├── AddMarksServlet.java
│   │       │   └── ViewResultsServlet.java
│   │       └── util/
│   │           └── DBUtil.java
│   ├── resources/
│   │   └── db.properties
│   └── webapp/
│       ├── WEB-INF/
│       │   └── web.xml
│       ├── index.jsp
│       ├── viewResults.jsp
│       └── reportCard.jsp
├── test/
pom.xml
schema.sql
README.md
```

## Usage

1. **Add Student:** Fill the form on the home page to add a new student
2. **Add Marks:** Enter student ID, subject, and marks to record results
3. **View Results:** Click "View All Students" to see the list, then select a student to view their report card

## Grading System

- A: 90-100
- B: 80-89
- C: 70-79
- D: 60-69
- F: Below 60
