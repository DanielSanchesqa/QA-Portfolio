
# TC-001 – Login with Valid Credentials
Priority
High
Precondition
Valid user available:
Username: standard_user
Password: secret_sauce
Steps
1.	Navigate to the Login page.
2.	Enter a valid username.
3.	Enter a valid password.
4.	Click Login.
Expected Result
The user is successfully authenticated and redirected to the Products page.
________________________________________
# TC-002 – Login with Invalid Password
Priority
High
Steps
1.	Enter a valid username.
2.	Enter an invalid password.
3.	Click Login.
Expected Result
An error message is displayed.
The user remains on the Login page.
________________________________________
# TC-003 – Login with Invalid Username
Priority
High
Steps
1.	Enter an invalid username.
2.	Enter a valid password.
3.	Click Login.
Expected Result
Access is denied.
An error message is displayed.
________________________________________
# TC-004 – Login with Empty Fields
Priority
High
Steps
1.	Leave all fields empty.
2.	Click Login.
Expected Result
A message indicating that the required fields must be completed is displayed.
________________________________________
# TC-005 – Empty Password
Priority
Medium
Steps
1.	Enter a valid username.
2.	Leave the password field empty.
3.	Click Login.
Expected Result
Required field validation is triggered.
________________________________________
# TC-006 – Empty Username
Priority
Medium
Steps
1.	Leave the username field empty.
2.	Enter a valid password.
3.	Click Login.
Expected Result
Required field validation is triggered.
________________________________________
# TC-007 – Special Characters
Priority
Medium
Test Data
!@#$%^&*()
Expected Result
The system handles the input without errors.
________________________________________
# TC-008 – Excessively Long Input
Priority
Low
Test Data
500+ characters
Expected Result
The system remains stable and displays appropriate validation.
