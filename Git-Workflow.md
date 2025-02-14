This guide will walk you through the process of working collaboratively using GitHub for this project.

## 1. Finding Your Task

1. Navigate to the project's Kanban board in GitHub
2. Look for issues assigned to you
3. Click "Open in new tab" on your assigned issue to view the full details.
4. When you begin working on an issue, move it to the 'In Progress' section of the Kanban board

## 2. Creating Your Working Branch

1. In the issue page, look at the right-hand sidebar
2. Find the "Development" section
3. Click "Create a branch for this issue or link a pull request"
4. Name your branch following the format: `id?-title`
   - Example: If the issue is "Add login page", your branch might be `id23-add-login-page`
   - Remove any 'number-' prefix from the suggested branch name so not `23-id23-add-login-page`

## 3. Setting Up Your Local Development Environment

### Option A: Using GitHub Desktop (Recommended)
1. Open GitHub Desktop
2. Click "Clone Repository"
3. Select your project repository
4. Choose a local folder for the project
5. Click "Clone"
6. Select your newly created branch from the "Current Branch" dropdown

### Option B: Using GitHub Codespaces
1. Click the green "Code" button in your repository
2. Select "Open with Codespaces"
3. Click "New codespace"

### Option C: Using the Command Line

1. Open your terminal
2. Navigate to where you want to clone the repository
3. Clone the repository:
```
git clone git@github.com:COMP2913-24-25/comp2913-team17.git
```
Note: [You'll have to set up an SSH key to use GitHub this way](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

4. Navigate into the project directory

5. Create and checkout your branch:
```
git checkout -b id?-title
```

6. Verify you're on the correct branch:
```
git status
```

## 4. Keeping Your Branch Updated

Regular updates are crucial to avoid merge conflicts:

1. In GitHub Desktop:
   - Select your branch
   - Click "Branch" in the top menu
   - Choose "Update from main"
2. Resolve any conflicts that appear

## 5. Development Best Practices

While working on your task:

1. Write unit tests using PyTest for new routes
   ```python
   def test_new_route():
       response = client.get('/new-route')
       assert response.status_code == 200
   ```

2. Follow the project's coding style guide
3. Commit regularly at logical points:
   - After completing a feature
   - After fixing a bug
   - After writing tests
   - After refactoring

## 6. Creating a Pull Request

When your task is complete:

1. Push your changes to GitHub:
   - In GitHub Desktop, click "Push origin"
   - Or use the Source Control panel in VS Code
2. Click "Create Pull Request" in GitHub Desktop
3. Fill in the pull request template:
   - Clear title describing the changes
   - Detailed description
   - Reference the issue number using #
   - List any testing performed
4. Move the task to 'In Review' on the project Kanban board

## 7. Updating Documentation

Before requesting review, update the Wiki with any relevant changes:

   - Business Rules (for complex logic)
   - API Documentation (for external API usage like Stripe or AWS S3, etc.)
   - Routes Documentation (ALWAYS - indicate any routes you've added)
   - Testing Documentation (ALWAYS - indicate how you would test functional and non-functional requirements for your new features)

## 8. Review Process

1. Alert @ldarnbr through Teams/WhatsApp for review
2. Address any feedback or requested changes
3. Once approved and merged:
   - Close the related issue in the GitHub issue tracker
   - Update the Project Backlog Timeline in Wiki with:
     - Task assignee (your name)
     - Start date
     - End date
     - Duration (end date - start date)
   - Move the task to 'Done' on the project Kanban board
   - Begin work on your next task as above

**Note:** Ideally, I'll add automated regression testing via a GitHub action when the Flask app has been set up.

## Wrong Branch
If you accidentally work on the wrong branch:
1. Stash your changes (Git Desktop: Branch > Stash Changes)
2. Switch to the correct branch
3. Apply your stashed changes

## Useful Resources

- [GitHub Desktop](https://desktop.github.com/download/)
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)
- [Git Feature Branch Workflow Guide](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
- [Visual Studio Code](https://code.visualstudio.com/) allows you to commit without using the command line with the 'Source Control' tab
