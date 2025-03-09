# COMP2913: Software Engineering Project

## Minutes of Group Meeting

**Group Project – Group 17**

- **Date:** 07/03/2025
- **Start Time:** 12:00
- **End Time:** 13:00
- **Location:** Conference Auditorium

**Present:** Zakwan Malik, Nadia Rahman, Yusuf Khan, Muhammad Nabil, Laurence Darnbrough-Brown, Jamil Khwarazmi  
**Absent with Apologies:** None   
**Absent without Apologies:** None  
**Scrum Master/Chair:** Zakwan Malik  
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
| 13/02/25 | Work on ID4, ID11 | Laurence | 09/03/25  | Complete |
| 25/02/25 | Work on ID10, ID12 | Muhammad | 09/03/25 | Complete |
| 25/02/25 | Work on ID26 | Zak | 09/03/25 | Complete |
| 25/02/25 | Work on ID23 | Yusuf | 09/03/25  | Complete |
| 25/02/25 | Work on ID17, ID18 | Jamil | 09/03/25  | Complete |
| 25/02/25 | Work on ID8 | Muhammad | 09/03/25  | Ongoing |
| 25/02/25 | Work on ID14, ID15 | Nadia | 09/03/25  | Ongoing |
| 25/02/25 | Work on ID6 | Zak | 09/03/25  | Ongoing |
| 25/02/25 | Work on ID7 | Yusuf | 09/03/25  | Ongoing |
| 13/02/25 | Integrate automated unit testing on pull requests with GitHub actions | Jamil | 09/03/25  | Ongoing |

---

### 4. Discussion of Progress  

- Demonstrated updated progress since last meeting:
  - ID4, ID10: Laurence showed current item upload form and live auction countdown system, should be extended to include multiple images per auction [(ID32)](https://github.com/COMP2913-24-25/comp2913-team17/issues/45)
  - ID10, ID12: Muhammad demonstrated notification system and auction watching ability
  - ID26: Zak demonstrated management view for weekly revenue, currently uses data from all completed auctions, will need to be modified to use data exclusively from paid auctions once payment system is implemented
  - ID23: Yusuf demonstrated expert availability and manager assignment system
  - ID17, ID18: Jamil demonstrated expert/user authentication image uploading and expert/user notifications on authentication assignment
- Nadia intends to complete ID14 and ID15 by end of sprint
- Unit testing is inconsistent so will postpone automated testing for now and focus on testing more comprehensively during sprint 3 alongside deployment
- Discussed current bugs found during development and created issues for them:
  - [Management revenue data is comparing incompatible types and can crash the application](https://github.com/COMP2913-24-25/comp2913-team17/issues/64)
  - [Management revenue graphs aren't being generated properly](https://github.com/COMP2913-24-25/comp2913-team17/issues/64)
  - [Auction page should display current maximum bid if there is one](https://github.com/COMP2913-24-25/comp2913-team17/issues/65)
  - [Auction start time defaults to an incorrect time, can also bid on an auction before the start time](https://github.com/COMP2913-24-25/comp2913-team17/issues/66)
  - [Maximum auction duration being set by managers isn't reflected in the actual auction creation](https://github.com/COMP2913-24-25/comp2913-team17/issues/67)
  - [Emails still aren't being sent](https://github.com/COMP2913-24-25/comp2913-team17/issues/4)
  - [Categories cannot be selected on auction creation but are required by the model](https://github.com/COMP2913-24-25/comp2913-team17/issues/68)
- Jamil will aim to fix these bugs promptly, will update the issue tracker with more bugs as they are discovered
- Organised sprint retrospective for Sunday

---

### 5. Risks and Issues  

- All tasks may not be completed by the end of the project
- Categories cannot be selected on auction creation
- Cannot add multiple images to an auction, the model will need to be modified to incorporate this. Also cannot add images to authentication messages yet
- Documentation and testing is somewhat inconsistent
- Have yet to consider deployment strategies beyond the local environment, SQLite may not be an appropriate database solution
- Merge conflicts are becoming more common
- We have not decided on a concrete project UI yet

---

### 6. Actions Arising  

| Date | Action | Who | When | Status |
|------|--------|-----|------|--------|
| 25/02/25 | Work on ID8 | Muhammad | 09/03/25  | Ongoing |
| 25/02/25 | Work on ID14, ID15 | Nadia | 09/03/25  | Ongoing |
| 25/02/25 | Work on ID6 | Zak | 09/03/25  | Ongoing |
| 25/02/25 | Work on ID7 | Yusuf | 09/03/25  | Ongoing |
| 07/03/25 | Work on bug fixes | Jamil | 09/03/25 | Ongoing | 
| 07/03/25 | Work on ID32 | Laurence | 09/03/25  | Ongoing |

---

### 7. Any Other Business (AOB)  

None.

---

### 8. Date and Time of Next Meeting  

- **Date:** 09/03/2025  
- **Time:** 19:00
- **Location:** Microsoft Teams

---

**END**