# SQLite Database Instructional Guide

## Introduction
SQLite allows Android applications to store information locally, even without an internet connection. For my Vehicle Maintenance Tracker, we used Room with SQLite to manage vehicle and maintenance information.

## Step 1: Plan the Screens
Create wireframes to identify what information users need to enter and view. For our application, we planned screens for vehicle information, mileage, maintenance history, and service reminders.

## Step 2: Design the Database
Organize information into tables. Our application stores information about vehicles, maintenance records, and service schedules. Each record needs an identifier so it can be managed correctly.

## Step 3: Implement SQLite
Android provides SQLite for local data storage. Developers can use SQLiteOpenHelper to create and manage databases or use Room to simplify database operations. We chose Room for our application.

## Step 4: Understand CRUD Operations
- Create: Add a vehicle or maintenance record.
- Read: Display saved vehicle information and service history.
- Update: Change vehicle mileage or maintenance details.
- Delete: Remove records that are no longer needed.

## Step 5: Test the Database
Verify that information saves correctly, remains available after restarting the application, and can be accessed without an internet connection.

## Step 6: Explore Google Cloud Platform
GCP credits could be used to experiment with cloud databases and synchronizing information between devices. Our application currently stores its information locally and does not use cloud synchronization.

## Databases and Digital Forensics
Databases may contain records and timestamps that help investigators reconstruct activities. Developers should protect stored information and consider privacy when designing applications.

## References
Android Developers. (n.d.). *Save data using SQLite*. Google. https://developer.android.com/training/data-storage/sqlite

Android Developers. (n.d.). *Save data in a local database using Room*. Google. https://developer.android.com/training/data-storage/room