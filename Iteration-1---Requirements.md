# Better Attendance

## Team Members

* Arınç Alp Eren
* Kaan Önder
* Alparslan Merthan Karadeniz

## Table of Contents
* [Vision Statement](#visionstatement)
* [Features List](#featureslist)
* [Domain Analysis](#domainanalysis)
* [UI Sketches](#uisketches)
* [Key Use Cases](#keyusecases)
* [Architecture](#architecture)

<a name="visionstatement"/>

## Vision Statement
More easier and reliable tracking attendances of students.

<a name="featureslist"/>

## Features List
* The most important feauture of Better Attendance project is taking attendance with digitized system instead of pen and paper.
  * Reading the NFC Chips located in the Student's ID Cards
  * Attended students will be stored in a database and can be tracked offline
* Teachers can add their schedules to the system and can edit them
* Teachers can see student's attendance progress so they can easily figure out which students didn't attend enough

<a name="domainanalysis"/>

## Domain Analysis
Better Attendance application is designed to make the attendance part easier and more accurate for teachers, students and also university. Our goal is to reduce the fake signings and the time wasted during attendances.

<a name="uisketches"/>

## UI Sketches
![UI Sketch](https://github.com/alpekin98/ceng396-software-engineering/blob/dev/UI_Sketch.jpg)

<a name="keyusecases"/>

## Key Use Cases
### First Time Logging In
* Teacher logs in (Accounts will be provided by university itself).
* Teacher chooses which classes she/he giving 
* Teacher enters copy of his/her own schedule to application
* Teacher saves the changes.
### Daily Usage
* Teacher logs in
* Application decides the lecture according to the teacher's schedule and current time
* Teacher enables the NFC Reader option to let students read ID Cards
* Read ID Cards will be stored in the system's database and in the phone's memory

<a name="architecture"/>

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
