# COMP2913: Software Engineering Project

## Minutes of Group Meeting

**Group Project – Group 17**

- **Date:** 14/03/2025
- **Start Time:** 15:00
- **End Time:** 16:00
- **Location:** EC Stoner 6.68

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
| 11/03/25 | Redesign the homepage | Everyone | 14/03/25  | Complete |

---

### 4. Discussion of Progress  

- Had to relocate meeting to EC Stoner due to power cut in Conference Auditorium
- Discussed questions from the sprint 2 demo:
  - Can managers make new categories and edit existing ones?
    - Optional, we can implement this if we have time
  - Can items be authenticated after they've been won?
    - No, application will have to be adjusted for this, [issue](https://github.com/COMP2913-24-25/comp2913-team17/issues/94) created
  - Can managers assign experts without the appropriate expertise (right now they just see whether an expert is valid for a category or not, but that doesn't affect assignment ability)
    - Yes, they can then pass it on to another expert if necessary
  - Can managers and experts bid on items? What about experts assigned to authenticate an item?
    - No they are employees of the platform, the application will have to be modified to remedy this. An issue was created [here](https://github.com/COMP2913-24-25/comp2913-team17/issues/100)
  - Should users, managers, or experts be able to delete an item or edit its details if no bids have been placed?
    - No, can keep this as is
  - Do we require delivery address on payment and, if so, should this information be sent to the sender? Should a sender be able to mark an item as posted once delivery information has been received?
    - No, this is a simplified model that does not require that functionality
  - What counts as AI expert assignment? Could it be as simple as ordering experts by availability and area of expertise and recommending the top person based on that?
    - Could order based on availability, area of expertise, and how many items they're currently assigned to. Could use a search algorithm to make this more sophisticated
  - Should the manager revenue summary include all completed auctions or only auctions that have actually been paid for?
    - Might be good to toggle this and also include weekly revenue graphs, [ID27](https://github.com/COMP2913-24-25/comp2913-team17/issues/56) has been adjusted
  - Should there be a maximum bid amount?
    - No
- We were also told to add more entries to the default development database, created an [issue](https://github.com/COMP2913-24-25/comp2913-team17/issues/93) for this
- Nadia created a pull request for ID15, but her branch was too far behind so merging would require manual intervention - asked her to copy her changes over to a new, up to date branch
- Added more issues and bugs based on testing throughout the week to the project [Kanban board](https://github.com/orgs/COMP2913-24-25/projects/62)
- Demonstrated everyone's new homepage UI designs, to be documented in the [Wiki](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Design-Candidates)
- Ultimately picked Jamil's design as the site aesthetic going forward with some modifications based on Muhammad's homepage - team members should propagate this style to other site pages, ensuring responsive designs and colour accessibility
- Assigned tasks and bugs as per the [Kanban board](https://github.com/orgs/COMP2913-24-25/projects/62)
- Intend to do full E-2-E testing, accessibility checking, etc. once UI is finalised and the few remaining tasks are completed
- Organised next meeting for Tuesday

---

### 5. Risks and Issues  

- All tasks may not be completed by the end of the project
- Documentation and testing is somewhat inconsistent
- Have yet to consider deployment strategies beyond the local environment, SQLite may not be an appropriate database solution

---

### 6. Actions Arising  

| Date | Action | Who | When | Status |
|------|--------|-----|------|--------|
| 14/03/25 | Document your homepage design in the [Wiki](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Design-Candidates) | Everyone | 23/03/25 | Ongoing |
| 14/03/25 | Resubmit ID27, do ID16, ID30, ID31 & other tasks/bug fixes | Zak | 23/03/25  | Ongoing |
| 14/03/25 | Resubmit ID15, do ID30, ID31 & other tasks/bug fixes | Nadia | 23/03/25  | Ongoing |
| 14/03/25 | Do ID2, ID30, ID31 & other tasks/bug fixes | Yusuf | 23/03/25  | Ongoing |
| 14/03/25 | Do ID3, ID30, ID31 & other tasks/bug fixes | Muhammad | 23/03/25  | Ongoing |
| 14/03/25 | Do ID30, ID31 & other tasks/bug fixes | Laurence | 23/03/25  | Ongoing |
| 14/03/25 | ID30, ID31 & other tasks/bug fixes | Jamil | 23/03/25  | Ongoing |

---

### 7. Any Other Business (AOB)  

None.

---

### 8. Date and Time of Next Meeting  

- **Date:** 18/03/25
- **Time:** 14:30
- **Location:** Conference Auditorium

---

**END**