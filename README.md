Student Management Android App
A comprehensive Android application for managing student records with full CRUD (Create, Read, Update, Delete) operations using SQLite database.
Features
 CRUD Operations
Add Student - Add new student records with validation

View Students - Display all students in a beautiful card layout

Update Student - Edit existing student information

Delete Student - Remove students with confirmation dialog
  Smart Validation
Email Validation - Ensures valid email format (name@domain.com)

Unique Phone Numbers - Prevents duplicate phone numbers

Unique Registration Numbers - Ensures each student has a unique registration number

Required Fields - All form fields must be filled

Confirmation Dialogs - Prevents accidental deletions

SQLite Database - Local data storage

UNIQUE Constraints - Phone and registration numbers are unique

Auto-increment IDs - Each student gets a unique ID

Persistent Storage - Data persists between app sessions

Key Components
DatabaseHelper.java - Handles all database operations
Student.java - Data model class
StudentAdapter.java - Manages RecyclerView display
MainActivity.java - Main screen with menu and student list
AddEditStudentActivity.java - Form for adding/editing students

  Usage Guide
Adding a Student
Click "Add Student" button or select from menu

Fill all required fields

Click "Save"

The app validates inputs before saving

Viewing Students
Students are automatically listed on the main screen

Click on a student card to view full details

Scroll through the list to see all students

Editing a Student
Click the "Edit" button on the student card

Modify the information

Click "Save"

The app validates unique constraints

Deleting a Student
Click the "Delete" button on the student card

Confirm deletion in the dialog

Student is permanently removed

Menu Options
Add Student: Open add student form

Refresh: Reload student list

Clear All: Delete all students (with confirmation)

About: App information

Exit: Close the app
