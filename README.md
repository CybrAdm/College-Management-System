# College Management System (Console)

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square)
![Interface](https://img.shields.io/badge/Interface-Console-4D4D4D?style=flat-square)

A C++ console application that runs the day-to-day work of a college: courses, grades, schedules, and appointments. Students, academic staff, and administrators each get their own dashboard.

> Looking for the desktop version? See [College Management System (GUI)](https://github.com/CybrAdm/College-Management-System-GUI), rebuilt with Qt.

## Features

| Students | Academic staff | Administration |
|---|---|---|
| Register for and drop courses | Choose teaching courses | Add, remove, and view courses |
| View grades and GPA | Enter final, practical, year work, and quiz grades | Set course schedules, with conflict detection |
| Request staff appointments | Approve or reject appointments | Set exam schedules |
| View course and exam timetables | View the top five students in a course | |
| View the top five students in their year | | |

**Accounts:** role-based sign-up and sign-in, hidden password entry, a limit of three login attempts, and password reset by ID and mobile number.

## Getting started

**You need:** Windows and a C++ compiler such as MinGW or Visual Studio.

```bash
git clone https://github.com/CybrAdm/College-Management-System.git
cd College-Management-System
g++ -o cms main.cpp
./cms
```

Demo accounts:

| Role | ID | Password |
|---|---|---|
| Student | `100011` | `123` |
| Staff | `200000` | `256` |
| Admin | `300000` | `256` |

## Design

The project follows structured programming, with structs, fixed-size arrays, and small single-purpose functions in one source file.

| Struct | Holds |
|---|---|
| `information` | Fields shared by all users: ID, name, mobile, password, address |
| `student`, `staff`, `administration` | The shared fields plus role-specific data |
| `course` | Name, credit hours, grading scheme, enrolled students |
| `enrollment` | A student's grades in one course |
| `appointment` | A student-staff meeting and its status |
| `courseSchedule`, `exam` | Course times and exam dates |

Data is kept in memory, so changes are lost when the program closes. The GUI version adds saving and loading.

## Team

Adam Ahmed Abdelbaset · Yousef Allam Abdullah · Marwan Mohammed Abed · Yousef Ehab Makram · Salah Eldin Ibrahim · Malek Mohammed ElShazly · Philopater Farag Nabih
