Synopsis
========

- In early summer of 2020 it was decided to rename the "dev/master" branch to "main". This page provides the instructions to implement that.
- For context, until this decision, the "dev/master" branch has been the main branch used for synchronizing between the major hubs. The old "master" branch was originally reserved for releases but we have essentially been treating updates to "dev/master" as releases and so we are combining the roles of the old "dev/master" and "master" branches into one branch "main".

For your personal fork, to rename "dev/master" to "main"
========================================================

First, these instruction assume the remote "origin" refers to your own fork. To check that do
```
git remote -v
```
and it should show something like `git@github.com:my_github_account/MOM6.git` or `https://github.com/my_github_account/MOM6.git`.

Do the following the steps once somewhere that you have a clone of your repository. You should also do step 1 anywhere else that you have a clone.

1. Rename the branch locally with

```
git checkout dev/master
git branch -m dev/master main
```

2. Push that to your own fork at GitHub:
```
git push -u origin main
```

3. On the GitHub website, on the page for your fork, under the branches tab, you'll see that you have both "main" and "dev/master". You can safely click the red trash can for "dev/master". If you have a "master" branch you can also delete that now.

Remember to do step 1 anywhere else you have an existing clone.


If you have do not have a personal fork
=======================================

Assuming your "origin" remote has already renamed "dev/master" to "main" then you need only do
```
git checkout dev/master
git branch -m dev/master main
git branch --track origin main
```

You can not do this until the origin has actually renamed their branches.


For more info
=============
- https://github.com/github/renaming
- https://medium.com/faun/git-step-by-step-renaming-a-master-branch-to-main-16390ca7577b