Welcome to the Vehicle_Maintenance_Tracker wiki!

The Vehicle Maintenance Tracker is an Android application designed to help manage and track routine maintenance.

The goal is to provide a simple way to manage vehicle maintenance without relying on paper records or remembering service dates

**Project goals**
- Develop a functional application with simple UI
- Allow users to store and update vehicle information
- Track completed maintenance and mileage
- Help users identify upcoming maintenance needs
- Store maintenance records locally on the device

**Planned Features**
1. Vehicle information
Users will be able to enter a VIN. The application will use the NHTSA VIN decoder to retrieve available available vehicle information, including year, make,  and model. Users will be able to enter their current mileage.

2. Maintenance Tracking
Users will be able to record completed maintenance, including oil changes, tire rotations, brake inspections, and other routine services

3. Service Intervals
The application will use general maintenance intervals to help users determine when services are due.  Users will be able to select intervals based on their preferences.

4. Maintenance Reminders
The application will track upcoming maintenance needs based on recorded mileage and selected intervals.

5. Maintenance History
Users will be able to review completed maintenance and update their records.

**Application and Design**
The application will include the following screens:
1. Home Screen: displays vehicle information and
upcoming maintenance

2. Vehicle Information Screen: Allow users to enter a VIN and update mileage.

3. Maintenance Screen: Displays maintenance items and recommended service intervals.

4. Service History Screen: Allows users to record and review completed maintenance.

**Development Tools**
- Android Studios 
- Java
- XML
- GitHub (for project managment)
- NHTSA (For VIN decoder)

**Development Plan**
This application is being developed using Android Studio as part of the COM-437 Android Programming course at St. Leo University.

Development will begin with the application layout and basic navigation.  Vehicle information entry, maintenance tracking, and local storage will be added.

## Project Updates and Version Changelog

### Version 0.1 – Initial Planning
**Previous Updates**
- Established the Vehicle Maintenance Tracker project goals and requirements.
- Selected Java and XML for Android application development.
- Planned VIN decoding through the NHTSA API.
- Identified mileage tracking, maintenance records, service reminders, and local storage as core features.
- Created the initial GitHub repository, README, and project Wiki.

### Version 0.2 – Application Development
**Previous Updates**
- Developed the application's screens and navigation.
- Implemented Room and SQLite for local vehicle and maintenance data.
- Added support for multiple vehicles.
- Integrated VIN decoding through the NHTSA API.
- Implemented mileage tracking and maintenance schedules.
- Added maintenance history and upcoming service reminders.

### Version 0.3 – Testing and Improvements
**Current Updates**
- Completed all eight planned development stages.
- Improved screen layouts, navigation, and scrolling.
- Corrected VIN entry and dropdown menu behavior.
- Added back buttons and adjusted screen headers.
- Improved maintenance reminder displays.
- Added the ability to exclude maintenance services that do not apply to a vehicle.
- Verified that the application builds and runs in Android Studio.
- Updated the GitHub README to reflect completed features.

### Version 1.0 – Final Application
**Future Updates**
- Complete final testing of application features.
- Upload the Android Studio project to GitHub Classroom.
- Verify the project files and README are accessible.

## Current Project Status

Project Status: All Eight Development Stages Completed

Last Updated: December 5, 2026

The Vehicle Maintenance Tracker has completed its planned development stages, including database implementation, VIN decoding, vehicle management, maintenance schedules, service history, reminders, settings, and application testing.