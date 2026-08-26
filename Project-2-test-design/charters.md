
# Exploratory Testing Charters

Objective
Explore the Login functionality using structured exploratory testing sessions to identify issues that may not be captured by predefined tests.
________________________________________
Charter 1 – Invalid Credentials
Mission
Explore the application's behavior when invalid credentials are used.
Focus Areas
•	Error messages
•	Page behavior
•	Basic security
•	Clarity of communication to the user
Test Data
Username	Password
invalid_user	secret_sauce
standard_user	invalid_pass
invalid_user	invalid_pass
Risks
•	Unclear error messages
•	Unauthorized login
•	Exposure of sensitive information
________________________________________
Charter 2 – Required Field Validation
Mission
Explore the form's behavior when required fields are left empty.
Focus Areas
•	Empty username
•	Empty password
•	Both fields empty
•	User feedback
Risks
•	Missing validation
•	Inconsistent UX
________________________________________
Charter 3 – Boundary Values and Special Characters
Mission
Explore the boundaries and input handling of the fields.
Focus Areas
•	Very long strings
•	Special characters
•	Whitespace
•	Unexpected inputs
Examples
!!!!!!!!!!!!!!!!!!

@@@@@@@@@@@@@@@@@@

abcdefghijklmnopqrstuvxyzabcdefghijklmnopqrstuvxyz
Risks
•	Validation failures
•	Unexpected behavior
________________________________________
Charter 4 – Navigation and User Experience
Mission
Explore the overall user experience during the login process.
Focus Areas
•	Page refresh
•	Browser Back button
•	Repeated login attempts
•	Visual consistency
Risks
•	Inconsistent states
•	Loss of context
