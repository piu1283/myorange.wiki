## Introduction
### how to clone the repository
- find a directory in your computer, then use `git clone git@github.com:piu1283/myorange.git`

### how to use git
- [git-tutorial](https://product.hubspot.com/blog/git-and-github-tutorial-for-beginners)
- or you can find other material on the internet.

### default branch
We have one default branch `master`. You cannot push any code directly to this branch, the same as the branch `dev`.

### `dev` branch
This is a branch for development, all new code will be merged into this branch before they show up in `master` branch.

### your individual branch
Everyone should have their own branch. It should be the abbreviation of their name.
> eg. Chen Chen -> cc 

### two types of branch
1. your local branch
2. remote branch

> the local branch and remote branch can be the same name.

## Process of developing and pushing your code
### keep up-to-date with `dev`
1. when you start developing for a new feature, you should start with the latest `dev` code.  

use `git checkout -b ${local_branch_name} origin/${remote_branch_name}` to fetch remote branch to local and create a local branch with same name.

2. Everyday use `git pull origin dev` to make local code up-to-date with remote branch.

### when you finish coding
If you want to push your code:
1. First, you should pass all the unit-tests.
2. Then you should push *all* the code to *your remote branch*, use `git push -f origin ${local_branch_name}:${your_remote_branch_name}` to push your code into the remote branch. `-f` means force push, will delete all commit in your remote branch and replace with the commits of your local branch.

### pull request
1. After you push your latest code in your remote branch, you should do a `pull request` in the GitHub page to request a merge from your branch to `dev`.
2. Then wait for approval for your request.
3. If there is some code needed to be changed, you should redo all the process after revising your code.