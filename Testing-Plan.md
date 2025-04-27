This document outlines the comprehensive testing strategy implemented throughout the project. Our approach combined automated testing, manual code review, API testing, functional and non-functional testing, and customer testing to ensure a high-quality, robust application that meets all requirements and provides an excellent user experience.

## Table of Contents
1. [Automated Testing](#1-automated-testing)
2. [API Testing](#2-api-testing)
3. [Manual Code Review](#3-manual-code-review)
4. [Automated Deployment](#4-automated-deployment)
5. [Functional Testing](#5-functional-testing)
6. [Non-Functional Testing](#6-non-functional-testing)
7. [User Testing](#7-user-testing)

## 1. Automated Testing

All routes and critical functionality were tested using Pytest to ensure proper operation and to catch regression issues later in development.

### Methodology
- Unit tests for individual routes stored in the `tests` folder
- Includes tests for complex database interactions
- Code coverage and security vulnerability reporting to identify untested areas

### Issues Identified and Fixed
- Bidding race conditions on simultaneous bidding
- Managers and Experts allowed to create auctions
- Various improper error messages

## 2. API Testing

All API endpoints were tested using [Postman](https://www.postman.com) to verify correct functionality and error handling.

### Methodology
- Used Postman to verify JSON output on creation of each API endpoint
- Repeated testing when endpoints were modified
- Required obtaining appropriate headers (i.e. CSRF tokens, etc.) prior to testing

### Issues Identified and Fixed
- Unauthenticated users allowed to access restricted resources
- Incorrect return types in various JSON responses
- Improper inputs not handled appropriately in several endpoints

## 3. Manual Code Review

All code changes underwent thorough review before being merged into the main branch.

### Methodology
- Code author performs initial validation
- Peer review by at least one other experienced team member, typically Laurence, on pull requests
- Consistent coding standards enforcement

### Issues Identified and Fixed
- Manager graphs compared incorrect types - crashed the server
- Notifications not delivered properly
- Watch and unwatch features not working consistently

## 4. Automated Deployment

Following successful testing and code review, our CI/CD pipeline automatically handled deployment to production.

### Methodology
- Automated merge with the deployment branch when main is updated via a GitHub action
- Merge occurs automatically only if there are no conflicts between deployment and main
- Automatic deployment to [live environment](https://vintage-vault-aesv.onrender.com/) through GitHub integration with Render

### Benefits
- Reduced manual intervention
- Faster time-to-production for new features and bug fixes
- Automatic rollback capabilities if issues are detected

## 5. Functional Testing

We systematically tested all functional requirements to ensure proper operation according to the specification, documented thoroughly [here](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Functional-Tests).

### Methodology
- Feature-by-feature testing against acceptance criteria
- Edge case verification for all input fields
- Thorough instructions so tests can be repeated in the future

### Issues Identified and Fixed
- Inconsistent form inputs between login, register, and update forms
- Duplicate payments between multiple sessions were allowed if logged in concurrently
- AI expert assignment allowed assignment when no experts were available

## 6. Non-Functional Testing

We comprehensively tested the site's UI/UX, accessibility, responsive design, and spelling across different devices and browsers, documented thoroughly [here](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Non-Functional-Tests).

### Methodology
- Testing matrix covering multiple device/browser combinations
- Accessibility validation using WAVE and manual testing
- UI/UX consistency checks

### Issues Identified and Fixed
- Double scrollbar appeared on notifications

## 7. User Testing

External validation through user testing sessions to identify usability issues and gather improvement suggestions, documented thoroughly [here](https://github.com/COMP2913-24-25/comp2913-team17/wiki/User-Feedback).

### Methodology
- Created [feedback form](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Feedback-Form) to demo the application across structured testing scenarios
- [Collated feedback](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Feedback-Summary) from a variety of external participants
- Prioritised fixes based on impact, ease of changes, and remaining time

### Issues Identified and Fixed
- Flash label contrast was inappropriate
- Form requirements were sometimes unclear
- Bid button was too small