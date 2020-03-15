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

### Daily routine

1. Update your local copy of the base branch.

```shell
git fetch origin sprint/current
```

> At that point, being the latest fetched branch, origin/sprint/current is also available under the name FETCH_HEAD.

2. Either merge FETCH_HEAD into your local issue branch or rebase your local issue branch to FETCH_HEAD.

```shell
git merge FETCH_HEAD
```

or

```shell
git rebase FETCH_HEAD
```

3. Resolve conflicts, if any, and commit the conflict resolution.

4. Code, commit and push to origin as much as you want.

> If you chose to rebase at step 1 instead of merging, you'll have to force push your changes.

### Promotion of your work

1. Squash your changes into a single commit:

**You don’t want to keep track your commit messages**

```shell
git reset origin/release/sprint/current
```

**You want to keep track of your commit messages**

```shell
git rebase -i origin/release/sprint/current
```

2. Create the branch that will be promoted.

```shell
git checkout -b [name of the branch]
```

3. Push that branch to origin.

```shell
git push origin HEAD
```

4. Open a Pull Request targetting sprint/current.

## Working on an unplanned release issue

[TBD]

© 2020 Nightly Commit. All rights reserved. | Powered by Wiki.js