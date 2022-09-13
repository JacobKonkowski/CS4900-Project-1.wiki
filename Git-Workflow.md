### Git Workflow

#### Pulling recent changes.
1. `git pull`

#### Starting work on an issue.
2. Go to the issue's page.
3. Make sure the issue is assigned to yourself in the 'Assignee' section.
4. In the 'Development' section, click 'Create a branch' if one is not assigned or click the gear to link a branch if you already started. If a branch is already assigned, you can check out the branch with `git checkout BRANCH_NAME`.
5. If a branch doesn't exist, create a new branch with the issue number and milestone prefix 'MILESTONE_PREFIX-####'.
   1. Milestone prefix can be found in square brackets in the milestone's name.
6. Begin working on issue.

#### How to commit changes
2. Check for unstaged changes: `git status`
3. Add any unstaged changes to commit : `git add Dir1/Dir2/file.py`
4. Create commit: `git commit -m 'Detailed Message'`

#### How to push changes and create a pull request after changes have been commited.
1. Make sure you are on your issue's branch with your commited changes.
2. Rebase main's changes: `git rebase main`
   1. `error: cannot rebase: You have unstaged changes.`: Add and commit unstaged changes or run `git stash` to stash them for now.
   2. `error: cannot rebase: Your index contains uncommitted changes.`: Commit staged changes or run `git stash` to stash them for now.
3. If you get the message `Current branch MILESTONE_PREFIX-#### is up to date.`, the rebase was successful. Make sure you are on your issue's branch and run `git push --set-upstream origin MILESTONE_PREFIX-####`.
4. To unstash your changes, run `git stash pop`
5. Go to [Pull Requests](https://github.com/JakeKonkowski/CS4900-Project-1/pulls).
6. If you see `MILESTONE_PREFIX-#### had recent pushes X minutes ago` and the branch is the one you were working on for an issue, click 'Compare & pull request'.
   1. If you don't see your branch, click 'New Pull Request'.
   2. The base branch should be 'main'. Change the compare branch to the branch you were working on.
   3. Review your changes and click 'Create pull request'.
7. Give the pull request a good title. I'd recommend it being relevant to the issue title and your changes.
8. For the description, follow the below format to ensure that the pull request will close the related issue: <br>
`Closes #ISSUE_NUMBER`<br>
`Description: Description detailing changes.`<br>
`Testing: Methods used for testing this code.`
9. In the 'Reviewers' section, you can select everybody or at the least a couple of people to review your changes.
10. In the 'Assignee' section, assign yourself.
11. In the 'Label' section, assign the appropriate label.
12. In the 'Milestone' section, assign the appropriate milestone.
13. Review your changes and pull request.
14. Click 'Create pull request'

#### Merging a pull request
1. Make sure at least 2 people on the team have reviewed and approved your changes. This is a requirement in the branch rules.