
# Risk Analysis

# Methodology

A simple risk matrix was used based on:
•	Impact (1–5)
•	Probability (1–5)
Formula:
Risk = Impact × Probability
________________________________________
Risk Matrix
Functionality	Impact	Probability	Score
Login	5	4	20
Checkout	5	4	20
Shopping Cart	4	3	12
Product Listing	3	3	9
Product Sorting	2	2	4
Visual Elements	1	2	2
________________________________________
Identified Risks
R1 - Login Failure
Description
Users are unable to authenticate.
Impact
Unable to use the application.
Mitigation
Highest testing priority.
________________________________________
R2 - Checkout Failure
Description
Users are unable to complete their purchase.
Impact
Direct revenue loss.
Mitigation
Functional and negative test coverage.
________________________________________
R3 - Shopping Cart Errors
Description
Products disappear or incorrect quantities are displayed.
Impact
Negative user experience.
Mitigation
Persistence and update testing.
________________________________________
R4 - Products Not Visible
Description
Incomplete or incorrect product listing.
Impact
Reduced conversion.
Mitigation
Validation of data loading and consistency.
________________________________________
Prioritization
High
•	Login
•	Checkout
Medium
•	Shopping Cart
•	Product Listing
Low
•	Visual Elements
•	Sorting Preferences
________________________________________
Conclusion
Testing efforts should initially focus on Login and Checkout due to their high impact on both the business and the user.
