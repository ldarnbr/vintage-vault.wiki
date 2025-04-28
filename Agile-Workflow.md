Our team implemented a robust Agile workflow throughout the project. This document details how we incorporated various Agile practices and methodologies.

## Sprint Planning

We conducted dedicated sprint planning sessions at the beginning of each sprint:
- During these meetings, we assigned specific tasks to team members based on their availability and expertise
- We used a [GitHub Project Kanban board](https://github.com/orgs/COMP2913-24-25/projects/62) to organize and track tasks
- Tasks were prioritised and divided per sprint collaboratively with dependencies identified to optimise workflows
- We created GitHub issues for each task with detailed descriptions

## Sprint Stand-ups

We held regular stand-up meetings throughout each sprint:
- Team members reported on their progress, plans, and blockers
- Completed features were demonstrated to the team
- Technical challenges were discussed and solutions proposed
- Stand-ups were time-limited (typically 15-30 minutes) to maintain focus
- These meetings helped maintain team momentum and identify issues early

## Sprint Retrospectives

At the end of each sprint, we conducted retrospective meetings:
- We discussed what worked well during the sprint
- We identified areas for improvement
- Specific action items were created to address issues
- The team committed to process improvements for the next sprint

Examples of retrospective outcomes included:
- Getting all tasks done early and on time, every person should try and have a task completed before every meeting
- Ensuring the project is consistently documented in the Wiki
- Utilising pair programming to get everyone on the same level
- Having shorter but more frequent meetings to facilitate better communication

## Pair Programming

We incorporated pair programming to improve code quality and knowledge sharing:
- Team members with more technical expertise paired with those needing support
- This helped address varying ability levels with Git, GitHub, and Flask
- Pairing sessions were organised ad-hoc through WhatsApp based on task complexity and learning needs

## Testing

Testing was an integral part of our development process:
- We implemented a Python unit testing framework (Pytest) for backend testing
- Test-Driven Development principles were applied where feasible
- Each team member was responsible for testing their own code
- We had dedicated testing phases, particularly in our final sprint
- We created comprehensive [functional](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Functional-Tests) and [non-functional](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Non-Functional-Tests) testing tables and incorporated [user feedback](https://github.com/COMP2913-24-25/comp2913-team17/wiki/User-Feedback) into our final product

## Continuous Integration/Deployment

We implemented CI/CD practices to streamline our development pipeline:
- A dedicated [deployment branch](https://github.com/COMP2913-24-25/comp2913-team17/tree/deployment) was maintained
- The deployment branch automatically integrated changes from the main branch through GitHub Actions
- Conflicts during automatic merges generated GitHub issues for resolution
- Our application was deployed to [Render](https://vintage-vault-aesv.onrender.com) for live testing

## Iterative Development

Our development process was inherently iterative:
- The project was divided into three sprints with incremental deliverables
- Each sprint resulted in a working [release](https://github.com/COMP2913-24-25/comp2913-team17/releases) with new functionality
- We collected feedback from sprint reviews and incorporated changes in subsequent iterations
- UI designs evolved based on team feedback and usability testing
- We continuously refined our requirements based on emerging insights

## Conclusion

Our Agile approach enabled us to respond effectively to challenges, maintain steady progress, and deliver a quality product within the project timeframe.