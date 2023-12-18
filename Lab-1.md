# Lab 1 Tasks


* Go to page "Prod-Eng-Teams": https://adobe.sharepoint.com/:x:/s/Unibuc-Team/Ec3wIApUuV5LvyBm5AOrATEBM7JdiXHGNGwfJUdPCLCo8g?e=7BpclK

* Double-check if your personal information is correct and modify where necessary. If you're not on the list, please add yourself at the end of the list. We'll rearrange it later 😊.

* Organise in teams of 4 people and name your team. Specify the team you're in in column *Team*
If you don't choose a team, you will be randomly assigned to one by next week.

* Choose your team project. You will be working on this project for the whole semester, so choose wisely.
Specify the project in column *Project*.
 
* Throughout the semester, each team member will own and contribute to a distinct piece/feature of the project. By the end of the semester (final evaluation), you'll have to clearly specify what areas you contributed in in column *Contributions*.

* Choose one of the two lab slots (same slot for the whole team) and specify it in column *Lab Group(1 or 2)* as *1* or *2*, where 1 is for Thursdays 8-10, 2 for Fridays 10-12.

* Setup your local environment using the instructions in: "PREREQUISITES":https://github.com/UNIBUC-PROD-ENGINEERING/service/blob/main/PREREQUISITES.md .

* Create a GitHub organization for your team in "GitHub":https://github.com/settings/organizations. Create a team, add your team members in it, then add that team with Admin access to each repository you will add/fork under this organization.

* Create a Fork in your organization of the following repository "UNIBUC-PROD-ENGINEERING/service":https://github.com/UNIBUC-PROD-ENGINEERING/service

* Learn "git":https://www.atlassian.com/git/tutorials if you're not already familiar with it. If you are, please make sure you follow our guidelines.




# Contribution model to git - a few guidelines

* Create a Fork in your organization of the following repository "UNIBUC-PROD-ENGINEERING/service":https://github.com/UNIBUC-PROD-ENGINEERING/service
  * Use only ONE fork per team
  * inside the team use trunk-based development (i.e. small feature branches and frequent PRs): "introduction-to-trunk-based-development":https://launchdarkly.com/blog/introduction-to-trunk-based-development/   

* Use Git Pull Requests (PR) for ANY change to your application 

* For any change create a new (feature) branch 
```bash
 git checkout -b <branch_name> # create a new branch having the current branch state as starting point
 git checkout <branch_name>    # change current working branch to <branch_name>
```

* Commit all changes in your branch and create a pull request from it against the “main” branch 

```bash 
 git status                                # check all the changes in the current branch
 git add .                                 # add all the current changes in the next commit
 git add file1 file2                       # all only chnages from file1 and file2 in the next commit
 git commit -m "<relevant commit message>" # make the commit
 
 #make sure you have the latest chnages on the main branch (or the branch against which you want to open the PR)
 git fetch
 git pull origin main:main
 
 git rebase master # make sure the current working branch is up to date with the main branch (or the branch against which you want to open the PR)
 
 git push origin <branch_name>:<branch_name> 
 
```

* Use clear commit messages:  
  * e.g. `[DOC] Add details to Readme.md`
  * e.g. `[API] Add login feature`

* Keep as few commits as possible per PR  

* Reduce all commits to 1 on your feature branch before merging the PR 

* Each PR must be reviewed and approved by at least one team member before merging 
