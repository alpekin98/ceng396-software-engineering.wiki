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
* [UML Use Case Diagram](#umlusecasediagram)
* [UML Class Diagram](#umlclassdiagram)
* [Key Use Cases](#keyusecases)
* [Architecture](#architecture)

<a name="visionstatement"/>

## Vision Statement
More easier and reliable tracking attendances of students. Also teacher's can access their schedules and students that attended to their lectures.

<a name="featureslist"/>

## Features List
### Users will have the following features;
* Teachers can log in (Accounts and schedules will be provided by university itself).
* Teachers can use the "Take Attendance" feature when they enable NFC option. 
* Teachers may store info of the attended students at their local database which is created by the application.
* Teachers may access list of attended students when they use the "Attendance List" feature.
* Teacher can also use "forgot password" feature in case of he/she forgot the password.

<a name="domainanalysis"/>

## Domain Analysis
Better Attendance application is designed to make the attendance part easier and more accurate for teachers, students and also university. Our goal is to reduce the fake signings and the time wasted during attendances.

<a name="uisketches"/>

## UI Sketches
![UI_Sketch_Iteration_2](https://github.com/alpekin98/ceng396-software-engineering/blob/dev/UI_Sketches%20.jpg)

<a name="umlusecasediagram"/>

## UML Use Case Diagram
![UML Use-Case Diagram](https://github.com/alpekin98/ceng396-software-engineering/blob/dev/Untitled_Diagram_3.jpg)

<a name="umlclassdiagram"/>

## UML Class Diagram
![UML Class Diagram](https://github.com/alpekin98/ceng396-software-engineering/blob/dev/Untitled%20Diagram.jpg)

<a name="keyusecases"/>

## Key Use Cases
### For Students;
* Students come to the class.
* Students take the ID card and read their cards to the application by using the teacher's mobile phone.
* If the students see their names on the application , attendance's done.
### For Teachers;
* Teachers come to the class.
* Teachers open the "Better Attendance" application.
* Teachers login to the system and put their mobile phones to the teacher's table.
* Teachers wait until all of the students in the class read their ID Cards to the application.
* Teachers can look to the attendance list which is exist on the application.
* Teachers can also see how many students and who are in the class.

<a name="architecture"/>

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
* NFC package for Android Studio
