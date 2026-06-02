# Project Objective
Demonstrate purposeful test automation focused on critical and maintainable scenarios, using Python, one of the most widely adopted programming languages in QA Automation.
________________________________________
# Technology Stack

•	Playwright

•	Python

•	Pytest

Reason for selection: Python is widely used in QA, offers a simple syntax, excellent readability, and seamless integration with modern testing frameworks such as Playwright.
________________________________________
# Automated Scenarios

•	Successful login (happy path)

•	Login with invalid credentials (critical negative scenario)

These scenarios were selected because they are reusable across multiple application workflows.
________________________________________
# What Was NOT Automated

•	Low-risk workflows

•	Highly unstable features

•	Test cases heavily dependent on dynamic data

Justification: To reduce maintenance costs and avoid low-value automation.
________________________________________
# Project Structure
/tests
└── test_login.py

/pages
└── login_page.py

/conftest.py
________________________________________
# Applied Best Practices

•	Page Object Model (POM)

•	Separation of test logic from UI interactions

•	Independent and reusable tests
________________________________________
# Potential Future Enhancements

•	CI/CD integration

•	Parallel test execution

•	Expansion to additional critical workflows
________________________________________
# What This Project Demonstrates

•	Thoughtful test automation

•	Ability to design scalable test frameworks
•	Long-term quality-focused thinking

