# django-student-registration-result-system
A beginner-friendly Django project for student registration, marks validation, grade calculation, and result processing using Function-Based Views.
Features

->Student registration form with Name, Email, and Course details.

->Accepts marks for three subjects.

->Validates form fields to eA nsure all details are entered.

->Checks that subject marks are within the range of 0–100.

->Calculates total marks and average marks.

->Assigns grades based on the average score:

90 and above – A+, 80–89 – A, 70–79 – B, 60–69 – C, Below 60 – Fail

Django Concepts Used:
Function-Based Views (FBV)
URL Routing
GET and POST requests
Form handling
Input validation
Conditional statements

HTTP Response

Declares the final result as Fail if the student scores below 40 in any subject.

Displays student details and calculated results.
