# Functional Requirements Testing Tables

## Overview

This document provides instructions for conducting functional testing of the auction platform. Functional testing focuses on verifying that each feature operates according to its requirements. Each tester is assigned specific functional requirements to test thoroughly.

## How to Complete the Testing Tables

### Table Structure
Each functional requirement has its own testing table with the following columns - see ID4 for a sample table:
- **Method**: Name of the test case
- **Description**: Steps to execute the test
- **Expected Outcome**: What should happen if the system is working correctly
- **Test Date**: When the test was performed
- **Tester**: Name of person who conducted the test
- **Status**: Current status of the test (see status values below)
- **Retest Notes**: Documentation of fixes and observations from retesting
- **Retest Date**: When retesting was performed after a fix

### Status Values
Use the following values in the Status column:
- **Passed**: The feature functions exactly as specified in the requirements
- **Failed**: The feature does not function as specified or produces errors
- **Partial**: Some aspects pass while others fail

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
   - Update the **Retest Notes** with the new status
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

### Tester 1: User Account Management & System Performance
**Focus Area**: User authentication, account management, and system scalability

| ID | Requirement |
|----|-------------|
| 1 | Support user accounts and user login |
| 2 | Option to store customer's card details for quicker purchase process |
| 20 | Set a priority system: 1 - general user, 2 - expert, 3 - manager |
| 28 | All users can update their information |
| 29 | Support usage by multiple clients simultaneously |

### Tester 2: Auction Creation & Management
**Focus Area**: Core auction listing functionality and item management

| ID | Requirement |
|----|-------------|
| 4 | Upload item to be auctioned – allowing different duration options and minimum price |
| 5 | View the current items being auctioned and the time left |
| 11 | Automatically update the countdown timer of the auction item in real time |
| 13 | User can submit an 'Authenticate item request' before auctioning it |
| 12 | Be able to watch an auction and easily locate the auction later |

### Tester 3: Auction Participation & Notifications
**Focus Area**: Bidding process, payments, and user notifications

| ID | Requirement |
|----|-------------|
| 6 | User can search for specific types of items |
| 7 | Handle card payment for successful bids (simulated) |
| 8 | Send confirmation via email if the user won the item |
| 9 | Store winning bid confirmation and display on demand |
| 10 | Notify user if they have been outbid, if they won, or if the auction ended |

### Tester 4: Authentication System (Expert Assignment)
**Focus Area**: Authentication workflow and expert assignment

| ID | Requirement |
|----|-------------|
| 14 | Manager can allocate an item to an expert (based on their expertise and the category) |
| 15 | Manager can search the list of experts and filter them based on category/items/expertise |
| 16 | Optional: use an AI algorithm to choose the best suitable expert |
| 17 | Expert is notified of an item to be reviewed |
| 23 | Manager can view a list of currently available experts |

### Tester 5: Authentication System (Expert Functions)
**Focus Area**: Expert interface and authentication decision process

| ID | Requirement |
|----|-------------|
| 18 | Expert can open a dialogue with the user to request further information/images/proof |
| 19 | Expert can approve or decline the items authenticity |
| 21 | Expert: have a minimal version of the manager interface |
| 22 | Expert can choose time periods when they are available/unavailable |

### Tester 6: Administrative Functions
**Focus Area**: Financial management and system administration

| ID | Requirement |
|----|-------------|
| 24 | Manager can configure the percentage costs for posting the items |
| 25 | Manager has access to change priority setting of users |
| 26 | Manager: View weekly costs for auction site |
| 27 | Manager: plot weekly income graphically |


## ID1: Support user accounts and user login
**Description**: This requirement covers the functionality for users to create accounts, log in to the system, and manage their authentication state.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID2: Option to store customer's card details for quicker purchase process
**Description**: This requirement enables users to securely save their payment information for future transactions, streamlining the checkout process.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID4: Upload item to be auctioned – allowing different duration options (maximum 5 days) and minimum price
**Description**: This requirement allows users to create new auction listings with configurable durations and reserve prices, enforcing business rules about auction timing and pricing.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
| Test for future start time | Create an auction with a start time in the past | The app should reject the auction with a validation error "Auction start time must be in the future." |           |        |        |              |             |
| Test for scheduled auctions | Create an auction that is scheduled to start in more than 5 days | The app should reject the auction with a validation error "Auctions can only be scheduled up to 5 days in advance." |           |        |        |              |             |
| Test auction minimum duration | Create an auction with a duration of less than 1 hour | The app should reject the auction with a validation error "Auctions must last for at least 1 hour." |           |        |        |              |             |
| Test auction maximum duration | Create an auction with a duration of more than 5 days | The app should reject the auction with a validation error "Auction duration cannot be longer than 5 days." |           |        |        |              |             |
| Test auction ends after it starts | Create an auction with a start date after the end date | The app should reject the auction with a validation error "Auction end must occur after auction start time." |           |        |        |              |             |
| Test successful auction creation | Create an auction with all valid data | The auction should create the auction successfully with the message: "Auction created successfully!" |           |        |        |              |             |

## ID5: View the current items being auctioned and the time left
**Description**: This requirement allows users to browse active auctions and view remaining time for each auction item.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID6: User can search for specific types of items
**Description**: This requirement enables users to search and filter auction items by various criteria such as category, name, or other attributes.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID7: Handle card payment for successful bids (simulated)
**Description**: This requirement covers the payment processing functionality for winning bidders, simulating card transactions securely.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID8: Send confirmation via email if the user won the item
**Description**: This requirement ensures that winning bidders receive automated email notifications confirming their successful purchase.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID9: Store winning bid confirmation and display on demand
**Description**: This requirement allows the system to maintain records of successful bids and provides users with access to their auction win history.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID10: Notify user if they have been outbid, if they won, or if the auction ended
**Description**: This requirement covers the notification system for auction participants, alerting them of relevant status changes in auctions they're participating in.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID11: Automatically update the countdown timer of the auction item in real time
**Description**: This requirement ensures that auction time remaining displays are dynamically updated without requiring page refreshes.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID12: Be able to watch an auction and easily locate the auction later
**Description**: This requirement allows users to bookmark or follow specific auctions of interest for quick access and monitoring.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID13: User can submit an 'Authenticate item request' before auctioning it
**Description**: This requirement enables sellers to request professional authentication of their items before listing them for auction.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID14: Manager can allocate an item to an expert (based on their expertise and the category)
**Description**: This requirement allows managers to assign authentication requests to appropriate subject matter experts based on item categories.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID15: Manager can search the list of experts and filter them based on category/items/expertise of the item
**Description**: This requirement provides managers with tools to find appropriate experts using various search and filter criteria.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID16: Optional: use an AI algorithm to choose the best suitable expert using the information provided
**Description**: This requirement implements an intelligent system to automatically match authentication requests with the most qualified available experts.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID17: Expert is notified of an item to be reviewed
**Description**: This requirement ensures that experts receive timely notifications when items are assigned to them for authentication.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID18: Expert can open a dialogue with the user to request further information/images/proof
**Description**: This requirement enables direct communication between authentication experts and item owners to gather additional documentation.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID19: Expert can approve or decline the items authenticity
**Description**: This requirement allows experts to provide definitive authentication decisions on items and record their findings.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID20: Set a priority system: 1 - general user, 2 - expert, 3 - manager
**Description**: This requirement establishes a role-based permission hierarchy to control system access and functionality.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID21: Expert: have a minimal version of the manager interface
**Description**: This requirement provides experts with a limited subset of management functionality needed for their specific responsibilities.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID22: Expert can choose time periods when they are available/unavailable
**Description**: This requirement allows authentication experts to set their availability schedule in the system.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID23: Manager can view a list of currently available experts
**Description**: This requirement enables managers to identify which experts are currently available for authentication requests.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID24: Manager can configure the percentage costs for posting the items
**Description**: This requirement allows managers to set and adjust fee structures for auction listings.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID25: Manager has access to change priority setting of users
**Description**: This requirement enables managers to modify user roles and permission levels within the system.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID26: Manager: View weekly costs for auction site
**Description**: This requirement provides managers with reports on the operational expenses of the auction platform.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID27: Manager: plot weekly income graphically
**Description**: This requirement enables visual representation of auction site revenue through graphical reports.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID28: All users can update their information
**Description**: This requirement allows all system users to modify their personal information, preferences, and account settings.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

## ID29: Support usage by multiple clients simultaneously
**Description**: This requirement ensures the system can handle concurrent users and maintain performance under normal load conditions.

| Method | Description | Expected Outcome | Test Date | Tester | Status | Retest Notes | Retest Date |
|--------|-------------|------------------|-----------|--------|--------|--------------|-------------|
|        |             |                  |           |        |        |              |             |

