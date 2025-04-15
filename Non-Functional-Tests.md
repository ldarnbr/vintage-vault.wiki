# UI/UX and Accessibility Testing Assignments

## Testing Instructions

This document outlines the UI/UX, spelling, accessibility, and responsive design testing for our auction platform across different devices and browsers. Each tester is assigned a specific device and browser combination and is responsible for testing ALL pages of the site.

### How to Complete the Testing Table:
1. For each page, assess all four aspects: UI/UX, Spelling/Grammar, Responsive Design, and Accessibility
2. Use the following values in each cell:
   - **Pass**: Meets all requirements with no issues
   - **Minor**: Minor issues found but doesn't impact functionality
   - **Fail**: Critical issues that prevent use of the feature
3. Any tests that fail should be provided as a list and linked to as below (1 is a responsive design issue, 2 is a UI/UX, issue, 3 is an accessibility issue). Multiple problems can link to the same GitHub issue. Ideally you would include a screenshot of the issue in the bug report and there would only be one issue per page, encompassing all its problems, so check the issue tracker before creating a new issue.
4. Use these platforms to validate the pages:
   - https://wave.webaim.org/
   - https://validator.w3.org/
   - https://jigsaw.w3.org/css-validator/

### Example issues
1. [Screen overflows](https://github.com/COMP2913-24-25/comp2913-team17/issues/76)
2. [Payment button is invisible](https://github.com/COMP2913-24-25/comp2913-team17/issues/76)
3. [Authentication tag doesn't meet WCAG accessibility standards](https://github.com/COMP2913-24-25/comp2913-team17/issues/76)

### Testing Process:
1. Test each page in the assigned browser on your assigned device
2. Verify all interactive elements function correctly
3. Check responsive behaviour by resizing browser window (desktop) or rotating device (mobile/tablet)
4. Test accessibility using keyboard navigation and, if available, screen readers
5. Document all findings in the provided table
6. Report any critical issues through Whatsapp

## Testing Criteria

### Accessibility Testing Checklist

1. **Keyboard Navigation**
   - All functionality is accessible using keyboard only
   - Focus indicators are clearly visible
   - Tab order is logical

2. **Screen Reader Compatibility**
   - All content is accessible using screen readers
   - Images have appropriate alt text
   - Form fields have proper labels

3. **Colour Contrast**
   - Text has sufficient contrast with background
   - Colour is not the only means of conveying information

4. **Text Sizing**
   - Page is usable when text is resized up to 200%
   - No loss of content or functionality when zoomed

5. **Content Structure**
   - Proper heading hierarchy (H1, H2, etc.)
   - Landmarks/regions are used appropriately
   - Tables have proper headers

### UI/UX Testing Checklist

1. **Visual Consistency**
   - Consistent use of colours, fonts, and spacing
   - Alignment of elements is consistent
   - UI elements behave predictably

2. **Navigation**
   - Clear navigation hierarchy
   - Current location is indicated
   - Navigation options are consistent

3. **Feedback & Errors**
   - System provides feedback for user actions
   - Error messages are clear and helpful
   - Required fields are clearly marked

4. **Performance**
   - Pages load within acceptable time
   - Interactions are responsive
   - No unexpected behaviour

### Responsive Design Testing Checklist

1. **Layout Adaptation**
   - Content reflows appropriately for device size
   - No horizontal scrolling on mobile devices
   - Touch targets are appropriately sized for mobile

2. **Content Priority**
   - Critical content remains visible across devices
   - Navigation adapts appropriately (hamburger menu, etc.)
   - Images scale properly

## Tester Assignments

| Tester   | Device           | Browser       | Screen Size        |
|----------|------------------|---------------|---------------------|
| Tester 1 | Windows Desktop  | MS Edge       | 15" – 1920x1080     |
| Tester 2 | iPad Air         | Safari        | 10.9" – 2360x1640   |
| Tester 3 | iPhone 12 Pro    | Safari        | 6.1" – 1170x2532    |
| Tester 4 | iPad 10th Gen    | Safari        | 10.9" – 2360x1640   |
| Tester 5 | iPad Pro M1 2022 | Google Chrome | 12.9" – 2732x2048   |


## Testing Tables

### Tester 1: Windows Desktop (MS Edge)

| Page | UI/UX | Spelling/Grammar | Responsive Design | Accessibility | Issues Found |
|------|-------|------------------|-------------------|---------------|--------------|
| Home | Pass | Pass | Pass | Pass | None |
| Item Page | Pass | Pass | Pass | Pass | None |
| Login | Pass | Pass | Pass | Pass | None |
| Register | Pass | Pass | Pass | Pass | None |
| User Dashboard | Pass | Pass | Pass | Pass | None |
| User Settings | Pass | Pass | Pass | Pass | None |
| Auction Creation | Pass | Pass | Pass | Pass | None |
| Expert Dashboard | Pass | Pass | Pass | Pass | None |
| Item Authentication | Pass | Pass | Pass | Pass | None |
| Expert Availability | Pass | Pass | Pass | Pass | None |
| Manager Dashboard | Pass | Pass | Pass | Pass | None |
| Manager Expert View | Pass | Pass | Pass | Pass | None |
| About Us | Pass | Pass | Pass | Pass | None |
| FAQ | Pass | Pass | Pass | Pass | None |
| Terms & Conditions | Pass | Pass | Pass | Pass | None |
| Privacy Policy | Pass | Pass | Pass | Pass | None |
| Notification | Minor | Pass | Pass | Pass | Double Scrollbar|
| 404 | Pass | Pass | Pass | Pass | None |

### Tester 2: iPad Air (Safari)

| Page | UI/UX | Spelling/Grammar | Responsive Design | Accessibility | Issues Found |
|------|-------|------------------|-------------------|---------------|--------------|
| Home | | | | | |
| Item Page | | | | | |
| Login | | | | | |
| Register | | | | | |
| User Dashboard | | | | | |
| User Settings | | | | | |
| Auction Creation | | | | | |
| Expert Dashboard | | | | | |
| Item Authentication | | | | | |
| Expert Availability | | | | | |
| Manager Dashboard | | | | | |
| Manager Expert View | | | | | |
| About Us | | | | | |
| FAQ | | | | | |
| Terms & Conditions | | | | | |
| Privacy Policy | | | | | |
| Notification | | | | | |
| 404 | | | | | |

### Tester 3: iPhone 12 Pro (Safari)

| Page | UI/UX | Spelling/Grammar | Responsive Design | Accessibility | Issues Found |
|------|-------|------------------|-------------------|---------------|--------------|
| Home | Pass | Pass | Pass | Pass | None |
| Item Page | Pass | Pass | Pass | Pass | None |
| Login | Pass | Pass | Pass | Pass | None |
| Register | Pass | Pass | Pass | Pass | None |
| User Dashboard | Pass | Pass | Pass | Pass | None |
| User Settings | Pass | Pass | Pass | Pass | None |
| Auction Creation | Pass | Pass | Pass | Pass | None |
| Expert Dashboard | Pass | Pass | Pass | Pass | None |
| Item Authentication | Pass | Pass | Pass | Pass | None |
| Expert Availability | Pass | Pass | Pass | Pass | None |
| Manager Dashboard | Pass | Pass | Pass | Pass | None |
| Manager Expert View | Pass | Pass | Pass | Pass | None |
| About Us | Pass | Pass | Pass | Pass | None |
| FAQ | Pass | Pass | Pass | Pass | None |
| Terms & Conditions | Pass | Pass | Pass | Pass | None |
| Privacy Policy | Pass | Pass | Pass | Pass | None |
| Notification | Pass | Pass | Pass | Pass | None |
| 404 | Pass | Pass | Pass | Pass | None |


### Tester 4: iPad 10th Gen (Safari)</h3>

Page | UI/UX | Spelling/Grammar | Responsive Design | Accessibility | Issues Found
-- | -- | -- | -- | -- | --
Home | Pass | Pass | Pass | Pass | None
Item Page | Pass | Pass | Pass | Pass | None
Login | Pass | Pass | Pass | Pass | None
Register | Pass | Pass | Pass | Pass | None
User Dashboard | Pass | Pass | Pass | Pass | None
User Settings | Pass | Pass | Pass | Pass | None
Auction Creation | Pass | Pass | Pass | Pass | None
Expert Dashboard | Pass | Pass | Pass | Pass | None
Item Authentication | Pass | Pass | Pass | Pass | None
Expert Availability | Pass | Pass | Pass | Pass | None
Manager Dashboard | Pass | Pass | Pass | Pass | None
Manager Expert View | Pass | Pass | Pass | Pass | None
About Us | Pass | Pass | Pass | Pass | None
FAQ | Pass | Pass | Pass | Pass | None
Terms & Conditions | Pass | Pass | Pass | Pass | None
Privacy Policy | Pass | Pass | Pass | Pass | None
Notification | Pass | Pass | Pass | Pass | None
404 | Pass | Pass | Pass | Pass | None

### Tester 5: iPad Pro M1 2022 (Google Chrome)</h3>

Page | UI/UX | Spelling/Grammar | Responsive Design | Accessibility | Issues Found
-- | -- | -- | -- | -- | --
Home | Pass | Pass | Pass | Pass | None
Item Page | Pass | Pass | Pass | Pass | None
Login | Pass | Pass | Pass | Pass | None
Register | Pass | Pass | Pass | Pass | None
User Dashboard | Pass | Pass | Pass | Pass | None
User Settings | Pass | Pass | Pass | Pass | None
Auction Creation | Pass | Pass | Pass | Pass | None
Expert Dashboard | Pass | Pass | Pass | Pass | None
Item Authentication | Pass | Pass | Pass | Pass | None
Expert Availability | Pass | Pass | Pass | Pass | None
Manager Dashboard | Pass | Pass | Pass | Pass | None
Manager Expert View | Pass | Pass | Pass | Pass | None
About Us | Pass | Pass | Pass | Pass | None
FAQ | Pass | Pass | Pass | Pass | None
Terms & Conditions | Pass | Pass | Pass | Pass | None
Privacy Policy | Pass | Pass | Pass | Pass | None
Notification | Pass | Pass | Pass | Pass | None
404 | Pass | Pass | Pass | Pass | None
