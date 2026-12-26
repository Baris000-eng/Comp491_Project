# KuClass: Classroom Reservation and Campus Information System

A role-based web application with which students, teachers, IT staff and administrators of a university can find classrooms, reserve them and manage related information. It was developed as the senior design project of the course **COMP491 Computer Engineering Design** at Koç University.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Backend-Flask-000000?logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Charts-Matplotlib-11557C)

## Table of Contents

1. [The Problem](#the-problem)
2. [Key Features](#key-features)
3. [Roles and Priorities](#roles-and-priorities)
4. [Technologies](#technologies)
5. [Architecture](#architecture)
6. [Reservation Logic](#reservation-logic)
7. [Database](#database)
8. [Project Structure](#project-structure)
9. [Installation](#installation)
10. [Selected Endpoints](#selected-endpoints)
11. [Security](#security)
12. [Limitations and Next Steps](#limitations-and-next-steps)
13. [Team](#team)

## The Problem

It is often hard to see which classrooms on a campus are free. A room can be blocked by an exam or another reservation, and different groups need rooms with different urgency. KuClass brings room data, exams, courses and reservations together in one application and resolves conflicts with clear rules.

## Key Features

**Classrooms**

- Search and filter by department, room type, number of seats, area, projectors, power outlets and other equipment
- Show only rooms that are free in a given period
- Campus map, floor views and views of the inside of classrooms

**Reservations**

- Reserve rooms for exams, lectures, problem sessions, private or public study, maintenance and repair
- Join public reservations while seats are available, or leave them again
- Check for conflicts with exams and other reservations
- Priority rules for conflicting reservations
- Send reservation details by email

**Information and communication**

- Course and exam schedules with pagination for courses
- Chat rooms for classrooms
- News, announcements and event attendance

**IT support and administration**

- Report technical problems in classrooms
- Manage users, reservations and IT reports
- Histograms and pie charts for users, reservations and IT reports

## Roles and Priorities

| Role | Priority | Typical Tasks |
|---|---|---|
| Student | 10 | Find rooms, study alone or in groups, report problems |
| Teacher | 30 | Reserve rooms for teaching, make announcements |
| IT Staff | 40 | Reserve rooms for maintenance and repair, handle reports |
| Admin | 50 | Manage users, reservations, news and statistics |

## Technologies

| Area | Technology | Purpose |
|---|---|---|
| Backend | Python, Flask | Web server, routing and sessions |
| Real-time | Flask-SocketIO | Included for real-time communication |
| Database | SQLite | Stores all application data |
| Data import | pandas, openpyxl | Imports rooms, courses and exams from CSV and Excel files |
| Statistics | Matplotlib, NumPy | Creates histograms and pie charts |
| Security | bcrypt | Salts and hashes passwords |
| Email | smtplib | Sends reservation information |
| Time zones | pytz | Compares reservations with the current local time |
| Frontend | HTML, Jinja2, CSS, JavaScript | User interface |

## Architecture

The application follows a layered architecture.

```mermaid
flowchart TB
    browser([Browser]) --> app["app.py<br/>Routes"]
    app --> rbac["rbac.py<br/>Role-based access control"]
    app --> service
    subgraph service[Service Layer]
        users[UserService]
        rooms[ClassroomService]
        reservations[ReservationService]
        schedules[CourseService and ExamService]
        charts[Histogram and Piechart Services]
        mail[MailSendingService]
    end
    service --> repository
    subgraph repository[Repository Layer]
        repos["User, Classroom, Course, Exam,<br/>Reservation and UserReservation Repositories"]
    end
    repository --> db[(SQLite)]
    service --> templates["templates/<br/>Jinja2 pages"]
    templates --> browser
```

| Layer | Folder | Responsibility |
|---|---|---|
| Presentation | `templates/`, `static/` | Pages, styles and client-side scripts |
| Routing | `app.py`, `rbac.py` | Endpoints and access control |
| Service | `service/` | Business rules and validation |
| Repository | `repository/` | SQL queries and table creation |
| Data | SQLite | Persistent storage |

Access control is implemented as a Python decorator:

```python
@app.route('/<role>/dashboard', methods=['GET', 'POST'])
@allow_roles(['student', 'teacher', 'it_staff'], session, request)
def dashboard(role):
    return US.user_dashboard(role)
```

It returns `401` if the user is not logged in and `403` if the role has no permission. Administrators have access to all endpoints that use the decorator.

## Reservation Logic

```mermaid
flowchart TB
    start([Reservation request]) --> past{In the past?}
    past -->|Yes| reject[Reject with a message]
    past -->|No| long{Longer than 3 hours?}
    long -->|Yes| reject
    long -->|No| exam{Conflict with an exam?}
    exam -->|Yes| reject
    exam -->|No| conflict{Conflict with a reservation?}
    conflict -->|No| create[Create reservation]
    conflict -->|Yes| priority{Higher priority than all conflicting reservations?}
    priority -->|No| reject
    priority -->|Yes| override[Send notification and remove conflicting reservations]
    override --> create
```

- An exam always blocks a room, regardless of the priority.
- A reservation can replace others only if its priority is **higher**. Two users with the same role cannot replace each other's reservations.
- Users can join only public reservations, and only while the room has free seats.
- The owner of a reservation cannot leave it, but can delete it.

## Database

| Table | Content |
|---|---|
| `users_db` | User names, password hashes, email addresses, roles and priorities |
| `classrooms_db` | Rooms with seats, area and equipment |
| `reservations_db` | Date, time, room, purpose and priority |
| `user_reservation_db` | Links users to reservations and marks the owner |
| `courses` | Course schedule |
| `exams_db` | Exam schedule |
| `IT_Report_logdb` | Reported technical problems |
| `chat_db` | Chat messages |
| `news_db` | News and announcements |
| `event_announcements_db` | Event attendance |

The relationship between users and reservations is many-to-many. The tables are created when the application starts for the first time.

## Project Structure

```text
app.py               Entry point and routes.
rbac.py              Decorator for role-based access control.
constants.py         Roles, table names, filter rules and messages.
setup.py             Creates the database tables.
service/             Business logic.
repository/          Database access.
templates/           HTML pages, partly grouped by role.
static/              CSS, JavaScript and images.
*.csv, *.xlsx        Source data for rooms, courses and exams.
requirements.txt     Python dependencies.
```

## Installation

```bash
git clone https://github.com/Baris000-eng/Comp491_Project.git
cd Comp491_Project

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

The application uses port `5000` and the IP address of your computer in the local network. Flask prints the exact address in the terminal. Only run it in a network you trust, because it starts in debug mode.

Then choose a role, create an account and log in.

## Selected Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET, POST | `/<role>/signup` | Create an account |
| GET, POST | `/<role>/login` | Log in |
| GET, POST | `/<role>/dashboard` | Dashboard of a role |
| GET | `/classrooms` | List all classrooms |
| GET | `/filteredClassrooms` | Filter classrooms by equipment and availability |
| GET | `/reservedClassroomsByInterval` | Rooms reserved in a period |
| POST | `/reserve_class` | Create a reservation |
| GET | `/reservations` | Own, joined or all reservations |
| POST | `/joinOrLeaveReservation` | Join or leave a public reservation |
| GET | `/courses` | Course schedule with pagination |
| POST | `/reportingIT` | Report a technical problem |

## Security

- Passwords are salted and hashed with bcrypt.
- Password rules check the length and the types of characters.
- Values in the classroom filters are passed as SQL parameters.
- Selected endpoints are protected by role-based access control.

This is a student project and not ready for production. Before real use, secrets have to be moved to environment variables, debug mode has to be disabled and access control has to cover all endpoints.

## Limitations and Next Steps

- Move the secret key and the email settings to environment variables
- Apply role-based access control to all sensitive endpoints
- Add automated tests, especially for the reservation rules
- Replace SQLite with PostgreSQL for many simultaneous users
- Add a Docker setup

## Team

- Özkan Yamaner
- Batuhan Altınyollar
- Barış Kaplan
- Lütfü Mustafa Kemal Ato
- Vedat Can Akın
