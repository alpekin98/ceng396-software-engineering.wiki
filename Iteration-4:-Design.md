# 1.Introduction
## i. Purpose of the System
The purpose of this Software Design Document is “Better Attendance” to give detailed information about the project.
The target audience is primarily the students and teachers. Our application provides taking attendance  easier and better by using the NFC technology. Technology is  improving day by day. We can adapt this. No more pencils or signs may used when the teachers want to take attendance. We think that if we have a technology , we should use it. 

## ii. Design Goals
Our design goals are ;

* Usability

Since the end-user will be using the system while performing work, it is essential for the
system to be intuitive and easy to use. For example the user should be able to interact
with the wearable system using different modalities.

* Not Complex

If the system is not complex , that is efficient for everyone.

* Appearance of the system

Appearance is one of the most important thing in design.

* Working Fast

Our application should run fast. Because `Better Attendance` application  should run fast while taking attendance.

## iii. Definitions, acronyms, and abbreviations
- NFC : Near Field Communication

## iv. References
https://github.com/edogdu/software_engineering_course/wiki/Iteration-4:-Design

https://en.wikipedia.org/wiki/Software_design_description

https://medium.freecodecamp.org/how-to-write-a-good-software-design-document-66fcf019569c?gi=2deee849bc07

## v. Overview
This document has 5 sections. First one is introduction section which includes purpose ,  overview of document and motivation of the project. The second one is design goals. The third one is that abbreviations. The fourth section is our references.

# 2. Current Software Architecture

Taking Attendance is very important for teachers. Sometimes if the students want to pass the class , they should join all the lessons. It is hard to follow whether all of the students are in the class or not. That is one solution that students who join the class , can sign the paper and it is evidence that whether students are in the class or not. But sometimes student cheating about it. They can sign not just for him but also for others.

In our application , students cant cheating like that. Because there is a reading NFC Card. Students can enter the campus only if their ID Cards exist.Also our application ensures that , attendance list saved from application , so teachers dont have to carry the sign papers thanks to our application , Whole system is just in our mobile phones.

# 3.Proposed software architecture
## i. Overview
This section describes the requirements of the distinct proposed software architecture.

## ii. Subsystem Decomposition

The subsystems resulting from the subsystem decomposition are:

* Application

provides the core functionality of the system

* Network

provides the communication platform for the other subsystems

* User Interface

provides a graphical user interface

* Data Storage

provides a data storage

* Session

Provides a session for users.

![](https://github.com/alpekin98/ceng396-software-engineering/blob/dev/upload.PNG)

## iii. Hardware/software mapping

Based on performance considerations and client feedback, our target deployment platform
consists of a `Better Attendance` with limited resources, mainly works in Android. The software bus of the NFCsystem is completely based on NDEF.To achieve platform independency, Java is used as main programming language, which should
allow NFC.

## iv. Persistent data management

The persistent data will be stored in the file system. We use SQLite for the data management.

## v. Access control and security

Due to the demo purpose of the `Better Attendance`project, the Access Control and Security issue is
considered a low-level issue.Because  in our project , there are not important security issue (at least first).If we have more security , we should make a `lock` mechanism to the NFC cards and no one can access or change the tag of the NFC cards.

## vii. Boundary conditions

One of the main proposals of Boundary Conditions is to descibe how the whole system can
be started. At First , just database and server mechanism should run because , that is the first thing to do from teachers. And if the teachers can push the Take Attendance Button , NFC should run . If the NFC run before teachers login , it would be a problem for speed of the system.

# 4.Subsystem Services
![](https://github.com/alpekin98/ceng396-software-engineering/blob/dev/subsystem.PNG)