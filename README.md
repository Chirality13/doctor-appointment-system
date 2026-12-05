# Doctor Appointment System

A full-stack **Spring Boot** web application for managing medical appointments between **Patients**, **Doctors**, and **Administrators**. Built with Spring MVC, Spring Data JPA, Hibernate, MySQL, and Thymeleaf server-side rendering, with REST API support for user management and Quartz/TextBee scaffolding for SMS appointment reminders.

---

## Features

- **Role-Based Dashboards (`PATIENT`, `DOCTOR`, `ADMIN`)**
  - **Patient Dashboard:** View booked appointments, browse doctors with their specializations, check hourly slot availability (`10:00`–`17:00`) for a selected doctor and date, book available slots (with double-booking prevention), and cancel appointments.
  - **Doctor Dashboard:** View specialization details and scheduled appointments, and cancel appointments (`Cancelled by Doctor`), which frees the time slot for rebooking.
  - **Admin Dashboard:** View all doctors, users, and appointments; add, update, and delete users (with cascading cleanup of related appointments); and manage/delete appointments.
- **User Registration & Login**
  - Email uniqueness validation during registration.
  - Dynamic specialization field when registering as a `DOCTOR`.
  - Role-based post-login redirection.
- **REST API (`/api/users`)**
  - CORS-enabled JSON endpoints for registering users and querying users by ID, email, or listing all users.
- **SMS Reminder Infrastructure**
  - `SmsService` integrates with the TextBee SMS Gateway API (`api.textbee.dev`) via `RestTemplate`.
  - `SmsReminderJob` implements a Quartz `Job` for scheduled SMS reminders.

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Java 17 |
| **Framework** | Spring Boot 3.2.5 (Spring MVC, Spring Data JPA) |
| **View Engine** | Thymeleaf (HTML5 / CSS3 / Vanilla JS) |
| **Database** | MySQL 8 (`MySQL8Dialect`) |
| **ORM** | Hibernate / JPA |
| **Scheduler** | Quartz Scheduler 2.3.2 |
| **SMS Gateway** | TextBee REST API (via `RestTemplate`) |
| **Build Tool** | Apache Maven |

---

## Project Structure

```text
doctor-appointment-system/
├── pom.xml
└── src/main/
    ├── java/com/chirag/doctorappointmentsystem/
    │   ├── DoctorAppointmentSystemApplication.java
    │   ├── controller/
    │   │   ├── HelloController.java        # Thymeleaf MVC routes (Auth, Admin, Patient, Doctor)
    │   │   └── UserController.java         # REST API (/api/users)
    │   ├── model/
    │   │   ├── Appointment.java            # Appointment entity (doctor, patient, dateTime, status)
    │   │   ├── Role.java                   # Enum: PATIENT, DOCTOR, ADMIN
    │   │   └── User.java                   # User entity (name, email, password, role, specialization)
    │   ├── repository/
    │   │   ├── AppointmentRepository.java
    │   │   └── UserRepository.java
    │   └── service/
    │       ├── AppointmentService.java
    │       ├── AppointmentServiceImpl.java
    │       ├── SmsReminderJob.java         # Quartz Job for SMS reminders
    │       ├── SmsService.java             # TextBee API client
    │       ├── UserService.java
    │       └── UserServiceImpl.java
    └── resources/
        ├── application.properties
        └── templates/
            ├── admin-dashboard.html
            ├── doctor-dashboard.html
            ├── home.html
            ├── login.html
            ├── patient-dashboard.html
            └── register.html
```

---

## Getting Started

### Prerequisites

- **Java 17** or higher
- **Apache Maven** 3.8+
- **MySQL 8.x** running locally

### 1. Database Setup

Create the MySQL database:

```sql
CREATE DATABASE doctor_appointment;
```

### 2. Configure `application.properties`

Update `src/main/resources/application.properties` with your MySQL credentials:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/doctor_appointment
spring.datasource.username=<your-mysql-username>
spring.datasource.password=<your-mysql-password>
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect

server.port=8080
```

*(Optional)* If using SMS reminders, configure your TextBee API key and device ID in `SmsService.java`.

### 3. Build & Run

```bash
mvn spring-boot:run
```

The application will start at `http://localhost:8080` and redirect `/` to `/login`.

---

## Key Routes

### Web UI (Thymeleaf)

| Method | Route | Description |
| :--- | :--- | :--- |
| `GET` / `POST` | `/login` | User login and role-based redirect |
| `GET` / `POST` | `/register` | New user registration |
| `GET` | `/logout` | Redirects to login |
| `GET` | `/admin` | Admin dashboard |
| `POST` | `/admin/add`, `/admin/update` | Add or update users |
| `GET` | `/admin/delete/{id}` | Delete user and their appointments |
| `GET` | `/admin/appointment/delete/{id}` | Delete an appointment |
| `GET` | `/patient/dashboard` | Patient dashboard & slot picker |
| `POST` | `/patient/book` | Book an appointment slot |
| `GET` | `/patient/cancel/{appointmentId}` | Patient cancels an appointment |
| `GET` | `/doctor/dashboard` | Doctor dashboard |
| `GET` | `/doctor/cancel/{appointmentId}` | Doctor cancels an appointment |

### REST API (`/api/users`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/users/register` | Register a user (JSON) |
| `GET` | `/api/users/` | List all users |
| `GET` | `/api/users/{id}` | Get user by ID |
| `GET` | `/api/users/email/{email}` | Get user by email |
