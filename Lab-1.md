# Lab 1 - Project Setup & Git Workflow

## Introduction and Resources

Welcome to the Production Engineering course! This course will help you understand how to build, test, deploy, and monitor production-ready applications. Throughout this semester, you will work on a real-world project, implementing core functionality and the entire ecosystem around it: testing, monitoring, alerting, CI/CD pipelines, and more.

This first lab is about setting up your project, understanding the development workflow, and getting familiar with the tools and practices you'll use throughout the semester.

### Objectives

The objectives of this introductory lab are:
- Form teams and select projects for the semester
- Understand the project requirements
- Learn and practice Git workflow and collaboration best practices

### Important Notes

> **Note:** We encourage an informal, collaborative atmosphere. Ask questions, help your colleagues, and discuss with your teaching assistants. Learning is a team effort!

> **Warning:** Throughout the semester, each team member must own and contribute to a distinct feature/component of the project. Individual contributions will be evaluated based on pull requests and code reviews.

---

## Part 1: Team Organization (Can be completed as homework)

This entire section can be started in the lab and completed as homework before Lab 2. Take the time you need to form teams, discuss project options, and plan your work distribution carefully.

### Task 1.1: Team Formation and Registration

**Objective:** Form teams and register your team information.

**This task can be started in the lab and finalized as homework before Lab 2.**

**Steps:**

1. **Form your team**
   - Organize into teams of **3 people**
   - Choose a creative team name that reflects your project or team spirit

2. **Fill in the [teams assignment form](https://docs.google.com/spreadsheets/d/1ICpgSLfLecEJhuuieBaD7i1gFtrUp62JFol5BXfCvfM/edit?usp=sharing)**

3. **Choose your lab time slot**
   - All team members must attend the same lab session
   - Available slots:
     - Gr_1, Miercuri, 08:00-10:00 (L-404)
     - Gr_2, Miercuri, 10:00-12:00 (L-404)
     - Gr_3, Marti, 08:00-10:00 (L-509)
     - Gr_4, Marti, 10:00-12:00 (L-404)


### Task 1.2: Project Selection

**Objective:** Choose a project that you'll work on throughout the semester.

**Requirements:**

Your project should be:
- A **Software-as-a-Service (SaaS)** application exposing functionality through REST APIs (frontend is **not** required)
- **Moderately complex** - not too simple, but not overly complicated. Application should contain some business logic (to test starting Lab 4) and multiple entities.
- Connected to a **persistent database** (MongoDB)
- Something you're interested in building!

**Examples:**

- Book library with borrowing system
- Restaurant ordering system with menu management

**Before Lab 2, ensure your team has:**
- Agreed on a final project choice
- Updated the team assignment form with the project name
- Discussed the main features to implement

### Task 1.3: Contribution Planning

**Objective:** Plan how each team member will contribute to the project.

Each team member must own distinct features or components. 

**Example for a Book Library:**
- **Member 1:** Book catalog management (add, search, update books)
- **Member 2:** Member management (register, update member info)
- **Member 3:** Borrowing system and reservation features

**Key considerations:**
- Equal distribution of work
- Relatively independent features to avoid blocking
- Identify dependencies between features early

> **Important:** By the end of the semester, you must specify your individual contributions in the team assignment form.

---

## Part 2: GitHub Setup and Repository Configuration

### Task 2.1: Create GitHub Organization

**Objective:** Set up a GitHub organization for your team.

**Why an organization?** Organizations allow better team management, shared repositories, and team-based permissions.

**Steps:**

1. Navigate to [GitHub new organization page](https://github.com/account/organizations/new?plan=free)
2. Name your organization (can match your team name)
3. Fill in the required information

### Task 2.2: Create a Team within the Organization

**Steps:**

1. Go to your organization page on GitHub
2. Click on **Teams** tab
3. Click **New team**
4. Name your team (e.g., "Core Developers")
5. Add all team members to this team (they will need to accept the invitation sent to their email)
6. Set appropriate permissions (Owner role)

### Task 2.3: Fork the Starter Repository

**Objective:** Create a copy of the starter project in your organization.

**Steps:**

1. Go to the starter repository: [`UNIBUC-PROD-ENGINEERING/service`](https://github.com/UNIBUC-PROD-ENGINEERING/service)
2. Click the **Fork** button (top right)
3. **Important:** Select your **organization** as the owner (not your personal account)
4. Keep the repository name as `service` or change it to match your project
5. Click **Create fork**

### Task 2.4: Configure Team Access

**Steps:**

1. Go to your forked repository
2. Navigate to **Settings** → **Collaborators and teams**
3. Click **Add teams**
4. Select the team you created
5. Grant **Admin** role to the team
6. Save changes

> **Checkpoint:** All team members should now have admin access to the forked repository. Verify by having each member access the repository.

---

## Part 3: Understanding the Development Environment

### Task 3.1: GitHub Codespaces Introduction

**What is GitHub Codespaces?**

GitHub Codespaces provides a complete, cloud-based development environment. It's essentially VS Code running in the cloud with all dependencies pre-installed.

**Why use Codespaces?**
- Consistent environment for all team members
- No local setup required
- Works on any machine with a browser
- Pre-configured with all necessary tools
- Fast to spin up and tear down

**Video Tutorial:**

Watch this quick introduction to GitHub Codespaces for this course:

[![GitHub Codespaces intro](https://img.youtube.com/vi/-9ePlxz03kg/0.jpg)](https://www.youtube.com/watch?v=-9ePlxz03kg "GitHub Codespaces intro")

Only difference is that the `/hello-world` endpoint in the video is no longer present, but you can instead test the app after starting it by navigating to `/api/users` instead.

> **Note:** Lab support for local development will be offered on a best-effort basis due to the complexity of different local setups. We strongly recommend using Codespaces.

### Task 3.2: Creating Your First Codespace

**Steps:**

1. Navigate to your forked repository on GitHub
2. Click the green **Code** button
3. Select the **Codespaces** tab
4. Click **Create codespace on main**
5. Wait for the environment to initialize (first time takes 2-3 minutes)
6. Your VS Code environment will open in the browser

**What you'll see:**
- File explorer on the left
- Editor in the center
- Terminal at the bottom
- Extensions pre-installed

> **Tip:** You can create multiple codespaces if needed, but remember to delete codespaces after using them to avoid hitting storage and compute limits.

### Task 3.3: Local Development Setup (Optional)

Follow [PREREQUISITES.md](https://github.com/UNIBUC-PROD-ENGINEERING/service/blob/main/PREREQUISITES.md) describing local setup for OS-X / Ubuntu or inside WSL / a virtual machine.

> **Recommended:** We encourage students to set up local development environments. Local development is typically faster than Codespaces and provides a better development experience. However, this may require solving some setup issues on your own. We can help if you encounter problems, but support will be provided on a best-effort basis.

---

## Part 4: Git Workflow and Best Practices

### Task 4.1: Understanding Trunk-Based Development

**What is Trunk-Based Development?**

Trunk-based development is a branching model where developers collaborate on code in a single branch called `main` (the trunk), using short-lived feature branches that are merged frequently.

**Key Principles:**
- Small, frequent commits to the main branch
- Short-lived feature branches (ideally 1-2 days max)
- Continuous integration
- Always keep `main` branch in a working state

**Benefits:**
- Reduces merge conflicts
- Encourages continuous integration
- Faster feedback loops
- Simplifies collaboration

**Workflow Diagram:**

```
main branch (trunk):  ●━━━━━●━━━━━●━━━━━●━━━━━●
                           ╱      ╱      ╱
feature branches:      ●━●    ●━●    ●━●
                      (short-lived)
```

### Task 4.2: Git Branch Naming Conventions

**Use descriptive names with prefixes:**

✅ **Good examples:**
- `feature/add-user-authentication`
- `bugfix/correct-date-formatting`

❌ **Bad examples:**
- `my-branch`
- `test`

### Task 4.3: Creating and Working with Branches

**Tutorial: Create a feature branch**

Let's practice by creating a branch to update the README file.

**Steps:**

1. **Ensure you're on the main branch:**

```bash
git checkout main
git pull origin main
```

2. **Create a new feature branch:**

```bash
git checkout -b feature/update-readme
```

The `-b` flag creates and switches to the new branch in one command.

3. **Verify you're on the new branch:**

```bash
git branch
```

You should see `* feature/update-readme` (the asterisk indicates current branch).

4. **Make your changes:**

Open `README.md` in the editor and make a small change.

5. **Check what files have changed:**

```bash
git status
```

6. **Stage your changes:**

```bash
# Stage all changes
git add .

# Or stage specific files
git add README.md

# Check status again and note the difference - changes now staged for commit
git status
```

7. **Commit your changes with a clear message:**

```bash
git commit -m "[DOC] Update README with project description"
```

### Task 4.4: Commit Message Conventions

**Format:**

```
[TYPE] Short descriptive message

Optional longer description if needed
```

**Common Types:**
- `[DOC]` - Documentation changes
- `[FEAT]` - New features
- `[FIX]` - Bug fixes
- `[TEST]` - Adding or updating tests
- `[REFACTOR]` - Code refactoring
- `[STYLE]` - Code style changes (formatting, etc.)
- `[CHORE]` - Maintenance tasks

✅ **Good commit messages:**
- `[FEAT] Add user login endpoint`
- `[FIX] Fix null pointer exception in todo service`

❌ **Bad commit messages:**
- `fix bug`
- `wip`

### Task 4.5: Keeping Your Branch Up to Date

**Before creating a PR, always sync with main:**

```bash
# Make sure you have latest changes from main
git fetch origin
git pull origin main:main

# Rebase your feature branch on top of main
git checkout feature/update-readme
git rebase main 
```

**What does rebase do?**

Rebase rewrites your branch's history to appear as if you created it from the current state of `main`. This creates a clean, linear history.

**If conflicts occur:**

```bash
# Git will pause and show conflicts
# Edit the conflicting files to resolve

# After resolving, stage the changes
git add <resolved-files>

# Continue the rebase
git rebase --continue

# If you want to abort
git rebase --abort
```

### Task 4.6: Pushing Your Branch

**Push to GitHub:**

```bash
git push origin feature/update-readme
```

**If you've rebased (rewritten history):**

```bash
git push origin feature/update-readme --force-with-lease
```

> **Warning:** Never force push to the `main` branch! Only use force push on your own feature branches.

### Task 4.7: Creating a Pull Request

**Steps:**

1. Push your feature branch to GitHub
2. Navigate to your repository on GitHub
3. Click **Pull requests** tab
4. Click **New pull request**
5. Set:
   - **Base and Head repository** your organization's repo (not in `UNIBUC-PROD-ENGINEERING` - this is the original template project which was forked)
   - **Base branch:** `main`
   - **Compare branch:** your feature branch
6. Fill in the PR template:
   - **Title:** Clear, descriptive title
   - **Description:** 
     - What changes were made?
     - Why were they made?
     - Any special considerations?
     - Screenshots if relevant
7. Click **Create pull request**

**Good PR Template Example:**

```markdown
## Description
This PR implements the user authentication feature including:
- User registration endpoint
- Login endpoint with JWT tokens
- Password hashing using BCrypt

## Changes
- Added `UserController` with registration and login endpoints
- Implemented `AuthService` for authentication logic
- Added JWT token generation and validation
- Created unit tests for all new functionality

## Testing
- All unit tests pass
- Manual testing completed with Postman
- Test coverage: 85%
```

### Task 4.8: Code Review Process

**All PRs must be reviewed before merging!**

**As a PR author:**
1. Create a clear, focused PR
2. Request review from at least one team member
3. Be responsive to feedback
4. Make requested changes
5. Mark conversations as resolved when addressed

**As a reviewer:**
1. Review code thoroughly
2. Check for:
   - Code correctness
   - Following coding standards
   - Clear variable/function names
   - No commented-out code
3. Provide constructive feedback
4. Approve if everything looks good
5. Request changes if issues found

**GitHub Review Options:**
- **Comment:** General feedback
- **Approve:** Code looks good, ready to merge
- **Request changes:** Issues that must be addressed

### Task 4.9: Merging Pull Requests

**Before merging, ensure:**
- At least one approval from a team member
- All discussions resolved
- Branch is up to date with main

**Merge methods:**

The following merge options are available on GitHub (at bottom of PR page - green arrow to the right of "Merge pull request" button):

1. **Squash and merge:**
   - Combines all commits into one
   - Keeps main branch history clean

2. **Rebase and merge:**
   - Replays commits on top of main
   - Maintains individual commit history

3. **Create a merge commit:**
   - Creates a merge commit
   - Preserves complete branch history - all commits from the feature branch are kept as they are

We recommend using **Squash and merge** for feature branches to keep the main branch history clean and isolate each PR to a single commit.

This can be configured as the default in the repository settings under **Settings** → **General** → **Pull Requests** → Leave only **Allow squash merging** checked.

**After merging:**

```bash
# Switch to main and pull latest changes
git checkout main
git pull origin main

# Delete the feature branch locally
git branch -d feature/update-readme

# Delete the remote branch (optional, GitHub itself will prompt you to delete the remote branch after merging)
git push origin --delete feature/update-readme
```

Github can be configured to automatically delete the remote branch in the repository settings under **Settings** → **General** → Check **Automatically delete head branches**.

---

## Part 5: Project Documentation

### Task 5.1: Write Project Description

**Objective:** Document your project in the README.md file.

Now that you've practiced Git workflow, let's create a real PR to update your project's README.

**Steps:**

1. **Create a feature branch:**

```bash
git checkout main
git pull origin main
git checkout -b feature/add-project-description
```

2. **Edit `README.md`:**

Update the README with your project description. Add this template before the existing README content:

```markdown
# [Your Project Name]

## Team
- **Team Name:** [Your team name]
- **Members:**
  - [Member 1 Name] - [Primary responsibilities]
  - [Member 2 Name] - [Primary responsibilities]
  - [Member 3 Name] - [Primary responsibilities]

## Project Description

[Write 2-3 paragraphs describing your project]

### Key Features
- [Feature 1]
- [Feature 2]
- [Feature 3]
- [Feature 4]

### Technical Stack
- **Backend:** Spring Boot (Java 21)
- **Database:** MongoDB
- **API:** RESTful
- **Testing:** JUnit, Mockito, Cucumber
- **Monitoring:** Prometheus, Grafana
- **Deployment:** Docker

## Contributing

All team members follow trunk-based development:
1. Create feature branch from `main`
2. Make changes and commit with clear messages
3. Create PR and request review
4. Address feedback
5. Merge after approval
```

3. **Save and commit:**

```bash
git add README.md
git commit -m "[DOC] Add project description"
```

4. **Push and create PR:**

```bash
git push origin feature/add-project-description
```

5. **Go to GitHub and create a Pull Request**

6. **Request review from team members**

7. **After approval, merge the PR**

---

## Homework Assignment

### Requirements

Before the next lab, you must:

1. **Complete all mandatory tasks in this lab**
   - Team formed and registered
   - GitHub organization and repository set up
   - All team members have access
   - Project description added to README (can use placeholder if project not finalized)

2. **Finalize project selection (Task 1.2)**
   - Have thorough team discussions about project options
   - Research similar projects for inspiration
   - Make a final decision on which project to build
   - Update the team assignment form with final project choice

3. **Complete contribution planning (Task 1.3)**
   - Discuss and agree on feature division among team members
   - Document who will implement which features
   - Identify dependencies between features
   - Update the team assignment form with preliminary contributions

---

## Useful Resources

### Git and GitHub
- [Git official documentation](https://git-scm.com/book/en/v2)
- [Trunk-based development](https://trunkbaseddevelopment.com/)
- [GitHub Pull Requests guide](https://docs.github.com/en/pull-requests)
- [Writing good commit messages](https://chris.beams.io/posts/git-commit/)

### Development Environment
- [GitHub Codespaces documentation](https://docs.github.com/en/codespaces)

### Collaboration Best Practices
- [Code review best practices](https://google.github.io/eng-practices/review/)
- [Effective pull requests](https://www.atlassian.com/blog/git/written-unwritten-guide-pull-requests)

---

<details>
<summary><b>Summary (Click to expand)</b></summary>

In this lab, you:
- Formed teams and selected projects
- Set up GitHub organization and repository
- Learned Git workflow and trunk-based development
- Created your first pull requests
- Documented your project

</details>

**Next lab:** We'll dive deep into the codebase, understand how Spring Boot works, and start implementing your project's features.

---
