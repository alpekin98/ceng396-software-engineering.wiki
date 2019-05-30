# 1. Introduction

## i. Purpose of the system
In this project , our purpose is taking attendance easily by using NFC features on the android mobile phones.

## ii. Scope of the system
Better Attendance is an application that provides better interface and easy utilization for taking attendance for teachers. We will implement a login system to ensure that only teachers can login and use this application for taking attendance.

## iii. Objectives and success criteria of the project
Our success criteria is that we are planning to buy our application to the universities and reach money from them.

## iv. Definitions, acronyms, and abbreviations
* Login
  * Teacher uses for access the system and their accounts.
* Forgot Password
  * If user forgets the password, they will be redirected to the info page which includes IT and Developer contact informations.
* Remind Password
  * If user wants to get an email that includes their passwords, they will enter their email, after that they will get an email.
* Take Attendance 
  * This feature will provides an interface that using NFC to take attendance with the help of student ID cards.
* Teacher Info
  * In this page users can see their schedules.
* Attendance List
  * With this list, user can access the database that include whole attended students.

## v. References

* https://codinginflow.com/tutorials/android/sqlite-recyclerview/part-1-layouts-contract-sqliteopenhelper
* https://codinginflow.com/tutorials/android/sqlite-recyclerview/part-1-layouts-contract-sqliteopenhelper
* https://developer.android.com/topic/libraries/support-library/packages.html#v7-recyclerview
* https://developer.android.com/jetpack/androidx/releases/lifecycle
* https://developer.android.com/jetpack/androidx/releases/room

## vi. Overview

# 2. Current system

No system is in place but you can download and try  Better Attendance at Google Play Store (5$). 

# 3. Proposed system
## i. Overview 
* This section provides a functional overview of the system. This will again be properly be divided into two parts

## ii. Functional requirements
* Users must use " Take Attendance " feature for taking attendance.
* Users may use " Teacher Info " feature for accessing their schedules.
* Users may use " Attendance List " feature for accessing the students who attended.
* Users can use the "Forgot Password" in order to taking their passwords.

## iii. Non Functional requirements
### Usability
* Teachers must see all informations just push not more than 3 buttons. Usability is good in our application.

### Reliability
* Realiability must be in our application. We provide reliability because all of the teachers have their own accounts and no one see or login instead of them.

### Performance
* Accessing the data from database must be fast.

### Supportability
* The application must not be platform dependent, i.e., it should be able to run on any platform supporting Android. 

### Implementation
* Project implemented in Java.
* All project graphical user interfaces will be created using a Android Studio.

### Interface
* We use XML and Java for the interface

### Packaging
* The packages we use are in Android Studio , and also we use XML , Java and SQL. 

## iv. System Models

### Scenarios
* We have 2 scenarios. These are Teacher and Student. If the teachers logins the system , they can see their schedules and also take attendance quickly.When the lesson finished , they can also see whether who were in the class today.For the Students , they have just 1 work to do which is reading their ID Cards to the application.

### Use case model

![UML Use-Case Diagram](https://github.com/alpekin98/ceng396-software-engineering/blob/dev/usecase.PNG)

### Object model

![UML Class Diagram](https://github.com/alpekin98/ceng396-software-engineering/blob/dev/Untitled%20Diagram.jpg)

### Dynamic model

### User interface

![User Interface Sample 1](https://github.com/alpekin98/ceng396-software-engineering/blob/dev/User%20Interface%20Sample%201.jpg)

![User Interface Sample 2](https://github.com/alpekin98/ceng396-software-engineering/blob/dev/User%20Interface%20Sample%202.jpg)