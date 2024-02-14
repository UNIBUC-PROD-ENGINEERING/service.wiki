# Lab 1 Tasks


* Go to ["Prod-Eng-Teams" page ](https://adobe.sharepoint.com/:x:/r/sites/Unibuc-Team/_layouts/15/Doc.aspx?sourcedoc=%7BA79C92BD-8398-43B8-9AEE-DA66685693F0%7D&file=Prod-Eng-Teams.xlsx&action=default&mobileredirect=true).
  - If you're already on the list, please make sure all the data is accurate.
  - If you're not on the list, add yourself at the end of it by following the steps below.

* Organise in teams of 4 people. Choose a name for your team. Register it under column *Team*.
If you don't choose a team, you will be randomly assigned to one by next week.

* Choose together with the rest of your team a project. You will be working on it for the whole semester, so choose wisely.
The project name should be specified under *Project* column.
 
* Throughout the semester, each team member owns and contributes to a distinct piece/feature of the project. By the end of the semester (final evaluation), you'll have to clearly specify what areas you contributed on under column *Contributions*.

* Choose one of the available time slots for the labs (same slot for the entire team). Specify it under the *Lab Group (1/2/3/4)* column.
  - 1 is for TBD
  - 2 is for TBD
  - 3 is for TBD
  - 4 is for TBD




* Set up your local environment using ["PREREQUISITES"](https://github.com/UNIBUC-PROD-ENGINEERING/service/blob/main/PREREQUISITES.md).

* Create a GitHub organization for your team in ["GitHub"](https://github.com/settings/organizations). Create a team, add your team members in it. You should then add the team to each repository you create/fork under this organization. Please provide Admin access for the team.

* Create a Fork for this repository ["UNIBUC-PROD-ENGINEERING/service"](https://github.com/UNIBUC-PROD-ENGINEERING/service). Make sure you create it in your organization.

* Get familiar with ["Git"](https://www.atlassian.com/git/tutorials). If you are already, please make sure you follow the guidelines below.


# Contribution guide for Git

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
