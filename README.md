# alu-internship-platform
A Flutter and Firebase mobile application connecting ALU students with verified student-led startups for internships and experiential learning opportunities.
# VentureLink ALU

A Flutter and Firebase mobile application designed to connect African Leadership University (ALU) students with verified student-led startups offering internship and experiential learning opportunities.

---

## Overview

Many ALU students struggle to gain practical work experience while student startups often need talented contributors. VentureLink ALU bridges this gap by enabling startups to publish opportunities and students to discover, apply, and track internship applications.

---

## Features

### Student

- User Registration
- Login
- Complete Profile
- Browse Opportunities
- Search & Filter
- Save Opportunities
- Apply for Internships
- Track Application Status
- Receive Notifications

### Startup

- Startup Registration
- Verified Startup Profile
- Create Opportunities
- Edit Opportunities
- Delete Opportunities
- Review Applicants
- Accept or Reject Applications

---

## Tech Stack

- Flutter
- Dart
- Firebase Authentication
- Cloud Firestore
- Firebase Storage
- Cubit (BLoC State Management)

---

## Architecture

```
Presentation Layer
        │
Cubit State Management
        │
Repository Layer
        │
Firebase Services
        │
Cloud Firestore
Firebase Authentication
Firebase Storage
```

---

## Project Structure

```
lib/
│
├── core/
├── models/
├── repositories/
├── services/
├── features/
│   ├── auth/
│   ├── home/
│   ├── opportunities/
│   ├── applications/
│   ├── startup/
│   ├── profile/
│   └── notifications/
│
├── widgets/
│
└── main.dart
```

---

## Firebase Collections

- users
- startups
- opportunities
- applications
- notifications
- saved_jobs

---

## Future Improvements

- Interview Scheduling
- In-app Messaging
- Push Notifications
- AI-based Opportunity Recommendation
- Analytics Dashboard
- Resume Builder

---

## Author

Audran Ndayisenga

African Leadership University

Software Engineering
