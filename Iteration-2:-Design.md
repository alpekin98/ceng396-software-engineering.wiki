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

## Vision Statement
More easier and reliable tracking attendances of students. Also teacher's can access their schedules and students that attended to their lectures.

## Features List
* The most important feauture of Better Attendance project is taking attendance with digitized system instead of pen and paper.
  * Reading the NFC Chips located in the Student's ID Cards
  * Attended students will be stored in a database and can be tracked offline
* Schedules will be created by the developers, so teachers don't need to struggle with that feature.
* Teachers can see student's attendance progress so they can easily figure out which students didn't attend enough

## Domain Analysis
Better Attendance application is designed to make the attendance part easier and more accurate for teachers, students and also university. Our goal is to reduce the fake signings and the time wasted during attendances.

## UI Sketches
![UI Sketch](https://github.com/alpekin98/ceng396-software-engineering/blob/master/UI_Sketch.jpg?raw=true)
## Key Use Cases
* Teacher logs in (Accounts and schedules will be provided by university itself).
* Application decides the lecture according to the teacher's schedule and current time.
* Teacher enables the NFC option to let students read ID Cards.
* Read ID Cards will be stored in the system's database and in the phone's memory.
* Optional, if teacher wants to access list of attended students, they can use the "Attendance List" feature.

## Architecture
We are planning to create an Android application due to our lack of time. We will be using Android Studio to create this app. In addition, for coding part we will use NFC-related libraries such as NdefMessage, NdefRecord, NdefFormattable, NfcAdapter and Ndef, because our application is going to use NFC feature to read NFC chips. Also for the database part, we will be using helper library that is SQLiteDatabase. 

### Backend
* Java
* XML
* SQLite

### Frontend
* Android Studio
* DB Browser for SQLite

### Database
* SQLite

### Frameworks
* SQLiteDatabase package for Android Studio
* NFC package (NdefMessage, NdefRecord, ...) for Android Studio
