This guide will walk you through the process of working collaboratively using GitHub for this project.

## 1. Finding Your Task

1. Navigate to the project's [Kanban board](https://github.com/orgs/COMP2913-24-25/projects/62) in GitHub
2. Look for issues assigned to you
3. Click "Open in new tab" on your assigned issue to view the full details
4. When you begin working on an issue, move it to the 'In Progress' section of the board

## 2. Creating Your Working Branch

1. On the issue page, look at the right-hand sidebar
2. Find the "Development" section
3. Click "Create a branch for this issue or link a pull request"
4. Name your branch following the format: `id?-title`
   - Example: If the issue is "ID23: Add login page", your branch might be `id23-add-login-page`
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
**Note:** [You'll have to set up an SSH key to use GitHub this way](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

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

2. Follow the project's [coding style guide](https://github.com/COMP2913-24-25/comp2913-team17/wiki/Coding-Style-Guide)
3. Commit regularly at logical points:
   - After completing a feature
   - After fixing a bug
   - After writing tests
   - After refactoring

### Commit Message Structure: 
Work on this project follows the conventional commits structure of explicit commit messages. The general convention is as follows:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

Where the recommended types are described in the below table:

| Type | Description |
|----------|----------|
| fix | A commit to fix a bug |
| feat | When a new feature has been introduced |
| build | When the build/dependencies have been changed |
| chore | Changes that are routine, that do not change source code or testing such as library imports  |
| docs | Changes to documentation |
| style | Formatting changes that do not alter code functionality e.g. fixing indentation whitespace |
| refactor | Code changes that use a different approach to meet the previous functionality |
| perf | Changes for performance improvements |
| test | Changes to tests |

#### Examples

```
# Commit with no body

docs: corrected spelling of HELLO WORLD
```
```
# Commit message with scope

feat(api): notifications are sent to buyer

```

```
# Commit message with body

chore: drop support for Node 6

Node 6 removed from the build process. Removed 
obselete dependencies.

Reviewed-by: username
```

More information on conventional commits and associated benefits can be found on the official website:
https://www.conventionalcommits.org/en/v1.0.0/#summary


## 6. Creating a Pull Request

When your task is complete:

1. Push your changes to GitHub:
   - In GitHub Desktop, click "Push origin"
   - Or use the Source Control panel in VS Code
2. Click "Create Pull Request" in GitHub Desktop
3. Fill in the pull request template using the following structure:

```
# TASK: [Brief Task Description]

Closes #[issue-number]

## Changes
- [Brief bullet points summarising key changes]

## Details

### Added
- [New features or functionality added]

### Refactor
- [Changes to existing code structure or implementation]

### Fixed
- [Bug fixes implemented]
```

Example:
```
# TASK: UI/UX Improvements

Closes #142 

## Changes
- Modified Manager dashboard
- Allow for starting the app with an empty database and modified the README
- Changed the homepage layout

## Details

### Added
- Error message served to manager's attempting to set auction fee over 100%
- Allow starting the application with an empty database
- Loading spinner to slow processes

### Refactor
- Changed default auction heading to live auctions
- Auctions now ordered by live auctions ending soonest
- Left-aligned experts on the chat interface

### Fixed
- Commission income no longer calculated retroactively
- Messages now explicitly ordered by sent time
- Removed extraneous scrollbars on Windows
```

4. Move the task to 'In Review' on the project Kanban board

## 7. Review Process

1. Alert @ldarnbr through Teams/WhatsApp for review
2. Address any feedback or requested changes
3. Once approved and merged, begin work on your next task as above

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
