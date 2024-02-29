# Lab 1 Tasks

## Teams assignments

* Fill in the [teams assignment form](https://docs.google.com/spreadsheets/d/14BRxordlWwpxtTDZDOau8Q-kI_7wcIqNJ0iI98EgV3E/edit?usp=sharing):
  - If you're already on the list, please make sure all the data is accurate.
  - If you're not on the list, add yourself at the end of it by following the steps below:
    1. Organize in teams of 4 people. Choose a name for your team. Register it under the _Team name_ column.
      🎯 If you don't choose a team, you will be randomly assigned to one by next week.
    1. Toghether with the rest of the team, choose a project. You will be working on it for the whole semester, so choose wisely. The project name should be specified under the _Project_ column.
* Throughout the semester, each team member owns and contributes to a distinct piece/feature of the project. By the end of the semester (final evaluation), you'll have to clearly specify what areas you contributed on under the _Contributions_ column
* Choose one of the available time slots for the labs (same slot for the entire team). Specify it under the *Lab Group (Gr_1/Gr_2)* column.
  - Gr_1, Thursday, 10:00-12:00, L-309
  - Gr_2, Friday, 10:00-12:00, L-308

## Project description

Once you forked the repo and decided on your project, update your service's `README.md` to include a detailed description of your service. This should be 1-2 paragraphs outlining the MVP you aim to deliver, both in terms of features and architecture, integration, etc.


## Project setup

The starter project is a Spring-based Java project. For this course we will be using [GitHub Codespaces](https://github.com/features/codespaces) for deploying the service to a development environment. The project setup is Docker-based, so local development should be straight-forward. However, please note that lab support for local environments will be offered on a best-effort basis, due to the many moving pieces involved in each students' own setup.

You can find a quick video intro to Codespaces as it relates to this specific course on YouTube:

[![GitHub Codespaces intro](https://img.youtube.com/vi/-9ePlxz03kg/0.jpg)](https://www.youtube.com/watch?v=-9ePlxz03kg "GitHub Codespaces intro")

### GitHub setup

* Create a GitHub organization for your team in [GitHub](https://github.com/settings/organizations). Create a team, add your team members in it. You should then add the team to each repository you create/fork under this organization. Please provide Admin access for the team.
* Create a Fork for the [`UNIBUC-PROD-ENGINEERING/service`](https://github.com/UNIBUC-PROD-ENGINEERING/service) repository. Make sure you create it in your organization.
* Get familiar with [git](https://www.atlassian.com/git/tutorials). If you are already, please make sure you follow the guidelines below.


## Contribution guide for Git

* To understand how git works: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F
* Use [trunk-based development](https://launchdarkly.com/blog/introduction-to-trunk-based-development/) as branching model. The end goal is to have small feature branches and frequent PRs merged directly to the main trunk.
* For any change create a new (feature) branch. Commit all changes in your branch using as few commits as possible.
  ```bash
  git checkout -b <branch_name> # create a new branch having the current branch state as starting point
  git checkout <branch_name>    # change current working branch to <branch_name>
  ```
* Create a pull request from it against the “main” branch. Always use PRs to merge your work into the "main" branch.
  ```bash
  git status                                # check all the changes in the current branch
  git add .                                 # add all the current changes in the next commit
  git add file1 file2                       # all only changes from file1 and file2 in the next commit
  git commit -m "<relevant commit message>" # make the commit

  #make sure you have the latest changes on the main branch (or the branch against which you want to open the PR)
  git fetch
  git pull origin main:main

  git rebase master # make sure the current working branch is up to date with the main branch (or the branch against which you want to open the PR)

  git push origin <branch_name>:<branch_name>
  ```
* Use the following naming convention for your branches:
  * e.g. `feature/add-login`
  * e.g. `bugfix/fix-login`
* Use clear commit messages:
  * e.g. `[DOC] Add details to Readme.md`
  * e.g. `[API] Add login feature`
* Reduce all commits to 1 on your feature branch before merging the PR (using rebase and squash).
* Each PR must be reviewed and approved by at least one team member before being merged into the main branch. 
