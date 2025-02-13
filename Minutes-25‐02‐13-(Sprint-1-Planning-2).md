# COMP2913: Software Engineering Project

## Minutes of Group Meeting

**Group Project – Group 17**

- **Date:** 13/02/2025
- **Start Time:** 12:00
- **End Time:** 15:00
- **Location:** Edward Boyle Library, 8.02  

**Present:** Zakwan Malik, Nadia Rahman, Yusuf Khan, Muhammad Nabil, Laurence Darnbrough-Brown, Jamil Khwarazmi  
**Absent with Apologies:** None  
**Absent without Apologies:** None  
**Scrum Master/Chair:** Nadia Rahman  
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

No previous meetings.

---

### 3. Review of Actions from Previous Meetings  

No previous meetings.

---

### 4. Discussion of Progress  

- Discussed our respective Belbin roles and mitigation strategies for team weaknesses
- Discussed setting up GitHub locally with GitHub desktop and using VSCode as our IDE
- Discussed both projects and the pros and cons of each
- Pros for Ride Sharing:
  - More unique
  - Requires fewer user account types
  - Auction requires real-time communication when bidding
- Ultimately decided on the auction project for the following reasons:
  - May require fewer APIs (i.e. no requirement for a map API)
  - Far less ambiguous requirements
  - More obvious inspiration to draw from (e.g. eBay)
- Discussed key APIs we may need:
  - OAuth2 for user authentication on login
  - Stripe for payment processing
  - Email API for notifications
  - AI API for recommendating experts
- Broke down the tasks per sprint as follows:
  - Sprint 1 (13):
    - 1, 4, 5, 8, 9, 10, 11, 13, 20, 24, 25, 28, 29
  - Sprint 2 (10):
    - 6, 7, 12, 14, 15, 17, 21, 22, 23, 26
  - Sprint 3 (8):
    - 2, 3, 16, 18, 19, 27, 30, 31
- Decided to allocate more tasks to sprint 1 to allow for overflow
- Intend to use the same application structure as COMP2011 as most members are familiar with it
- Decided against using Django and opted for Flask instead for its simplicity
- Developed a basic database schema and discussed how we might implement it with SQLAlchemy
- Discussed the possibility of using a Kanban board to track progress
- Discussed the possibility of test-driven development using Pytest
- Discussed using blueprints in Flask to streamline collaborative development
- Devised a meeting schedule with sprint planning meeting on first Monday of sprint and sprint review meeting on last Friday of sprint
- Discussed having at least 2 stand-ups per sprint on Thursday week 1 and Tuesday week 2 respectively
- Allocated tasks to individuals for the next meeting based on their strengths

---

### 5. Risks and Issues  

- 2 team members are unfamiliar with Flask
- We have not started work on the coding yet, difficult to estimate project timeline
- Not everyone will be available in person over the coming week
- May not have allocated tasks appropriately per sprint, this will become clear in later sessions
- We have not allocated coding work to individuals yet
- We have not yet set up a GitHub repository
- We have not yet set up a Kanban board
- We have not decided on the project's UI yet

---

### 6. Actions Arising  

| Date | Action | Who | When | Status |
|------|--------|-----|------|--------|
| 06/02/25 | Book room for next meeting | Jamil | 06/02/25 | Ongoing |
| 06/02/25 | Produce design documents (e.g. wireframes, UI prototypes). See eBay, StockX, etc. and potentially come up with multiple candidate designs | Zak | 13/02/25  | Ongoing |
| 06/02/25 | Formalise the Belbin roles document and come up with mitigations that we can implement from our next meeting | Nadia | 13/02/25  | Ongoing |
| 06/02/25 | Formalise the discussed database schema with an entity-relationship diagram. Implement a preliminary version using SQLAlchemy and write up a script to populate the tables with dummy data | Yusuf | 13/02/25  | Ongoing |
| 06/02/25 | Set up a Flask project with a single route using blueprints. Create some simple templates and integrate a Python unit testing framework (Pytest) with tests for your route in a communal testing folder (i.e. ./tests). Write a README with instructions on how to add new features and tests  | Muhammad | 13/02/25  | Ongoing |
| 06/02/25 | Write up a coding style guide in Markdown for laying out HTML, CSS, JS, Python, and commits. Consider line length, indentation requirements, comments, docstring requirements, etc. | Laurence | 13/02/25  | Ongoing |
| 06/02/25 | Set up the GitHub repository including a basic wiki, issue tracker, branches, GitHub actions, .gitignore, etc.  | Jamil | 13/02/25  | Ongoing |
| 06/02/25 | Come up with a name for the website | Everyone | 13/02/25  | Ongoing |

---

### 7. Any Other Business (AOB)  

None.

---

### 8. Date and Time of Next Meeting  

- **Date:** 13/02/2025  
- **Time:** 12:00
- **Location:** Edward Boyle Library, 8.02

---

**END**
