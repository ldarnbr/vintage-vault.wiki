# Functional Requirements Testing Tables

## Overview

This document provides instructions for conducting functional testing of the auction platform. Functional testing focuses on verifying that each feature operates according to its requirements. Each tester is assigned specific functional requirements to test thoroughly.

## How to Complete the Testing Tables

### Table Structure
Each functional requirement has its own testing table with the following columns - see ID1 for a sample table:
- **Method**: Name of the test case
- **Description**: Steps to execute the test
- **Expected Outcome**: What should happen if the system is working correctly
- **Test Date**: When the test was performed
- **Tester**: Name of person who conducted the test
- **Status**: Current status of the test (see status values below)
- **Retest Status**: Documentation of fixes and observations from retesting
- **Retest Date**: When retesting was performed after a fix

### Status Values
Use the following values in the Status column:
- **PASSED**: The feature functions exactly as specified in the requirements
- **FAILED**: The feature does not function as specified or produces errors
- **PARTIAL**: Some aspects pass while others fail

### Testing Process

1. **Test Execution**:
   - Write out a brief sentence for what you are testing under **Method**, ideally you should try and test everything associated with a feature, really try and break it
   - Write out a detailed step-by-step sequence of instructions for how to go about your testing under **Description**
   - Write out how you would expect the system to behave under the **Expected Outcome**
   - Write out the date, your name and the observed test status from above in the **Test Date**, **Tester**, and **Status** columns respectively
   - If a test fails or partially fails, create an issue for it and explicitly link to it like this: [Failed](https://github.com/COMP2913-24-25/comp2913-team17/issues/73). We can have multiple tests link to the same issue if they're closely related, but each should get their own link to the same issue. This should be in the **Status** column
   - Document the actual results observed
   - Compare actual results with expected outcomes
   - Take screenshots of any issues encountered
   - Record the exact error messages if applicable

2. **Retesting**:
   - After we fix reported issues (as reported through a meeting or Whatsapp), retest the functionality
   - Update the **Retest Status** with the new status
   - Record the **Retest Date**

## Test Case Development Guidelines

1. **Test Case Design**:
   - Include both positive tests (expected usage) and negative tests (error conditions)
   - Test boundary values (minimum/maximum values, limits, etc.)
   - Consider different user roles and permission levels
   - Test data validation and error handling

2. **Test Case Structure**:
   - Name the test method clearly to indicate what's being tested
   - Write clear, step-by-step descriptions that anyone could follow
   - Define specific expected outcomes with exact messages or behaviours
   - Include test data values needed


## Assignments

# Functional Testing Assignments (3 Testers)

## Tester 1: User Management & Administration (Jamil)
**Focus Area**: User accounts, system performance, and administrative functions

| ID | Requirement |
|----|-------------|
| 1 | Support user accounts and user login |
| 2 | Option to store customer's card details for quicker purchase process |
| 20 | Set a priority system: 1 - general user, 2 - expert, 3 - manager |
| 24 | Manager can configure the percentage costs for posting the items |
| 25 | Manager has access to change priority setting of users |
| 26 | Manager: View weekly costs for auction site |
| 27 | Manager: plot weekly income graphically |
| 28 | All users can update their information |
| 29 | Support usage by multiple clients simultaneously |

## Tester 2: Auction Core Functionality (Yusuf)
**Focus Area**: Auction creation, bidding process, payments, and notifications

| ID | Requirement |
|----|-------------|
| 4 | Upload item to be auctioned – allowing different duration options and minimum price |
| 5 | View the current items being auctioned and the time left |
| 6 | User can search for specific types of items |
| 7 | Handle card payment for successful bids (simulated) |
| 8 | Send confirmation via email if the user won the item |
| 9 | Store winning bid confirmation and display on demand |
| 10 | Notify user if they have been outbid, if they won, or if the auction ended |
| 11 | Automatically update the countdown timer of the auction item in real time |
| 12 | Be able to watch an auction and easily locate the auction later |
| 13 | User can submit an 'Authenticate item request' before auctioning it |

## Tester 3: Authentication System (Laurence)
**Focus Area**: Complete authentication workflow for experts and managers

| ID | Requirement |
|----|-------------|
| 14 | Manager can allocate an item to an expert (based on their expertise and the category) |
| 15 | Manager can search the list of experts and filter them based on category/items/expertise |
| 16 | Optional: use an AI algorithm to choose the best suitable expert |
| 17 | Expert is notified of an item to be reviewed |
| 18 | Expert can open a dialogue with the user to request further information/images/proof |
| 19 | Expert can approve or decline the items authenticity |
| 21 | Expert: have a minimal version of the manager interface |
| 22 | Expert can choose time periods when they are available/unavailable |
| 23 | Manager can view a list of currently available experts |

## ID1: Support user accounts and user login
**Description**: This requirement covers the functionality for users to create accounts, log in to the system, and manage their authentication state.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
Test user registration with valid data | 1. Navigate to registration page<br>2. Enter valid username, email, password, and confirm password<br>3. Click "Register" button | The system should create a new user account and redirect to homepage. A registration email should be sent to the registered email address and a welcome notification should be available to the user. | 28/03/25 | Jamil | **PASSED** | N/A | N/A  
Test Google login without registering | 1. Navigate to login page<br>2. Attempt to login with Google with an unregistered email address<br> | The system should redirect the user to the register page with the email address pre-filled and present the message: "You must register before using Google login". | 28/03/25 | Jamil | **PASSED** | N/A | N/A
Test user registration with existing username | 1. Navigate to registration page<br>2. Enter a username that is already registered in the system<br>3. Fill out other fields correctly<br>4. Click "Register" button | The system should display an error message: "Username already taken" and prevent registration. | 28/03/25 | Jamil | **PASSED** | N/A | N/A |  
Test user registration with existing email | 1. Navigate to registration page<br>2. Enter an email that is already registered in the system<br>3. Fill out other fields correctly<br>4. Click "Register" button | The system should display an error message: "Email already taken" and prevent registration. | 28/03/25 | Jamil | **PASSED** | N/A | N/A |  
Test user registration with password mismatch | 1. Navigate to registration page<br>2. Enter valid username and email<br>3. Enter password and a different confirm password<br>4. Click "Register" button | The system should display an error message: "Passwords must match" and prevent registration. | 28/03/25 | Jamil | **PASSED** | N/A | N/A |  
Test user registration with invalid username | 1. Navigate to registration page<br>2. Enter valid password and email<br>3. Enter a username below 2 characters or above 16<br>4. Click "Register" button | The system should not allow submission. | 28/03/25 | Jamil | **PARTIAL** | | 
Test user registration with invalid email | 1. Navigate to registration page<br>2. Enter valid password and username<br>3. Enter a valid email address above 50 characters or an invalid email<br>4. Click "Register" button | The system should not allow submission for an email above 50 characters and should display an error message for an invalid email address: "Invalid email address.". | 28/03/25 | Jamil | **PARTIAL** | | 
Test user registration with weak password | 1. Navigate to registration page<br>2. Enter valid username and email<br>3. Enter a password and confirmation below 8 characters, above 24 characters, without an uppercase letter, without a number, and without a special character during different tests<br>4. Click "Register" button | The system should display an appropriate error message in each case: "Password must have at least one uppercase letter, one number, and one special character". Passwords below 8 characters and above 24 characters should not allow submission. | 28/03/25 | Jamil | **PASSED** | N/A | N/A 
Test login with valid credentials | 1. Navigate to login page<br>2. Enter valid registered email and password<br>3. Click "Login" button | The system should authenticate the user and redirect to the homepage. | 28/03/25 | Jamil | **PARTIAL** | | 
Test Google login with valid credentials | 1. Navigate to login page<br>2. Login with Google with a registered email address | The system should authenticate the user and redirect to the homepag. | 28/03/25 | Jamil | **PASSED** |  N/A | N/A
Test login with invalid credentials | 1. Navigate to login page<br>2. Enter valid email but incorrect password<br>3. Click "Login" button | The system should display an error message: "Failed login. 4 attempts remaining before your account is locked." and prevent login | 28/03/25 | Jamil | **PASSED** | N/A | N/A 
Test account locking | 1. Navigate to login page<br>2. Enter valid email but incorrect password<br>3. Click "Login" button<br>4. Repeat this 4 more times<br>5. Attempt to login again with the correct and incorrect password | The system should display an error message: "Account is temporarily locked. Try again in 14 minutes." and prevent login | 28/03/25 | Jamil | **PASSED** | N/A | N/A 
Test account unlocking | 1. Navigate to login page<br>2. Enter valid email and correct password for the account that was locked in the previous step after at least 15 minutes<br>3. Click "Login" button | The system should log the user in and redirect to the homepage. | 28/03/25 | Jamil | **PASSED** | N/A | N/A
Test locking reset | 1. Navigate to login page<br>2. Enter valid email but incorrect password<br>3. Click "Login" button<br>4. Repeat this 3 more times<br>5. Attempt to login again with the correct password<br>6.Logout<br>7. Attempt to login to the same account with an incorrect password<br>8. Repeat the above using Google login for stage 5 | The system should display an error message: "Failed login. 4 attempts remaining before your account is locked." and prevent login | 28/03/25 | Jamil | **PASSED** | N/A | N/A 
Test session persistence | 1. Login to the system<br>2. Navigate to different pages<br>3. Remain inactive for 5 minutes<br>4. Try to access the dashboard | The user should remain logged in and able to access protected pages without re-authentication. | 28/03/25 | Jamil | **PASSED** | N/A | N/A  
Test logout functionality | 1. Login to the system<br>2. Click on the "Logout" button<br>3. Try to access the dashboard without logging in again | The system should log the user out and redirect to the homepage. The dashboard and other protected pages or actions like bidding should be inaccessible when logged out. | 28/03/25 | Jamil | **PASSED** | N/A | N/A 
Test logged out access | 1. Log out of the system<br>2. Visit a live auction page<br>3. Visit the dashboard (/dashboard)<br>4. Login | Visiting privileged pages like the dashboard without logging in should redirect the user to the login page. Upon logging in, the user should be redirected back to the page they requested. The user should be shown a login link when visiting any live auction page. | 28/03/25 | Jamil | **PARTIAL** | | 

## ID2: Option to store customer's card details for quicker purchase process
**Description**: This requirement enables users to securely save their payment information for future transactions, streamlining the checkout process.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
Test not saving card details | 1. Login as a regular user with at least 2 unpaid auctions<br>2. Navigate to the dashboard and select an unpaid auction<br>3. Pay for the auction using the ["Card" payment method](https://docs.stripe.com/testing?locale=en-GB) without selecting "Save my payment information for future purchases"<br>4. Attempt to pay for another item as the same user | The system should not save card details and display the same card menu as the initial payment. | 28/03/25 | Jamil | **PASSED** | N/A | N/A 
Test saving card details | 1. Login as a regular user with at least 2 unpaid auctions<br>2. Navigate to the dashboard and select an unpaid auction<br>3. Pay for the auction using the ["Card" payment method](https://docs.stripe.com/testing?locale=en-GB) and select "Save my payment information for future purchases"<br>4. Attempt to pay for another item as the same user using the saved card | The system should save the card details, allowing you to use the same card to pay for the second auction. | 28/03/25 | Jamil | **PASSED** | N/A | N/A
Test overwriting saved card | 1. Login as a user with a saved card and at least 2 unpaid auctions<br>2. Navigate to the dashboard and select an unpaid auction<br>3. Pay for the auction using the ["Card" payment method](https://docs.stripe.com/testing?locale=en-GB), do not use the saved card, enter a different card number, and select "Save my payment information for future purchases"<br>4. Attempt to pay for another item using the newly saved card | The system should save the new card details, allowing you to use the new card to pay for the second auction instead of the initially saved card. | 28/03/25 | Jamil | **PASSED** | N/A | N/A 
Test not overwriting saved card | 1. Login as a user with a saved card and at least 2 unpaid auctions<br>2. Navigate to the dashboard and select an unpaid auction<br>3. Pay for the auction using the ["Card" payment method](https://docs.stripe.com/testing?locale=en-GB), do not use the saved card, enter a different card number, and do not select "Save my payment information for future purchases"<br>4. Attempt to pay for another item | The system should retain the initially saved card details, allowing you to use the old card to pay for the second auction instead of the most recently used card. | 28/03/25 | Jamil | **PASSED** | N/A | N/A 

## ID4: Upload item to be auctioned – allowing different duration options (maximum 5 days) and minimum price
**Description**: This requirement allows users to create new auction listings with configurable durations and reserve prices, enforcing business rules about auction timing and pricing.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
| Test for future start time | Create an auction with a start time in the past | The app should reject the auction with a validation error "Auction start time must be in the future." |           |        |        |              |             |
| Test for scheduled auctions | Create an auction that is scheduled to start in more than 5 days | The app should reject the auction with a validation error "Auctions can only be scheduled up to 5 days in advance." |           |        |        |              |             |
| Test auction minimum duration | Create an auction with a duration of less than 1 hour | The app should reject the auction with a validation error "Auctions must last for at least 1 hour." |           |        |        |              |             |
| Test auction maximum duration | Create an auction with a duration of more than 5 days | The app should reject the auction with a validation error "Auction duration cannot be longer than 5 days." |           |        |        |              |             |
| Test auction ends after it starts | Create an auction with a start date after the end date | The app should reject the auction with a validation error "Auction end must occur after auction start time." |           |        |        |              |             |
| Test successful auction creation | Create an auction with all valid data | The auction should create the auction successfully with the message: "Auction created successfully!" |           |        |        |              |             |

## ID5: View the current items being auctioned and the time left
**Description**: This requirement allows users to browse active auctions and view remaining time for each auction item.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID6: User can search for specific types of items
**Description**: This requirement enables users to search and filter auction items by various criteria such as category, name, or other attributes.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID7: Handle card payment for successful bids (simulated)
**Description**: This requirement covers the payment processing functionality for winning bidders, simulating card transactions securely.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID8: Send confirmation via email if the user won the item
**Description**: This requirement ensures that winning bidders receive automated email notifications confirming their successful purchase.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID9: Store winning bid confirmation and display on demand
**Description**: This requirement allows the system to maintain records of successful bids and provides users with access to their auction win history.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID10: Notify user if they have been outbid, if they won, or if the auction ended
**Description**: This requirement covers the notification system for auction participants, alerting them of relevant status changes in auctions they're participating in.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID11: Automatically update the countdown timer of the auction item in real time
**Description**: This requirement ensures that auction time remaining displays are dynamically updated without requiring page refreshes.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID12: Be able to watch an auction and easily locate the auction later
**Description**: This requirement allows users to bookmark or follow specific auctions of interest for quick access and monitoring.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID13: User can submit an 'Authenticate item request' before auctioning it
**Description**: This requirement enables sellers to request professional authentication of their items before listing them for auction.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID14: Manager can allocate an item to an expert (based on their expertise and the category)
**Description**: This requirement allows managers to assign authentication requests to appropriate subject matter experts based on item categories.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
| Test manager is shown when an expert’s expertise matches the item category | 1. Login as a manager. <br>2. Navigate to the dashboard page and click the authentication requests tab. <br>3. Select an expert under the assign expert column using the dropdown who matches the category expertise shown. | If the expert’s expertise matches the item category, a green "Expert" label with a tick should be shown to the right of the dropdown. If it doesn't match, a red "No Expertise" label with a cross should be shown instead. | 28/03/25 | Laurence | PASSED | N/A | |
| Test manager can select an expert to assign for authentication | 1. Login as a manager. <br>2. Navigate to the dashboard page and click the authentication requests tab. <br>3. Select an expert using the dropdown selector. <br>4. Attempt to assign the authentication request to the expert by clicking the assign button. | If the expert has any period of availability before the last 3 hours of the auction, they should be successfully assigned to the request. This will be indicated by a window alert stating "Expert assigned successfully". If they don't have availability, a window alert stating "Expert is not available at any time before the last 3 hours of the auction" will pop up and the assignment won't go through. | 28/03/25 | Laurence | PASSED | N/A | |
| Test manager is shown the availability of the expert to be assigned | 1. Login as a manager. <br>2. Navigate to the dashboard page and click the authentication requests tab. <br>3. Select an expert under the assign expert column using the dropdown. | If the selected expert is available today, "Currently available" will be shown to the left of the assign button. If the expert is not available today, "Not available today" will be shown instead. | 28/03/25 | Laurence | PASSED | N/A | |

## ID15: Manager can search the list of experts and filter them based on category/items/expertise of the item
**Description**: This requirement provides managers with tools to find appropriate experts using various search and filter criteria.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
| Test manager can filter experts by expertise | 1. Log in with manager credentials. <br>2. Navigate to dashboard. <br>3. Under the Users tab, click the "Expert Availability Overview" button. <br>4. Use the dropdown to select an item category. | The availability calendar will only render the experts with the matching category expertise. | 28/03/25 | Laurence | PASSED | N/A | |

## ID16: Optional: use an AI algorithm to choose the best suitable expert using the information provided
**Description**: This requirement implements an intelligent system to automatically match authentication requests with the most qualified available experts.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
| Test AI recommends expert with matching category expertise AND availability first | 1. Populate site with multiple experts matching the category expertise of an outstanding authentication request. <br>2. Give one expert availability at least 3 hours before the auction end date. <br>3. Give the remaining experts no availability before the auction end date. <br>4. Login using manager credentials. <br>5. Navigate to the dashboard and click the authentication requests tab. <br>6. Click auto assign under the recommended expert column. | The AI should recommend the expert who has both matching category expertise and availability at least 3 hours before the auction end date. The system should prioritize this expert above others who don’t have availability. | 28/03/25 | Laurence | PASSED | N/A | |
| Test AI prioritises recommending available experts with no expertise, over unavailable experts with matching category expertise | 1. Populate site with experts who match the category expertise of an outstanding authentication request, but give them no availability for the listing duration. <br>2. Give one expert some availability at least 3 hours before the auction end date, but ensure they do not have the category expertise. <br>3. Login using manager credentials. <br>4. Navigate to the dashboard and click the authentication requests tab. <br>5. Click auto assign under the recommended expert column. | The AI should recommend the expert with some availability during the auction, over experts who have the matching expertise but no availability before the auction end date. | 28/03/25 | Laurence | PASSED | N/A | |
| Test AI chooses an expert who has some availability at least three hours before the auction end time when there are no experts available today | 1. Populate the site with experts who are not available today, but have some availability at least 3 hours before the auction end date of an outstanding authentication request. <br>2. Login using manager credentials. <br>3. Navigate to the dashboard and click the authentication requests tab. <br>4. Click auto assign under the recommended expert column. | The AI should recommend the expert who has availability at least three hours before the auction end date, despite no experts being available today. The system should prioritize this expert based on future availability. | 28/03/25 | Laurence | PASSED |  | N/A |
| Test AI makes no recommendation if no experts have any availability at least three hours before the auction end time | 1. Populate the site with experts who have no availability for the duration of the auction to be authenticated. <br>2. Login using manager credentials. <br>3. Navigate to the dashboard and click the authentication requests tab. <br>4. Observe the recommendation next to the relevant pending request. | The AI should not make any recommendation, and the system should display a message stating there are "No available experts" under the recommended expert column. | 28/03/25 | Laurence | FAILED |  | |

## ID17: Expert is notified of an item to be reviewed
**Description**: This requirement ensures that experts receive timely notifications when items are assigned to them for authentication.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
| Test expert receives a notification to authenticate an item | 1. Sign in with manager credentials. <br>2. Assign an outstanding authentication request to an expert. <br>3. Sign out, and sign in as the expert that has been assigned. <br>4. Click the bell icon at the top right of the page. | The notifications panel should open with a message stating "You have been assigned to authenticate <listing title>" | 28/03/25 | Laurence | PASSED | N/A | |
| Test expert can review the listing to be authenticated from the notification | 1. Sign in with manager credentials. <br>2. Assign an outstanding authentication request to an expert. <br>3. Sign out, and sign in as the expert that has been assigned. <br>4. Click the bell icon at the top right of the page. <br>5. Click the notification text pertaining to the authentication assignment. | The site should load the page of the auction item that has been assigned to the expert | 28/03/25 | Laurence | PASSED | N/A | |

## ID18: Expert can open a dialogue with the user to request further information/images/proof
**Description**: This requirement enables direct communication between authentication experts and item owners to gather additional documentation.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
| Test expert open/initiate a chat with user | 1. Create an auction with an authentication request. <br>2. Sign in with expert credentials. <br>3. Navigate to the expert dashboard. <br>4. Click the review button. | The expert should be brought to a messaging page with the User, with an automated message shown from the expert in the chat history. | 28/03/25 | Laurence | PASSED | N/A | |
| Test expert can send and receive messages | 1. Sign in with expert credentials. <br>2. Navigate to the authentication request messages page. <br>3. Enter a message in the input box and click send message. <br>4. Sign in with the user credentials which requested authentication. <br>5. Navigate to the selling dashboard. <br>6. Click the "pending" label next to the relevant auction. <br>7. Enter a message in the input box and click send message. | Both messages should be shown in the chat history box. | 28/03/25 | Laurence | PASSED | N/A | |
| Test chat time ordering | 1. Sign in with expert credentials. <br>2. Navigate to the authentication request messages page. <br>3. Enter a message in the input box and click send message. <br>4. Sign in with the user credentials which requested authentication. <br>5. Navigate to the selling dashboard. <br>6. Click the "pending" label next to the relevant auction. <br>7. Enter a message in the input box and click send message. | The experts message should be shown at the top of the chat history, with the user message after it. Both should display a timestamp underneath the message pertaining to the minute/date the messages were sent. These should be ordered from oldest to newest. | 28/03/25 | Laurence | PASSED | N/A | |
| Test images can be sent | 1. Sign in with expert credentials. <br>2. Navigate to the authentication request messages page. <br>3. Enter a message in the input box. <br>4. Click the dash bordered box and select up to 5 images from the file selector. <br>5. Click the send message button. <br>6. Repeat steps using user credentials. | In the chat history there should be a message from the expert with the attached images, followed by a message from the user with attached images. | 28/03/25 | Laurence | PASSED | N/A | |

## ID19: Expert can approve or decline the items authenticity
**Description**: This requirement allows experts to provide definitive authentication decisions on items and record their findings.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
| Test expert can approve item authenticity | 1. Sign in with expert credentials with atleast one outstanding authentication request. <br>2. Navigate to the dashboard page. <br>3. Click the "Pending Authentications" tab. <br>4. Click on the "Review" button next to the item to be authenticated. <br>5. Click the green "Authenticate" button at the bottom of the page. <br>6. Click the green "Yes, authenticate" button in the window alert. | The site should redirect to the auction item page with a green "Authenticated" label below the auction title. The chat page will no longer accept messages between the expert and user. In the expert dashboard, the pending authentication item will be moved to the completed authentications tab with an "Authenticated" status label. | 28/03/25 | Laurence | PASSED | N/A | |
| Test expert can decline item authenticity | 1. Sign in with expert credentials with atleast one outstanding authentication request. <br>2. Navigate to the dashboard page. <br>3. Click the "Pending Authentications" tab. <br>4. Click on the "Review" button next to the item to be authenticated. <br>5. Click the red "Decline" button at the bottom of the page. <br>6. Click the red "Yes, decline" button in the window alert. | The site should redirect to the auction item page with a red "Authentication Declined" label below the auction title. The chat page will no longer accept messages between the expert and user. In the expert dashboard, the pending authentication item will be moved to the completed authentications tab with an "Declined" status label. | 28/03/25 | Laurence | PASSED | N/A | |

## ID20: Set a priority system: 1 - general user, 2 - expert, 3 - manager
**Description**: This requirement establishes a role-based permission hierarchy to control system access and functionality.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
Test role assignment for new user | 1. Register a new user account<br>2. Check user role in dashboard<br>3. Attempt to create an auction | The system should automatically assign "general user" (priority 1) to newly registered accounts, verified by being able to create auctions and seeing the user dashboard. | 29/03/25 | Jamil | **PASSED** | N/A | N/A 
Test general user permissions | 1. Login as a general user (e.g. alice@example.com)<br>2. Attempt to access expert availability settings (/expert/availability)<br>3. Attempt to access the manager expert schedule (/manager/expert-availability)<br>4. Attempt to create an auction (/create)<br>5. Check the dashboard<br>6. Attempt to bid on an auction | The system should deny access to expert and manager functions, redirecting to the homepage and displaying a message: "You are not authorised to access this page". The auction creation page should be unrestricted and the dashboard should be the general user dashboard with title "Dashboard". You should be able to bid on any auctions that are not your own. | 29/03/25 | Jamil | **PASSED** | N/A | N/A 
Test expert permissions | 1. Login as an expert (e.g. charlie@example.com)<br>2. Attempt to access expert availability settings (/expert/availability)<br>3. Attempt to access the manager expert schedule (/manager/expert-availability)<br>4. Attempt to create an auction (/create) <br>5. Check the dashboard<br>6. Attempt to bid on an auction | The system should deny access to general user and manager functions, redirecting to the homepage and displaying a message: "You are not authorised to access this page" or "Only general users can create auctions". The expert scheduling page should be unrestricted and the dashboard should be the expert dashboard with title "Expert Dashboard". There should be no links to creating an auction throughout the site and no option to bid on auctions in this view. | 29/03/25 | Jamil | **PASSED** | N/A | N/A 
Test manager permissions | 1. Login as an expert (e.g. diana@example.com)<br>2. Attempt to access expert availability settings (/expert/availability)<br>3. Attempt to access the manager expert schedule (/manager/expert-availability)<br>4. Attempt to create an auction (/create) <br>5. Check the dashboard<br>6. Attempt to bid on an auction | The system should deny access to general user and expert functions, redirecting to the homepage and displaying a message: "You are not authorised to access this page" or "Only general users can create auctions". The manager expert schedule should be unrestricted and the dashboard should be the manager dashboard with title "Management Dashboard". There should be no links to creating an auction throughout the site and no option to bid on auctions in this view. | 29/03/25 | Jamil | **PASSED** | N/A | N/A 
Test manager view of authentication messages | 1. Login as a manager (e.g. diana@example.com)<br>2. Click on any item on the homepage with an "Authenticated", "Authentication Pending", or "Declined" tag<br>3. Click the "Click to view authentication request" button | Managers should be able to view any authentication message log, but should not be able to add messages or authenticate items themselves. | 29/03/25 | Jamil | **PASSED** | N/A | N/A
Test expert view of authentication messages | 1. Login as an expert (e.g. charlie@example.com)<br>2. Click into any pending authentication in the dashboard<br>3. Return to the dashboard and click into any completed authentication<br>4. Go to the homepage and click on any item with an "Authenticated", "Authentication Pending", or "Declined" tag | Experts should only be able to view message logs for authentication requests that they have been assigned to, there should be no link to the authentication requests for other items. Clicking into a completed authentication should only show the message log. Clicking into a pending authentication should allow the expert to "Authenticate", "Decline", or "Reassign" an authentication request. | 29/03/25 | Jamil | **PASSED** | N/A | N/A

## ID21: Expert: have a minimal version of the manager interface
**Description**: This requirement provides experts with a limited subset of management functionality needed for their specific responsibilities.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
| Test expert can review/modify their expertise | 1. Sign in with expert credentials. <br>2. Click the dashboard button at the top right of the page. <br>3. Under the modify expertise section, toggle off 2 checkboxes, and toggle on 2 others. <br>4. Click the save changes button. | The category labels under the "Current Expertise" section will now feature the newly checked categories, and omit the unchecked ones in the expertise list. | 28/03/25 | Laurence | PASSED | N/A | |
| Test expert can see their pending authentications | 1. Sign in with expert credentials. <br>2. Click the dashboard button at the top right of the page. <br>3. Select the "Pending Authentications" tab. | A list of all outstanding authentication requests associated with the expert will be shown. | 28/03/25 | Laurence | PASSED | N/A | |
| Test expert can see their authentication history | 1. Sign in with expert credentials. <br>2. Click the dashboard button at the top right of the page. <br>3. Select the "Completed Authentications" tab. | A list of all completed authentication requests associated with the expert will be shown. | 28/03/25 | Laurence | PASSED | N/A | |

## ID22: Expert can choose time periods when they are available/unavailable
**Description**: This requirement allows authentication experts to set their availability schedule in the system.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
| Test expert can set availability | 1. Sign in with expert credentials. <br>2. Click the username dropdown in the top right of the page. <br>3. Click "Update Availability". <br>4. Select available times from the respective dropdowns. <br>5. Select "Available" in the status dropdowns for some dates. <br>6. Click "Save Availability". | A success message stating "Availability updated successfully" will appear at the top of the page. | 28/03/25 | Laurence | PASSED | N/A | |
| Test expert can remove availability | 1. Sign in with expert credentials. <br>2. Click the username dropdown in the top right of the page. <br>3. Click "Update Availability". <br>4. Select "Unavailable" in the status dropdowns for some dates. <br>5. Click "Save Availability". | A success message stating "Availability updated successfully" will appear at the top of the page. For the updated date, the input boxes for the start and end times will be disabled and coloured dark grey. | 28/03/25 | Laurence | PASSED | N/A | |
| Test expert cannot modify availability history | 1. Sign in with expert credentials. <br>2. Click the username dropdown in the top right of the page. <br>3. Click "Update Availability". <br>4. Attempt to alter dropdown inputs for past dates. | The inputs for past dates should be disabled, indicated by dark grey colouring which prevents any input. | 28/03/25 | Laurence | PASSED | N/A | |

## ID23: Manager can view a list of currently available experts
**Description**: This requirement enables managers to identify which experts are currently available for authentication requests.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
| Test all users and experts are shown on the dashboard | 1. Sign in with manager credentials. <br>2. Navigate to the dashboard. <br>3. Select the Users tab. <br>4. Click the filter dropdown next to the search input field and select the "All roles" filter. | All basic users and experts should be listed under the User Roles Management section. Information for each user such as email, sign up date and role should be shown in each row. | 28/03/25 | Laurence | PASSED | N/A | |
| Test manager can filter dashboard to show only expert users | 1. Sign in with manager credentials. <br>2. Navigate to the dashboard. <br>3. Select the Users tab. <br>4. Click the filter dropdown next to the search input field and select the "Experts" user role filter. | All experts should be listed under the User Roles Management section. Information such as email, sign up date and role should be shown for each expert. | 28/03/25 | Laurence | PASSED | N/A | |
| Test manager can filter experts by availability | 1. Log in with manager credentials. <br>2. Navigate to dashboard. <br>3. Under the Users tab, click the "Expert Availability Overview" button. <br>4. Click the "Show only currently available experts" button. | The calendar will only render experts with same day availability. | 28/03/25 | Laurence | FAILED |  | |

## ID24: Manager can configure the percentage costs for posting the items
**Description**: This requirement allows managers to set and adjust fee structures for auction listings.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
Test access fee configuration | 1. Login as a manager (e.g. diana@example.com)<br>2. Navigate to the admin dashboard<br>3. Click the "Configuration" tab (named "Config" on mobile) | The system should display the fee configuration section with current percentage values. Default values are 1.0% for "Base Platform Fee", 5.0% for "Authenticated Item Fee", and 5 days for "Maximum Auction Duration" - reset on database restart. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test updating base fee | 1. Login as a general user with at least one unpaid unathenticated auction<br>2. Complete payment for the auction and log out<br>3. Login as a manager (e.g. diana@example.com) and visit the dashboard<br>4. Visit the "Statistics" tab and make note of the "Paid Revenue", "Comission Income" and related commission percentage<br>5. Change the "Base Platform Fee" to a valid value like 12.34% in the "Configuration" tab<br>6. Click "Update"<br>7. Click on the "Statistics" tab and note down the values now<br>8. Log out<br>9. Login as a general user<br>10. Visit the auction creation page and attempt to create an auction | The system should update the base fee to 12.34% immediately in the manager dashboard view. All statistics should be indentical to what they were prior to the update since the fee change is not retroactive. In the user view, the new fee should be displayed in red above the create auction button. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test updating authenticated fee | 1. Login as a general user with at least one unpaid athenticated auction<br>2. Complete payment for the auction and log out<br>3. Login as a manager (e.g. diana@example.com) and visit the dashboard<br>4. Visit the "Statistics" tab and make note of the "Paid Revenue", "Comission Income" and related commission percentage<br>5. Change the "Authenticated Item Fee" to a valid value like 23.45%<br>6. Click "Update"<br>7. Click on the "Statistics" tab and note down the values now<br>8. Log out<br>9. Login as a general user<br>10. Visit the auction creation page and attempt to create an auction with the "Authenticate Item" checkbox ticked | The system should update the authenticated item fee to 23.45% immediately in the manager dashboard view. All statistics should be indentical to what they were prior to the update since the fee change is not retroactive. In the user view, the new fee should be displayed to the user in a confirmation box before allowing auction creation. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test updating max duration | 1. Login as a manager (e.g. diana@example.com) and visit the configuration menu in the dashboard<br>2. Change the maximum auction duration to a valid value like 20 days<br>3. Click "Update"<br>4. Log out<br>5. Login as a general user<br>5. Visit the auction creation page and attempt to create an auction with a duration of 21 days<br>6. Attempt to create an auction with a duration of 20 days | The system should update the maximum auction duration to 20 days immediately in the manager dashboard view. The user should be able to create an auction with a duration of 20 days. When attempting to create an auction with duration over 20 days, an error should be displayed: "Auction duration cannot be longer than 20 days". | 13/04/25 | Jamil | **PASSED** | N/A | N/A 
Test non-numeric inputs | 1. Login as a manager (e.g. diana@example.com) and visit the configuration menu in the dashboard<br>2. Make note of the initial values on the page<br>3. Attempt to change each field to a non-numeric value like "abc" in turn<br>4. Click "Update" for all fields<br>5. Refresh the page | The system should not allow any non-numeric character inputs and the update should not do anything. Refreshing the page should restore the initial values. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test invalid fees | 1. Login as a manager (e.g. diana@example.com) and visit the configuration menu in the dashboard<br>2. Make note of the initial values on the page<br>3. Attempt to each of the fees to a negative number like -1 <br>4. Click "Update" on the modified field<br>5. Repeat for changing the fee to a number above 100<br>6. Refresh the page | The system should not allow any negative fees or fees over 100, displaying the error: "Invalid fee: must be between 0 and 100". | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test invalid durations | 1. Login as a manager (e.g. diana@example.com) and visit the configuration menu in the dashboard<br>2. Make note of the initial values on the page<br>3. Attempt to change the duration to 0 and -1 in turn <br>4. Click "Update" on the modified field<br>5. Repeat for changing the fee to a number above 365<br>6. Refresh the page | The system should not allow any non-positive durations or those above 365 days, displaying the error: "Invalid auction duration: must be between 1 and 365 days". | 13/04/25 | Jamil | **PARTIAL** | N/A | N/A

## ID25: Manager has access to change priority setting of users
**Description**: This requirement enables managers to modify user roles and permission levels within the system.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
Test access user management | 1. Login as a manager (e.g. diana@example.com)<br>2. Navigate to the "Users" tab in the dashboard<br>3. Attempt to search for a username<br>4. Attempt to search for an email<br>5. Filter to only show users, then experts, then all roles<br>6. Apply a role filter and search simultaneously (i.e. search for "s" when "Users" is the dropdown selection) | The system should display a list of all users on page load. Searching should change the displayed users based on either username or email. The filter dropdown near the search bar should restrict the page to only display users of a particular role and this should reset once "All Roles" is selected. Searching and filtering should be possible simultaneously. No managers (including the current user) should be displayed on this page. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test changing priority (general user to expert) | 1. Apply the users filter near the search bar<br>2. Select any general user from the list whose account you have access to (e.g. alice@example.com)<br>3. Change "User" to "Expert" in the dropdown<br>4. Click "Update"<br>5. Change the filter by selecting "Experts" from the dropdown<br>6. Remove the filter by selecting "All Users"<br>7. Refresh the page | The system should change the user role to expert and move them from the filtered "Users" view to the filtered "Experts" view. This change should persist after refreshing the page. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test changing priority (general user to manager) | 1. Apply the users filter near the search bar<br>2. Select any general user from the list whose account you have access to (e.g. robert@example.com)<br>3. Change "User" to "Manager" in the dropdown<br>4. Click "Update"<br>5. Click "Cancel" on the confirmation<br>6. Repeat steps 2-4, but click "OK" on the popup this time<br>7. Change to the "Experts" filter <br>8. Refresh the page | Upon clicking "Cancel" on the confirmation, the system should take no action. Upon clicking "OK", the system should change the user role to manager and remove them from any view. This change should persist after refreshing the page. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test changing priority (expert to general user) | 1. Apply the experts filter near the search bar<br>2. Select any expert from the list whose account you have access to (e.g. charlie@example.com)<br>3. Change "Expert" to "User" in the dropdown<br>4. Click "Update"<br>5. Change the filter by selecting "Users" from the dropdown<br>6. Remove the filter by selecting "All Users"<br>7. Refresh the page | The system should change the user role to user and move them from the filtered "Experts" view to the filtered "Users" view. This change should persist after refreshing the page. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test changing priority (expert to manager) | 1. Apply the experts filter near the search bar<br>2. Select any expert from the list whose account you have access to (e.g. oliver@example.com)<br>3. Change "Expert" to "Manager" in the dropdown<br>4. Click "Update"<br>5. Click "Cancel" on the confirmation<br>6. Repeat steps 2-4, but click "OK" on the popup this time<br>7. Change to the "Users" filter <br>8. Refresh the page | Upon clicking "Cancel" on the confirmation, the system should take no action. Upon clicking "OK", the system should change the user role to manager and remove them from any view. This change should persist after refreshing the page. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test role change applied (general user to expert) | 1. Login as a general user whose role has been changed to expert (e.g. alice@example.com)<br>2. Check that a new notification is present: "Your role has been updated from User to Expert"<br>3. If possible, access the user's email account and check for a role modification email<br>4. Attempt to access the expert availability settings (/expert/availability)<br>5. Attempt to access the manager expert schedule (/manager/expert-availability)<br>6. Attempt to create an auction (/create) <br>7. Check the dashboard<br>8. Attempt to bid on an auction | The system should allow access to expert functions and deny access to general user and manager functions, redirecting to the homepage and displaying a message: "You are not authorised to access this page" or "Only general users can create auctions". The expert scheduling page should be unrestricted and the dashboard should be the expert dashboard with title "Expert Dashboard". There should be no links to creating an auction throughout the site and no option to bid on auctions in this view. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test role change applied (general user to manager) | 1. Login as a general user whose role has been changed to manager (e.g. robert@example.com)<br>2. Check that a new notification is present: "Your role has been updated from User to Manager"<br>3. If possible, access the user's email account and check for a role modification email<br>4. Attempt to access the expert availability settings (/expert/availability)<br>5. Attempt to access the manager expert schedule (/manager/expert-availability)<br>6. Attempt to create an auction (/create) <br>7. Check the dashboard<br>8. Attempt to bid on an auction | The system should allow access to manager functions and deny access to general user and expert functions, redirecting to the homepage and displaying a message: "You are not authorised to access this page" or "Only general users can create auctions". The manager expert view should be unrestricted and the dashboard should be the manager dashboard with title "Management Dashboard". There should be no links to creating an auction throughout the site and no option to bid on auctions in this view. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test role change applied (expert to general user) | 1. Login as an expert whose role has been changed to general user (e.g. charlie@example.com)<br>2. Check that a new notification is present: "Your role has been updated from Expert to User"<br>3. If possible, access the user's email account and check for a role modification email<br>4. Attempt to access the expert availability settings (/expert/availability)<br>5. Attempt to access the manager expert schedule (/manager/expert-availability)<br>6. Attempt to create an auction (/create) <br>7. Check the dashboard<br>8. Attempt to bid on an auction | The system should deny access to expert and manager functions, redirecting to the homepage and displaying a message: "You are not authorised to access this page". The auction creation page should be unrestricted and the dashboard should be the general user dashboard with title "Dashboard". You should be able to bid on any auctions that are not your own. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test role change applied (expert to manager) | 1. Login as an expert whose role has been changed to manager (e.g. oliver@example.com)<br>2. Check that a new notification is present: "Your role has been updated from Expert to Manager"<br>3. If possible, access the user's email account and check for a role modification email<br>4. Attempt to access the expert availability settings (/expert/availability)<br>5. Attempt to access the manager expert schedule (/manager/expert-availability)<br>6. Attempt to create an auction (/create) <br>7. Check the dashboard<br>8. Attempt to bid on an auction | The system should allow access to manager functions and deny access to general user and expert functions, redirecting to the homepage and displaying a message: "You are not authorised to access this page" or "Only general users can create auctions". The manager expert view should be unrestricted and the dashboard should be the manager dashboard with title "Management Dashboard". There should be no links to creating an auction throughout the site and no option to bid on auctions in this view. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test changing back roles | 1. Login as an expert (e.g. diana@example.com)<br>2. Go to the users dashboard view<br>3. Pick an expert and change them to a user (e.g. emma@example.com)<br>4. Change that same individual back to an expert again<br>4. Logout and log in as the expert you modified (emma@example.com)<br>5. Check the notifications<br>6. Attempt to access the expert availability settings (/expert/availability)<br>7. Attempt to access the manager expert schedule (/manager/expert-availability)<br>8. Attempt to create an auction (/create) <br>9. Check the dashboard<br>10. Attempt to bid on an auction<br>11. Repeat steps 1-10 by modifying a user's role to expert and back again in step 3 (e.g. kevin@example.com) | The net result to the user should be no change in their role. The user should receive 2 notifications with the final role change above the initial role change. | 13/04/25 | Jamil | **PASSED** | N/A | N/A

## ID26: Manager: View weekly costs for auction site
**Description**: This requirement provides managers with reports on the income of the auction platform.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
Test access statistics | 1. Login as a manager (e.g. diana@example.com)<br>2. Count the number of live auctions on the homepage<br>3. Change the homepage filter to "Ended Auctions" and sum up the total price for all complete auctions with at least 1 bid<br>4. Click on the dashboard and select the "Statistics" tab<br>5. Check the number of "Active Auctions" matches the number of live auctions<br>6. Check that the "Projected Revenue" matches the calculated revenue<br>7. Check that the number of ended auctions in the "Paid Auctions" pane matches what was seen on the homepage | The system should calculate revenue properly and display the correct number of active auctions. It should also display total users, number of paid auctions out of completed auctions, paid revenue, and commission income as well as average commission percentage. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update statistics | 1. Login as a manager (e.g. diana@example.com)<br>2. Navigate to the "Statistics" tab in the dashboard<br>3. Take note of the current statistics values<br>4. Log out<br>5. Log in as a general user with at least 1 unpaid auction (e.g. alice@example.com)<br>6. Pay for an authenticated auction in the dashboard<br>7. Log out<br>8. Log back in as a manager and return to the statistics page<br>9. Check that the "Paid Auctions", "Paid Revenue", and "Commission Income" panes have updated appropriately<br>10. Repeat steps 4-9 for an unathenticated auction, ensuring that the commission income % changes as expected when paying for authenticated and unauthenticated items | The system should update the management statistics upon auction payment following a page refresh. | 13/04/25 | Jamil | **PASSED** | N/A | N/A

## ID27: Manager: plot weekly income graphically
**Description**: This requirement enables visual representation of auction site income through graphical reports.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
Test access graphs | 1. Login as a manager (e.g. diana@example.com)<br>2. Click on the dashboard and select the "Statistics" tab<br>3. Check that a graph is visible on the bottom of the page<br>4. Try clicking each of the 3 checkboxes for "Time Period" in turn<br>5. Change the "Revenue Type" to "Paid"<br>6. Ensure that the graphical values match up with the statistics panes above | The system should display the revenue on a graph. There should be toggles for time period allowing filtering between the current week, current month, or last 6 months. The manager should be able to select between projected revenue and paid revenue which distinguishes between all revenue from completed auctions versus revenue from only auctions that have been paid for. The graph should match the statistics panels. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update statistics | 1. Login as a manager (e.g. diana@example.com)<br>2. Navigate to the "Statistics" tab in the dashboard<br>3. Take note of the current statistics graph<br>4. Log out<br>5. Log in as a general user with at least 1 unpaid auction (e.g. alice@example.com)<br>6. Pay for an authenticated auction in the dashboard<br>7. Log out<br>8. Log back in as a manager and return to the statistics page<br>9. Check that the graph values have updated appropriately<br>10. Ensure the graphical values match up with the statistics panes above | The system should update the statistics graphs upon auction payment following a page refresh. The graph should match the statistics panels.  | 13/04/25 | Jamil | **PASSED** | N/A | N/A

## ID28: All users can update their information
**Description**: This requirement allows all system users to modify their account information.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
Test access update page | 1. Login as any general user (e.g. alice@example.com)<br>2. Click on your username then click "Update Profile"<br>3. Check that the page is accessible and displays the current user information for the "Username" and "Email" tabs<br>4. Logout<br>5. Repeat steps 1-3 for an expert (e.g. charlie@example.com) and a manager (e.g diana@example.com) | The system should display 3 tabs allowing for changing username, email, or password. The page should be accessible at /update-user for all user roles. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update valid username | 1. Login as any user and navigate to the update page<br>2. Change the username to a new value<br>3. Enter the user's password<br>4. Click "Update Username"<br> | The system should update the username and refresh the page. The new username should appear in the navbar alongside a banner stating: "Username updated successfully". | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update taken username | 1. Login as any user and navigate to the update page<br>2. Change the username to a taken username (e.g. "charlie")<br>3. Enter the user's password<br>4. Click "Update Username"<br> | The system should not update the username and should refresh the page with a banner stating: "Username already taken". | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update current username | 1. Login as any user and navigate to the update page<br>2. Change the username to the current user's username<br>3. Enter the user's password<br>4. Click "Update Username"<br> | The system should not update the username and should refresh the page with a banner stating: "New username must be different to the current username". | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update wrong length username | 1. Login as any user and navigate to the update page<br>2. Change the username to an empty input field<br>3. Enter the user's password<br>4. Click "Update Username"<br>5. Attempt to enter a 1 character username<br>6. Click "Update Username"<br>7. Attempt to enter a username above 16 characters | The system should not allow for inputting above 16 character usernames. When a username below 2 characters is supplied, the system should not allow for submission. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update username with wrong password | 1. Login as any user and navigate to the update page<br>2. Change the username to a new value<br>3. Enter the user's password with an incorrect character<br>4. Click "Update Username"<br> | The system should not update the username and should refresh the page with a banner stating: "Incorrect current password". | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update valid email | 1. Login as any user and navigate to the update page<br>2. Change the email address to a new value<br>3. Enter the user's password<br>4. Click "Update Email"<br>5. Log out and attempt to log back in with the new email<br>6. Log out and attempt to log back in with the old email | The system should update the email address and refresh the page with a banner stating: "Email updated successfully". Logging in with the new email should work, but attempting to use the old email should display the banner: "This user account does not exist. Please create a new account". | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update taken email | 1. Login as any user and navigate to the update page<br>2. Change the email to a taken email address (e.g. "charlie@example.com")<br>3. Enter the user's password<br>4. Click "Update Email"<br> | The system should not update the email and should refresh the page with a banner stating: "Email already taken". | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update current email | 1. Login as any user and navigate to the update page<br>2. Change the email to the current user's email<br>3. Enter the user's password<br>4. Click "Update Email"<br> | The system should not update the email and should refresh the page with a banner stating: "New email must be different to current email". | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update wrong length email | 1. Login as any user and navigate to the update page<br>2. Change the email to an empty input field<br>3. Enter the user's password<br>4. Click "Update Email"<br>5. Attempt to enter an email above 50 characters | The system should not allow for inputting above 50 character email addresses. When an empty email is supplied, the system should not allow for submission. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update invalid email | 1. Login as any user and navigate to the update page<br>2. Change the email to an invalid email address (e.g. "alice")<br>3. Enter the user's password<br>4. Click "Update Email"<br> | The system should not update the email and should refresh the page with a message stating: "Invalid email address". | 13/04/25 | Jamil | **FAILED** |
Test update email with wrong password | 1. Login as any user and navigate to the update page<br>2. Change the email to a new value<br>3. Enter the user's password with an incorrect character<br>4. Click "Update Email"<br> | The system should not update the email and should refresh the page with a banner stating: "Incorrect current password". | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update valid password | 1. Login as any user and navigate to the update page<br>2. Enter the user's current password<br>3. Change the "New Password" to a valid original value (e.g. Pass@123)<br>4. Confirm the new password<br>5. Click "Update Password"<br>5. Attempt to log back in with the old password<br>6. Log in with the new password | The system should update the password and redirect the user to the login page with banners stating: "Password updated successfully. Please log in with your updated password". Logging in with the old password should no longer work. | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update current password | 1. Login as any user and navigate to the update page<br>2. Enter the user's current password<br>3. Change the "New Password" to the current password<br>4. Confirm the new password<br>5. Click "Update Password"| The system should not update the password and should refresh the page with a banner stating: "New password must be different to your current password".  | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update wrong length password | 1. Login as any user and navigate to the update page<br>2. Enter the user's current password<br>3. Change the "New Password" to an empty input field<br>4. Confirm the new password<br>5. Click "Update Password"<br>6. Attempt to enter a single character password<br>7. Confirm the new password<br>8. Click "Update Password"<br>9. Attempt to enter a password above 24 characters<br>10. Attempt to confirm the new password | The system should not allow for inputting above 24 character passwords or below 8 character passwords. When an empty password is supplied, the system should not allow for submission. | 13/04/25 | Jamil | **FAILED** | N/A | N/A
Test update invalid password |  1. Login as any user and navigate to the update page<br>2. Enter the user's current password<br>3. Change the "New Password" to an 8 character password without an uppercase character<br>4. Confirm the new password<br>5. Click "Update Password"<br>6. Change the "New Password" to an 8 character password without a number<br>7. Confirm the new password<br>8. Click "Update Password"<br>9. Change the "New Password" to an 8 character password without a special character<br>10. Confirm the new password<br>11. Click "Update Password" | The system should not modify the saved password and present the warning message: "Password must have at least one uppercase letter, one number, and one special character" | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update password with wrong current password | 1. Login as any user and navigate to the update page<br>2. Enter the user's current password with an additional character<br>3. Change the "New Password" to a valid original password (e.g. Pass@123)<br>4. Confirm the new password<br>5. Click "Update Password" | The system should not modify the saved password and error banner: "Incorrect current password" | 13/04/25 | Jamil | **PASSED** | N/A | N/A
Test update password with wrong confirmation | 1. Login as any user and navigate to the update page<br>2. Enter the user's current password<br>3. Change the "New Password" to a valid original password (e.g. Pass@123)<br>4. Confirm the new password and add an additional character<br>5. Click "Update Password" | The system should not modify the saved password and warning message: "Passwords must match" | 13/04/25 | Jamil | **PASSED** | N/A | N/A

## ID29: Support usage by multiple clients simultaneously
**Description**: This requirement ensures the system can handle concurrent users.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Status | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|---------------|-------------|
|        |             |                  |           |        |        |               |             |

