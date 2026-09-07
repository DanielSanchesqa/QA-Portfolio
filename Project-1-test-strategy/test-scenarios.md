
# Test Scenarios

## High Priority
________________________________________
TS-001 - Login with Valid Credentials
Objective
Validate that the user can successfully authenticate.
##
TS-002 - Login with Invalid Password
Objective
Validate that an appropriate error message is displayed.
________________________________________
TS-003 - Login with Empty Fields
Objective
Validate the application's behavior when required data is missing.
________________________________________
TS-004 - Checkout with Valid Data
Objective
Validate successful completion of the purchase process.
________________________________________
TS-005 - Checkout with Empty Required Fields
Objective
Validate that appropriate validation messages are displayed.
________________________________________
TS-006 - Checkout with Empty Shopping Cart
Objective
Ensure that a purchase cannot be completed without products.
________________________________________
## Medium Priority
________________________________________

TS-007 - Add Product to Shopping Cart
Objective
Validate that the shopping cart is correctly updated.
________________________________________
TS-008 - Remove Product from Shopping Cart
Objective
Validate that the product is correctly removed.
________________________________________
TS-009 - Shopping Cart Persistence
Objective
Validate that items remain in the shopping cart during navigation.
________________________________________
TS-010 - Product List Display
Objective
Ensure that products are displayed correctly.
________________________________________
TS-011 - Sort Products by Price - Low to High
Objective
Validate correct sorting by ascending price.
________________________________________
TS-012 - Sort Products by Price - High to Low
Objective
Validate correct sorting by descending price.
________________________________________
## Low Priority
________________________________________

TS-013 - Page Visual Verification
Objective
Validate the absence of obvious visual issues.
________________________________________
TS-014 - Behavior at Reduced Resolution
Objective
Validate basic usability on smaller screens.
________________________________________
## Risk Coverage

Risk	Scenarios

Login Failure	TS-001, TS-002, TS-003

Checkout Failure	TS-004, TS-005, TS-006

Shopping Cart Errors	TS-007, TS-008, TS-009

Product Issues	TS-010, TS-011, TS-012
