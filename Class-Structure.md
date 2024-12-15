**Project Content (packages and classes)**

Package Main:
Main

Package Login:
Login

Package Admin:
DBUtils
Admin
AdminCRUDUtils
Profile
Schedule

Package Organizer:
Organizer
OrganizerCRUDUtils
Progress
Registration

Package Student:
Student
StudentCRUDUtils
Rating

Package Teacher:
Teacher
TeacherCRUDUtils

Resources
init.sql

**Class descriptions:**# 

Admin
The Admin class is a console-based menu application designed to perform administrative tasks on events and users.
The menu() method displays the options available to the admin.
The getChoice() method captures the admin's selection, performs the corresponding CRUD operation via AdminCRUDUtils, and returns the result or appropriate message.

Organizer
The Organizer class is designed to allow an organizer to manage events and users through a console-based menu interface.
The menu() method displays available options to the organizer.
The getChoice() method captures the organizer’s selection, performs the corresponding CRUD operations via OrganizerCRUDUtils, and returns the result or an appropriate message.

Student
The Student class is designed to allow a student to manage and interact with event and member data through a console-based menu interface.
The menu() method displays the available options to the student.
The getChoice() method captures the student’s selection, performs the corresponding CRUD operations via StudentCRUDUtils, and returns the result or an appropriate message.

Teacher
The Teacher class is designed to allow a teacher to view a list of events through a console-based menu interface.
The menu() method displays the available options to the teacher.
The getChoice() method captures the teacher’s selection, performs the corresponding operation via TeacherCRUDUtils, and returns the result or an appropriate message.