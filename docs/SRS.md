# Software Requirements Specification (SRS)

## Gym Tracker

**Version:** 1.0  
**Status:** Initial Draft  
**Project Type:** Full-Stack Web Application

---

## 1. Introduction

### 1.1 Purpose

Gym Tracker is a web application designed to help individuals record gym workouts, manage exercises and monitor fitness performance over time.

### 1.2 Project Objectives

- Simplify workout recording.
- Maintain workout history.
- Track strength progression.
- Organize exercises.
- Provide meaningful fitness statistics.

### 1.3 Target Users

Individuals who perform gym workouts and want to monitor their training progress.

## 2. Project Scope

### 2.1 Included in MVP

- User registration and login.
- User profile management.
- Exercise library.
- Workout session management.
- Sets, repetitions and weight recording.
- Workout history.
- Basic progress dashboard.

### 2.2 Excluded from MVP

- AI workout recommendations.
- Payment integration.
- Social networking.
- Wearable device integration.
- Advanced nutrition tracking.

These may be considered for future releases.

## 3. Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | Users can register accounts. |
| FR-02 | Users can log in and log out. |
| FR-03 | Users can manage their profiles. |
| FR-04 | Users can view available exercises. |
| FR-05 | Users can create workout sessions. |
| FR-06 | Users can record exercise sets. |
| FR-07 | Users can record repetitions and weights. |
| FR-08 | Users can view previous workouts. |
| FR-09 | Users can view basic progress statistics. |

## 4. Non-Functional Requirements

- NFR-01: Passwords must be securely hashed.
- NFR-02: Users must only access their own private workout records.
- NFR-03: The application must support desktop and mobile screens.
- NFR-04: Invalid inputs must be handled safely.
- NFR-05: Database operations must maintain data integrity.
- NFR-06: The application should provide understandable error messages.

## 5. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask |
| Database | MySQL |
| Version Control | Git |
| Code Hosting | GitHub |
| API Testing | Postman |

## 6. Major Application Modules

1. Authentication Module
2. User Profile Module
3. Exercise Management Module
4. Workout Management Module
5. Workout Tracking Module
6. Progress Monitoring Module

## 7. Future Enhancements

- AI-powered workout recommendations.
- Advanced analytics.
- Personal training reports.
- Nutrition tracking.
- Mobile application.

## 8. Project Status

Initial requirements documentation is being prepared. Requirements will be reviewed and refined before implementation.