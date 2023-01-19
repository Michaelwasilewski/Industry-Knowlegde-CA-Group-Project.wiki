# Guidelines for different steps of our WorkFlow:

## Jira:
* Read the ticket assigned to you, don't do more than is described.
* Need clarification: In issue, add a comment with Scrum masters <@name>
* Need help?: In issue-ticket, add the "helpWanted" label, and write a comment with a description, keep it short and sweet.
* Need new issue?:  
![copy-jira-issue-link](https://user-images.githubusercontent.com/60813876/213447963-47ec8851-8006-45b8-b8c0-6951d1cd2499.png)

## Repository:
* Do not fork the project, but work on branches on the main project.
* Create your branch in the issue ticket on JIRA.
* Remember to fetch/pull the remote to your local repo and switch to new branch you created in Jira. 
* Upload images and icons in the "Public/img" folder

## Pull Requests:
* Commit and push your changes with the Jira-created branch to the GitHub repo.
* In GitHub repo: Add a comment to your pull request that contains Jira-IKCG-<issue nr> and a link to the issue ticket on the Jira board.
* Assign yourself under **<Assignee>** and the QAs under **<Reviewers>**.
![in-github-after-push-commit-locally](https://user-images.githubusercontent.com/60813876/213447993-cc32b9f3-03b1-4ba1-822e-e65f75fc21e8.png)

Info under is from chat GTP: 
## There are several ways to review code in GitHub, but some of the best practices include:

1. Using the pull request feature: When a developer wants to make changes to a project, they can create a "pull request" in GitHub. This allows other team members to review the code changes and provide feedback before they are merged into the main branch.

2. Reviewing the code changes in the "diff" view: GitHub has a built-in feature that allows you to view the changes made to a file in a "diff" format. This makes it easy to see what lines of code have been added, removed, or modified.

3. Using inline comments: GitHub allows you to leave comments on specific lines of code within a file. This is helpful for pointing out specific issues or suggesting changes.

4. Assigning reviewers: When creating a pull request, the creator can assign specific team members to review the changes. This is a good way to ensure that the right people are reviewing the code.

5. Reviewing the code on a local machine: Pulling and reviewing the code locally on a developer's machine is also a good practice, this way the developer can run the code and test it, which will give more insight into the code changes.

It's important to remember that code review is a team effort and everyone should be able to provide constructive feedback to help improve the codebase.