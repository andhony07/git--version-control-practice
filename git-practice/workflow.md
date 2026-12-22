# Git Workflow Practice

## Basic Git Commands

|Command|Purpose|
|-|-|
|git init|Initialize a repository|
|git clone|Clone a remote repository|
|git status|Check repository status|
|git add|Stage changes|
|git commit|Save changes|
|git push|Upload commits|
|git pull|Download and integrate changes|
|git fetch|Download remote changes|
|git log|View commit history|
|git branch|List branches|
|git switch|Switch branches|
|git merge|Merge branches|

## Repository Workflow

1. Clone the repository.
2. Create or modify files.
3. Check changes using git status.
4. Stage changes using git add.
5. Commit changes with a meaningful message.
6. Push commits to GitHub.

## Branching Practice

* Created a feature branch using git switch -c.
* Worked independently from the main branch.
* Prepared changes for a pull request.


\## Merge Conflict Resolution Practice



\- Created two separate branches: `feature/conflict-a` and `feature/conflict-b`.

\- Added the same file independently on both branches with different content.

\- Attempted to merge `feature/conflict-a` into `feature/conflict-b`.

\- Git reported an add/add merge conflict because both branches created the same file.

\- Inspected the conflict markers and manually resolved the conflict.

\- Retained both versions of the content in the final file.

\- Staged the resolved file and committed the merge.

\- Verified the merge history using `git log --oneline --graph --all`.

