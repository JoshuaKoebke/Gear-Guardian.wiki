Welcome to the Gear-Guardian wiki!

Welcome to the Car Maintenance Logger Wiki. This documentation provides an overview of the project, installation instructions, architecture details, feature descriptions, and guidelines for contributing. The Car Maintenance Logger app is designed to help car owners track maintenance records, log repairs, and receive predictive suggestions for upcoming services—all built as an Android app in Java using Android Studio.

---
layout: default
title: Car Maintenance Logger Wiki
---

# Car Maintenance Logger Wiki

Welcome to the documentation site for the **Car Maintenance Logger** project. This site serves as a comprehensive guide covering the project's overview, installation instructions, features, architecture, future work, and contribution guidelines.

## Table of Contents
- [Overview](#overview)
- [Getting Started](#getting-started)
- [Features](#features)
- [Architecture](#architecture)
- [Future Work](#future-work)
- [Contributing](#contributing)
- [FAQ](#faq)
- [License](#license)

## Overview

### Project Description
**Car Maintenance Logger** is an Android application built using Java and Android Studio. It allows users to log vehicle maintenance records (such as oil changes and repairs), view historical service data, and eventually receive predictive suggestions for upcoming maintenance tasks.

### Problem Addressed
Many car owners face challenges tracking their vehicle's maintenance schedules, leading to:
- Missed service appointments
- Increased repair costs over time
- Inconsistent record-keeping

This project centralizes maintenance records, providing timely reminders and organized data to help users keep their vehicles in optimal condition.

### Target Audience
- Car owners
- Fleet managers
- Automotive enthusiasts

## Getting Started

### Prerequisites
- **Android Studio:** Version 4.0 or later
- **Java:** Familiarity with Java programming for Android
- **SQLite:** Basic knowledge for handling local data storage

### Installation Instructions
1. **Clone the Repository:**
   ```bash
   git clone link

Features
Core Features
Maintenance Logging:
Input service details (e.g., service type, date, cost) to create maintenance records.

Record Viewing:
Display a list of all logged maintenance records with options to filter and search.

CRUD Operations:
Perform create, read, update, and delete actions on maintenance records.

Predictive Suggestions: (Planned)
Use historical data to estimate when future services might be required.

Reminders: (Planned)
Set up notifications for upcoming maintenance events.


Architecture
Project Structure
CarMaintenanceLogger/
├── app/
│   ├── src/main/java/com/example/carmaintenance/
│   │   ├── MainActivity.java        // Main UI and logic handling
│   │   └── DatabaseHelper.java      // SQLite database operations
│   ├── src/main/res/layout/
│   │   └── activity_main.xml        // UI layout design
│   └── AndroidManifest.xml          // App configuration and permissions
└── README.md                        // Project overview

Key Components
MainActivity.java:
Handles user interactions, data input, and display logic.

DatabaseHelper.java:
Manages the creation, update, and CRUD operations for the SQLite database.

XML Layouts:
Define the user interface elements like text inputs, buttons, and list views.

Future Work
Graphical Analysis:
Integrate charts to visualize maintenance trends and expense history.

Cloud Synchronization:
Enable data backup and multi-device synchronization via Firebase or a similar service.

Voice Input:
Implement voice-to-text functionality to allow users to add records using speech.

Multi-Vehicle Support:
Allow users to manage maintenance logs for multiple vehicles.

Contributing
How to Contribute
Fork the Repository:
Click the Fork button on GitHub to create your own copy.

Create a Feature Branch:
Use a descriptive branch name for your changes (e.g., feature/predictive-maintenance).

Commit Your Changes:
Follow the project's coding style and include meaningful commit messages.

Submit a Pull Request:
Provide a detailed description of your changes and reference any related issues.

FAQ
What API level is required?
The application supports Android API Level 21 (Android 5.0) and above.

Which database is used for storing maintenance records?
The project uses SQLite for local data storage, managed by the DatabaseHelper class.

How can I add a new maintenance record?
Enter the service type, date, and cost on the main screen, then tap the Add Record button to store the entry.
