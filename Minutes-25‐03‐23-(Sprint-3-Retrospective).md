# COMP2913: Software Engineering Project

## Minutes of Group Meeting

**Group Project – Group 17**

- **Date:** 23/03/2025
- **Start Time:** 21:30
- **End Time:** 22:30
- **Location:** Microsoft Teams

**Present:** Zakwan Malik, Nadia Rahman, Yusuf Khan, Muhammad Nabil, Laurence Darnbrough-Brown, Jamil Khwarazmi  
**Absent with Apologies:** None   
**Absent without Apologies:** None  
**Scrum Master/Chair:** Yusuf Khan   
**Minutes Taker:** Jamil Khwarazmi

---

### 1. Agenda

1. Recording attendance and apologies  
2. Minutes of the last meeting (read these together and approve or correct if inaccurate)  
3. Actions from last meeting (read these actions and mark as “Complete” or “Outstanding”)  
4. Discussion on progress  
5. Risks and issues (identify any major risks to doing a good job and discuss solutions)  
6. Actions arising (record any actions agreed, who will do them and when they will be done)  
7. Any other business (discuss any other issues not covered above)  
8. Date and time of next meeting  

---

### 2. Review of Minutes of Last Meeting 

Minutes approved.

---

### 3. Review of Actions from Previous Meetings  

| Date | Action | Who | When | Status |
|------|--------|-----|------|--------|
| 14/03/25 | Document your homepage design in the [Wiki](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Design-Candidates) | Yusuf, Zak | 23/03/25 | Complete |
| 14/03/25 | Resubmit ID27, do ID16 | Zak | 23/03/25  | Ongoing |
| 14/03/25 | Resubmit ID15 | Nadia | 23/03/25  | Ongoing |
| 14/03/25 | Do ID30 & other tasks/bug fixes | Everyone | 23/03/25  | Ongoing |
| 21/03/25 | Modify the site accent colour | Zak | 25/03/25 | Ongoing |
| 21/03/25 | Complete individual testing | Everyone | 25/03/25 | Ongoing |
| 21/03/25 | Have an external user fill out the [feedback form](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Feedback-Form) | Everyone | 25/03/25 | Ongoing |
| 21/03/25 | Complete accessibility checking (ID31) | Everyone | 25/03/25 | Ongoing |

---

### 4. Discussion of Progress  

- Demonstrated updated progress since last meeting:
  - Yusuf has begun developing a significantly expanded dummy database, he will add additional items and check it thoroughly to ensure complete consistency against the data model
  - Jamil has refactored the dashboard route and templates to be more modular and modified their styling to better reflect the current site aesthetic
  - ID16: Zak has begun work on this task, he will need to modify his implementation based on the new dashboard setup
  - ID3: Muhammad fixed his issues with ID3 from the prior meeting and submitted a new pull request
  - Laurence has updated the registration page styling to match the login page
    - Discovered responsive sizing issue on smaller screens with these pages, comment has been added to the [issue](https://github.com/COMP2913-24-25/comp2913-team17/issues/89) to reflect changes needed
  - ID15: Nadia submitted a pull request for the expert filtering on the manager's expert schedule view
    - Discovered some inconsistencies with the way this works, [issue](https://github.com/COMP2913-24-25/comp2913-team17/issues/26) has been updated with a comment to reflect this 
- Discussed the website colour scheme again, Zak will test various accent colours to see what looks best
- Yusuf has been [assigned](https://github.com/COMP2913-24-25/comp2913-team17/issues/79) to work on the expert availability page to fit it to the current UI
- Sprint 3 demo will take place on Tuesday at 14:35
- Focus over the weekend and coming week is on thorough testing
- Jamil created a [questionnaire](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Feedback-Form) to solicit external feedback on the user experience for the website, aim to complete this and comprehensive individual testing before the sprint 3 meeting
- Individual testing should be completed across various browsers, screen dimensions, and scenarios (i.e. every user type across every page) and bug reports should be created as required - created an [issue](https://github.com/COMP2913-24-25/comp2913-team17/issues/121) for this
- Testing should also ensure good accessibility, checking for things like responsive sizing, colour contrast, and validation using external tools - left a comment on [ID31](https://github.com/COMP2913-24-25/comp2913-team17/issues/59)
- Team members will need to make testing tables which will be uploaded to the Wiki once complete
- Organised next meeting for Sunday

- Helped Nadia and Zak resolve some technical issues
- Demonstrated updated progress since last meeting:
  - ID8: Emails are now sent for important notifications
  - ID14: Managers can allocate items to experts and see if they are an expert in item's category
  - ID6: Search now includes filters for item categories, completed auctions, and authenticated items
  - Jamil fixed bugs identified in last session
- Discussed more bugs found during development and created issues for them:
  - [After watching and reloading, can't unwatch on the item page](https://github.com/COMP2913-24-25/comp2913-team17/issues/72)
  - [Notifications don't mark as read without a reload, can't click notification button if no notifications on initial page load](https://github.com/COMP2913-24-25/comp2913-team17/issues/73)
  - [Scheduling system will allow assigning invalid experts sometimes, a little hard to use](https://github.com/COMP2913-24-25/comp2913-team17/issues/74)
  - [You shouldn't receive an authentication notification if you're on an item's authentication page as it's authenticated](https://github.com/COMP2913-24-25/comp2913-team17/issues/75)
  - [Management income should only include completed payments, not just completed auctions](https://github.com/COMP2913-24-25/comp2913-team17/issues/76)
- Came up with some logic questions to ask during our sprint 2 demo:
  - Can managers make new categories and edit existing ones?
  - Can items be authenticated after they've been won?
  - Can managers assign experts without the appropriate expertise (right now they just see whether an expert is valid for a category or not, but that doesn't affect assignment ability)
  - Can managers and experts bid on items? What about experts assigned to authenticate an item?
  - Should users, managers, or experts be able to delete an item or edit its details if no bids have been placed?
  - Do we require delivery address on payment and, if so, should this information be sent to the sender? Should a sender be able to mark an item as posted once delivery information has been received?
  - What counts as AI expert assignment? Could it be as simple as ordering experts by availability and area of expertise and recommending the top person based on that?
  - Should the manager revenue summary include all completed auctions or only auctions that have actually been paid for?
- Reviewed sprint 2 as follows:
  - What worked well this sprint?
    - Shorter, more productive meetings than the last sprint on average
    - More frequent communication through Whatsapp and Teams than the prior sprint
    - Team members employed pair programming for bug fixing and technical issues
    - Team members found the codebase easy to navigate and extend
  - What didn't work well this sprint?
    - A lot more merge conflicts
    - More tech issues
    - Not all team members adhered to the commit/pull request style guidance
    - An update broke the application due to improper testing before and after a pull request
  - What would we change for the next sprint?
    - Team members should make it a priority to consistently merge from main
    - Ideally team members would make more frequent, smaller commits over larger ones to more easily track progress, changes, and resolve merge issues
    - Team members should create branches as needed and not leave them hanging around
    - Ensure thorough and consistent testing of the project prior to and after making a pull request and ensure Laurence approves all pull requests
    - We need to make UI, accessibility and testing a priority going forward now that most of the functionality has been implemented
- Yusuf volunteered to be scrum master for sprint 3
- Organised sprint 3 planning meeting for Tuesday before our sprint 2 demo

---

### 5. Risks and Issues  

- All tasks may not be completed by the end of the project
- Documentation and testing is somewhat inconsistent
- Have yet to consider deployment strategies beyond the local environment, SQLite may not be an appropriate database solution

- All tasks may not be completed by the end of the project
- Cannot add multiple images to an auction, the model will need to be modified to incorporate this
- Documentation and testing is somewhat inconsistent
- Have yet to consider deployment strategies beyond the local environment, SQLite may not be an appropriate database solution
- Merge conflicts are becoming more common
- We have not decided on a concrete project UI yet
- Have not assigned tasks for sprint 3 yet

---

### 6. Actions Arising  

| Date | Action | Who | When | Status |
|------|--------|-----|------|--------|
| 14/03/25 | Resubmit ID27, do ID16 | Zak | 23/03/25  | Ongoing |
| 14/03/25 | Resubmit ID15 | Nadia | 23/03/25  | Ongoing |
| 14/03/25 | Do ID30 & other tasks/bug fixes | Everyone | 23/03/25  | Ongoing |
| 21/03/25 | Modify the site accent colour | Zak | 25/03/25 | Ongoing |
| 21/03/25 | Complete individual testing | Everyone | 25/03/25 | Ongoing |
| 21/03/25 | Have an external user fill out the [feedback form](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Feedback-Form) | Everyone | 25/03/25 | Ongoing |
| 21/03/25 | Complete accessibility checking (ID31) | Everyone | 25/03/25 | Ongoing |

---

### 7. Any Other Business (AOB)  

None.

---

### 8. Date and Time of Next Meeting  

- **Date:** 25/03/25
- **Time:** 13:30
- **Location:** Laidlaw Library

---

**END**