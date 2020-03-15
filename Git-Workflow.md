# Git Workflow

## Working on a planned release issue

### Initial setup

1. Update your local copy of the base branch.

```shell
git fetch origin sprint/current
```

> At that point, being the latest fetched branch, origin/sprint/current is also available under the name FETCH_HEAD.

2. Create a branch from the base branch.
git checkout -b [name of the branch] FETCH_HEAD

Daily routine
Update your local copy of the base branch.
git fetch origin sprint/current

At that point, being the latest fetched branch, origin/sprint/current is also available under the name FETCH_HEAD.

Either merge FETCH_HEAD into your local issue branch or rebase your local issue branch to FETCH_HEAD.
git merge FETCH_HEAD

or

git rebase FETCH_HEAD

Resolve conflicts, if any, and commit the conflict resolution.

Code, commit and push to origin as much as you want.

If you chose to rebase at step 1 instead of merging, you'll have to force push your changes.

Publishing of your work
Squash your changes into a single commit:
You don’t want to keep track your commit messages

git reset origin/release/sprint/current

You want to keep track of your commit messages

git rebase -i origin/release/sprint/current

Create the branch that matches the project branch naming convention (To be determined)
git checkout -b [name of the branch]

Push that branch to origin.
git push origin HEAD

Open a Pull Request targetting sprint/current.
Working on an unplanned release issue
TDB

© 2020 Nightly Commit. All rights reserved. | Powered by Wiki.js