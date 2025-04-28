## Table of Contents
1. [Team Overview and Process](#1-team-overview-and-process)
2. [Belbin Team Roles and Practical Application](#2-belbin-team-roles-and-practical-application)
3. [Sprint Reflections](#3-sprint-reflections)
   - [Sprint 1](#sprint-1)
   - [Sprint 2](#sprint-2)
   - [Sprint 3](#sprint-3)
4. [Communication](#4-communication)
5. [Conflict Resolution](#5-conflict-resolution)
6. [Decision Making](#6-decision-making)
7. [Time Management](#7-time-management)
8. [Technical Challenges](#8-technical-challenges)
9. [User Feedback](#9-user-feedback)
   - [Strengths Identified](#strengths-identified)
   - [Areas for Improvement](#areas-for-improvement)
10. [Additional Features](#10-additional-features-we-would-implement)
11. [Lessons Learned](#11-lessons-learned)

## 1. Team Overview and Process

Our team successfully delivered the Vintage Vault auction platform through an agile development process spanning three sprints. We completed all backlog requirements within the timeframe, demonstrating effective planning, communication, and technical execution.

The team utilised a structured agile approach with defined sprint planning, stand-ups, and retrospectives. We assigned tasks based on team member strengths and preferences while maintaining group oversight of workload distribution. This balance of individual agency with team accountability proved effective, especially after addressing early challenges in sprint 1.

## 2. Belbin Team Roles and Practical Application

Our initial team analysis based on Belbin roles identified the following distribution:
- **Zakwan Malik:** Resource Investigator
- **Jamil Khwarazmi:** Completer/Finisher
- **Laurence Darnbrough-Brown:** Company Worker
- **Muhammad Nabil:** Team Worker
- **Yusuf Khan:** Chair
- **Nadia Rahman:** Team Worker

This composition predicted strengths in cooperation, task completion, and direction-setting, with potential weaknesses in strategic decision-making and maintaining momentum during challenging periods.

In practice, these role tendencies largely held true. Our Team Workers (Muhammad and Nadia) consistently fostered collaboration but sometimes avoided confrontation when task progress lagged. The Completer/Finisher (Jamil) ensured thorough testing and documentation but occasionally focused excessively on details. Our Resource Investigator (Zak) brought innovative UI designs that significantly enhanced the project but sometimes jumped ahead without fully planning implementations. The Company Worker (Laurence) efficiently implemented technical solutions while maintaining code quality, and our Chair (Yusuf) effectively coordinated team efforts and facilitated decision-making processes.

We successfully mitigated potential weaknesses through strategies including rotating the Scrum Master role, implementing regular voting on important decisions, utilising pair programming, and establishing a robust pull request review process.

## 3. Sprint Reflections

### Sprint 1

During Sprint 1, we established our project foundations with a well-designed skeleton and wiki documentation. Our initial meetings successfully aligned team understanding, and we established effective communication channels through WhatsApp and Microsoft Teams.

However, we encountered challenges with task dependencies, varying technical abilities, and inconsistent meeting schedules. We completed only 7 of 13 planned tasks, revealing issues with our work coordination and tracking. The team identified that our kanban board updates were inconsistent, commit and PR structures lacked standardisation, and progress visibility was limited.

These insights led to significant process improvements for Sprint 2, including:
- Overhauling our task assignment process to balance individual choice with team oversight
- Restructuring stand-ups with a consistent format where each member demonstrated progress
- Establishing formal pair programming opportunities to assist with technical challenges

### Sprint 2

Sprint 2 showed marked improvement with completion of 16 of 18 planned tasks, including carryover items from Sprint 1. The team benefited from shorter, more productive meetings and increased communication frequency. Pair programming proved effective for resolving technical issues, and the codebase remained navigable despite growing complexity.

Challenges included increased merge conflicts, more technical issues, and inconsistent adherence to commit/PR style guidelines. One update broke the application due to inadequate testing before and after a pull request.

The team resolved to improve by:
- Consistently merging from main to minimise merge conflicts
- Making more frequent, smaller commits
- Creating and pruning branches as needed
- Ensuring thorough testing before and after pull requests

### Sprint 3

Sprint 3 saw successful completion of all remaining backlog items while addressing UI/UX and accessibility concerns. We deployed a live version of the application and established comprehensive functional and non-functional testing protocols.

The sprint saw fewer merge conflicts, more consistent commit practices, and improved meeting efficiency. The team successfully crafted a compelling user interface while maintaining accessibility compliance. Technical issues decreased significantly compared to previous sprints.

Disproportionate work distribution remained a challenge, as team members with greater technical proficiency often completed tasks more quickly than others. This dynamic required careful management to maintain team morale while ensuring project progress.

## 4. Communication

Our team established two primary communication channels: WhatsApp for urgent updates and Microsoft Teams for digital meetings and technical details. Critical bugs were logged in GitHub's issue tracker and highlighted in WhatsApp for immediate attention. Minor issues like PR formatting were addressed through GitHub's comment system.

We prioritised in-person collaboration, with 12 of our 15 meetings conducted face-to-face. This approach proved particularly valuable for complex technical discussions, bug-fixing sessions, and creative brainstorming. In-person meetings also created greater accountability and motivated deadline-driven members to complete work before each meeting.

Our structured meetings (planning, stand-ups, and retrospectives) allowed us to set expectations and prepare effectively. Rotating the Scrum Master role across sprints helped identify pain points and continuously improve our meeting practices.

## 5. Conflict Resolution

The team established an open discussion approach to conflict resolution, ensuring all voices were heard. This structure was particularly important given our two Team Workers who might otherwise have avoided confrontation.

A notable conflict emerged during our Sprint 1 retrospective when we discovered significant underperformance in task completion. The retrospective discussion revealed deeper issues with work coordination and tracking, leading to a heated debate about accountability and process.

The changes we implemented in sprint 1 dramatically improved our performance in subsequent sprints while maintaining team cohesion.

## 6. Decision Making

Our decision-making process centred on group consensus formalised through voting. For major decisions, we implemented a multi-stage approach: initial discussion of options, followed by individual research time, and concluding with voting once all arguments had been presented.

The evolution of our design approach exemplifies this process. Initial wireframes created by Zak evolved into detailed mock-ups inspired by minimalist, brutalist motifs. However, feedback during our sprint 2 demo indicated challenges in translating these designs to functional CSS.

Rather than having one person redesign the UI, each team member independently created their vision for the homepage, and the group voted on the final style. This approach gave us more options than traditional brainstorming would have generated and ensured the final product represented our collective vision.

The resulting decision was to primarily adopt Jamil's brutalist design direction while incorporating elements from Muhammad's more modern approach, creating a distinctive and professional interface that received generally positive external feedback.

## 7. Time Management

A particularly effective time management strategy was our deliberate allocation of more work to earlier sprints and progressively less to later ones. This approach created built-in contingency and time for addressing bugs and refining features. As a result, we completed all planned tasks within our three-sprint timeframe, with final commits focused on polish rather than rushing core functionality.

Our development workflow centred around regular stand-ups that doubled as mini deadlines. Recognising that most team members were motivated by concrete timeframes, we established an expectation that each person would demonstrate measurable progress at each stand-up if possible.

Our sprint retrospectives also proved valuable for continuous improvement in time management. We resolved initial meeting inefficiencies by implementing a 90-minute maximum for all meetings and creating more structured agendas.

## 8. Technical Challenges

The most significant technical decision facing our team was selecting the core technology stack. After evaluating multiple options, we decided to implement a web application using Flask with SQLAlchemy for the backend, coupled with jQuery for frontend scripting and Bootstrap for responsive styling.

This decision was primarily driven by group familiarity, as four of our six team members had completed COMP2011 using this exact technology stack. We determined that continuing with these technologies would allow us to best leverage our existing knowledge rather than investing time in learning new frameworks like React.

For supporting services, we selected technologies based on implementation efficiency and reliability: Stripe for payment processing, Amazon S3 for image storage, Google OAuth for authentication, and Gmail's email API for notifications.

The impact of these technologically conservative but pragmatic choices became evident throughout development. Our team implemented core functionality rapidly due to our familiarity with the Flask ecosystem, allowing us to focus on solving specific problems rather than simultaneously learning new frameworks.

## 9. User Feedback

We solicited feedback from four external users across different demographics and devices. Their insights highlighted both strengths and areas for improvement:

### Strengths Identified
- Professional appearance and intuitive design
- Simple auction process with clear navigation
- Well-implemented authentication feature
- Effective error handling

### Areas for Improvement
1. Auction Duration: Users requested periods longer than 5 days
2. Image Handling: Better uploading process, ability to order/arrange images
3. Email Communications: More professional formatting
4. Search and Filtering: Multiple categories per item, better organisation of ended auctions
5. Accessibility: Improved contrast, larger fonts where needed
6. Mobile Experience: Enhanced notification visibility

While we completed all required features within the three-sprint timeframe and changes 4 - 6 above, we would have implemented more of these user-requested improvements given additional sprints.

## 10. Additional Features We Would Implement

Given more time, we would enhance the platform with:
- Image compression, support for more formats, ability to reorder images, setting primary uploaded image
- Improved live messaging system with room-wide typing indicators, profile pictures, direct user messaging, read receipts, online status
- More robust backend search for handling many auctions
- Sign-in with Google with auto-account creation
- Password reset, email confirmation on sign up
- Better named buckets/emails
- Automated unit tests on all PRs
- Enhanced expert assignment UI with better table design
- Profanity checks for usernames, messages, and item names
- Consistent modals instead of mixture of modals and browser alerts/confirms
- Password reset via email on the login page

## 11. Lessons Learned

Several key lessons emerged from our project experience:

1. Personal responsibility per task is beneficial but can create reluctance to take over unsuccessful tasks. We experienced this with notification bugs that persisted for two weeks because no one wanted to assume responsibility for another's unfinished work.

2. Disproportionate work share occurred naturally since some team members completed tasks more quickly than others. This required careful management to maintain team morale while ensuring project progress.

3. Varying abilities and work rates significantly impacted our planning. Team members often overestimated their capacity, and some were reluctant to admit falling behind schedule. Our stand-up structure helped address this by creating regular checkpoints for progress demonstration.

4. Early technical decisions have lasting consequences. Our poor naming conventions for S3 buckets and email services early on (using identifiers like sc23jk3) have persisted throughout the project.

5. Integration testing is essential. While individual features functioned well in isolation, interactions between components sometimes created unexpected behaviour. More comprehensive regression testing would have identified these issues earlier.

In conclusion, our team successfully delivered a functional, feature-complete auction platform while navigating the challenges of collaborative software development. The structured agile process, combined with our commitment to continuous improvement, enabled us to overcome initial obstacles and create a product that met all requirements within the allocated timeframe. Given more time, we would have further refined our processes and implemented additional functionality.