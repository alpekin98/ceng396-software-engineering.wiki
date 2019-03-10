# Better Attendance

## Team Members

* Arınç Alp Eren
* Kaan Önder
* Alparslan Merthan Karadeniz

## Table of Contents
* Vision Statement
* Feature List
* Domain Analysis
* UI Sketches
* Key Use Cases
* Architecture

## Vision Statement
More easier and reliable tracking attendances of students.

## Feature List
* The most important feauture of Better Attendance project is taking attendance with digitized system instead of pen and paper.
  * Reading the NFC Chips located in the Student's ID Cards
  * Attended students will be stored in a database and can be tracked offline
* Teachers can add their schedules to the system and can edit them
* Teachers can see student's attendance progress so they can easily figure out which students didn't attend enough

## Domain Analysis

## UI Sketches

## Key Use Cases
### First Time Logging In / Creating The Account
* Teacher signs up
* Teacher chooses which classes she/he giving 
* Teacher enters copy of his/her own schedule to application
* Teacher enters University email address
* Activation email will be sent to the teachers email address
* Teacher uses the link to activate his/her account and application is ready to use
### Daily Usage
* Teacher logs in
* Application decides the lecture according to the teacher's schedule and current time
* Teacher enables the NFC Reader option to let students read ID Cards
* Read ID Cards will be stored in the system's database and in the phone's memory

## Architecture
We are planning to create an Android application due to our lack of time. We will be using Android Studio to create this app. In addition, for coding part we will use NFC-related libraries (Ssaurel NFCReader package) because our application is going to use NFC feature to read NFC chips. 

### Backend
* Java
* SQL

### Frontend
* Eclipse
* Android Studio

### Database
* MS SQL
