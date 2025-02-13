# COMP2913: Software Engineering Project

## Minutes of Group Meeting

**Group Project – Group 17**

- **Date:** 13/02/2025
- **Start Time:** 12:00
- **End Time:** 14:00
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

Minutes approved.

---

### 3. Review of Actions from Previous Meetings  

| Date | Action | Who | When | Status |
|------|--------|-----|------|--------|
| 06/02/25 | Book room for next meeting | Jamil | 06/02/25 | Complete |
| 06/02/25 | Produce design documents (e.g. wireframes, UI prototypes). See eBay, StockX, etc. and potentially come up with multiple candidate designs | Zak | 13/02/25  | Complete |
| 06/02/25 | Formalise the Belbin roles document and come up with mitigations that we can implement from our next meeting | Nadia | 13/02/25  | Complete |
| 06/02/25 | Formalise the discussed database schema with an entity-relationship diagram. Implement a preliminary version using SQLAlchemy and write up a script to populate the tables with dummy data | Yusuf | 13/02/25  | Complete |
| 06/02/25 | Set up a Flask project with a single route using blueprints. Create some simple templates and integrate a Python unit testing framework (Pytest) with tests for your route in a communal testing folder (i.e. ./tests). Write a README with instructions on how to add new features and tests  | Muhammad | 13/02/25  | Complete |
| 06/02/25 | Write up a coding style guide in Markdown for laying out HTML, CSS, JS, Python, and commits. Consider line length, indentation requirements, comments, docstring requirements, etc. | Laurence | 13/02/25  | Complete |
| 06/02/25 | Set up the GitHub repository including a basic wiki, issue tracker, branches, GitHub actions, .gitignore, etc.  | Jamil | 13/02/25  | Complete |
| 06/02/25 | Come up with a name for the website | Everyone | 13/02/25  | Ongoing |

---

### 4. Discussion of Progress  

- Ensured everyone joined the GitHub repo
- Discussed our respective Belbin roles and Nadia's mitigation strategies for team weaknesses and documented this in the GitHub Wiki [(Team > Belbin Roles)](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Belbin-Roles)
- Came up with BidRelic as a potential site name, may need further refinement
- Went over and modified Zak's UI design guide, to be added to the GitHub Wiki [(Design > Mockups and Wireframes)](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Mockups-and-Wireframes)
- Discussed using Bootstrap as a CSS framework for the project
- Went over and modified Laurence's coding style guide and added this to the GitHub Wiki [(Development > Coding Style Guide)](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Coding-Style-Guide)
- Decided Laurence should be the team member to review code and approve pull requests before merging branches into main
- Went over and modified Muhammad's Flask project setup, to be added to the main branch of the repository so we can begin work
- Discussed Test-Driven-Development and coding best practices including using jQuery and unit testing 
- Went over and modified Yusuf's database schema, to be added to the GitHub Wiki [(Technical Documentation > Database Design)](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Database-Design)
- Discussed issues of image storing including using BLOBs, storing files using local file paths or using external providers like Amazon S3 buckets
- Discussed how card information should be stored when using an external payment API like Stripe
- Discussed GitHub workflow documented in the project Wiki [(Development > Git Workflow)](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Git-Workflow) and examined project [Kanban board](https://github.com/orgs/COMP2913-24-25/projects/62), [issue labels](https://github.com/COMP2913-24-25/comp2913-team17/labels) and [milestones](https://github.com/COMP2913-24-25/comp2913-team17/milestones)
- Assigned sprint 1 tasks to individuals in the GitHub project based on availability over the coming week:
  - Yusuf: ID1, ID20, ID28
  - Laurence: ID4, ID5, ID11
  - Muhammad: ID8, ID9, ID10
  - Jamil: ID13, ID24, ID25
  - Nadia: ID29
  - Zak: Continue working on UI prototyping
- Discussed creation of new branches for tasks, frequent commits, submitting pull requests upon task completion and closing issues and branches upon task acceptance

---

### 5. Risks and Issues  

- 2 team members are unfamiliar with Flask
- We have not started work on the coding yet, difficult to estimate project timeline
- Not everyone will be available in person over the coming week
- We have not decided on a concrete project UI yet, design is a bit of a free-for-all at the moment besides the wireframes

---

### 6. Actions Arising  

| Date | Action | Who | When | Status |
|------|--------|-----|------|--------|
| 13/02/25 | Upload the Flask template to the main branch | Muhammad | 13/02/25  | Ongoing |
| 13/02/25 | Upload the database to the main branch and modify the Wiki with the ERD | Yusuf | 13/02/25  | Ongoing |
| 13/02/25 | Modify wireframes based on session feedback and upload designs to the Wiki | Zak | 14/02/25  | Ongoing |
| 13/02/25 | Find more candidate designs, look at other sites and produce a 'mood board' of potential styles to emulate, potentially create some template HTML pages | Zak | 21/02/25  | Ongoing |
| 13/02/25 | Work on ID1, ID20, ID28 | Yusuf | 21/02/25  | Ongoing |
| 13/02/25 | Work on ID4, ID5, ID11 | Laurence | 21/02/25  | Ongoing |
| 13/02/25 | Work on ID8, ID9, ID10 | Muhammad | 21/02/25  | Ongoing |
| 13/02/25 | Work on ID13, ID24, ID25 | Jamil | 21/02/25  | Ongoing |
| 13/02/25 | Integrate automated unit testing on pull requests with GitHub actions | Jamil | 21/02/25  | Ongoing |
| 13/02/25 | Work on ID29 | Nadia | 21/02/25  | Ongoing |
| 06/02/25 | Come up with a name for the website | Everyone | 21/02/25  | Ongoing |

---

### 7. Any Other Business (AOB)  

None.

---

### 8. Date and Time of Next Meeting  

- **Date:** 18/02/2025  
- **Time:** 14:30
- **Location:** Conference Auditorium

---

**END**
