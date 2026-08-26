
# BUG-001

Title
Generic error message displayed after invalid login
Severity
Medium
Priority
Medium
Environment
Chrome 137
Windows 11
________________________________________
Description
When invalid credentials are entered, the application displays a generic message that does not help the user understand the cause of the error.
________________________________________
Steps to Reproduce
1.	Navigate to the Login page.
2.	Enter a valid username.
3.	Enter an invalid password.
4.	Click Login.
________________________________________
Actual Result
Epic sadface: Username and password do not match
________________________________________
Expected Result
A more user-oriented message should be displayed, clearly indicating that the credentials are incorrect and suggesting that the user try again.
________________________________________
Impact
May cause user frustration and increase support requests.
________________________________________
# BUG-002

Title
Username field accepts leading and trailing spaces
Severity
Low
Priority
Low
________________________________________
Steps to Reproduce
1.	Enter:
 standard_user
2.	Enter a valid password.
3.	Attempt to log in.
________________________________________
Actual Result
Behavior is inconsistent depending on the browser.
________________________________________
Expected Result
Leading and trailing whitespace should be automatically trimmed.
________________________________________
Impact
Inconsistent user experience.
