### Branches

- remote branch that actually exists in the remote repository. 
- local snapshot of that remote branch (that is the data about remote repository, its branches, changes and references since last `git fetch`).
- local branch.

### local branch can be
- just a local branch.
- remote tracking branch (a branch tracks the remote branch, usually with the same name, e.g. local branch `GUI` vs the remote branch `origin/GUI`.

### remote tracking branch
a [remote tracking branch](https://stackoverflow.com/a/1070851/6309) is a local branch that references a remote repo branch. for a branch to be "remote tracking" it needs to have the upstream set. In your IDE it is usually set up automatically: when you create a branch and push it creates and pushes to the remote branch on the origin with the same name. When you do "Project update" in your IDE it creates local branches with same names as the remote and sets the remote branch to be their upstream branch (sets up tracking).
you can list your branches and see which remote branches they track with the command:
```bash
git remote show origin
```
This command may help detect such discrepancies as here the tree-plotting branch has ended up having a remote setup for push only and pulling did not work for that branch:
![image](https://github.com/user-attachments/assets/02f450a2-c711-40fd-aace-84d44df16f43)

### stale branch
A stale branch is a remote tracking branch which no longer tracks anything because the actual branch in the remote repository has been deleted. In the above screenshot there's still `GUI` branch in my local branches, but I know it has been deleted on the remote. I know that this branch will not longer be of use, since it has been replaced with a cleaned and rebased `GUI-dev` and can be removed. I know it is only a local branch and does not track a remote, as we can confirm in the IDE (you can see there is no remote branch `origin/GUI` indicated next to the `GUI` branch as there is next to others:

![image](https://github.com/user-attachments/assets/50ec691c-b074-4bde-98fb-9b9efdf3a445)

You can also check whether a branch tracks any remote branch with the command:
```bash
git branch -vv
```
![image](https://github.com/user-attachments/assets/b884183a-69e3-4a7f-aaa8-8ebc48338460)

I deleted the local stale branch `GUI` and I start work my new branch `tree-plotting-mod` where I will modify things introduced in branch `tree-plotting` and push it to the remote repository afterwards. Before I push my branch it is not yet linked to track remote branch as you can see on the screenshot, but it will be tracking the branch on origin as soon as I push it. 

![image](https://github.com/user-attachments/assets/de3b2342-25a1-4deb-ad37-dc4a0e7ed3cf)

You can "branch-off" any branch or commit in the middle of the branch you wish. I.e. If you wish to start from a commit X on branch dev because it contains just the changes you need, choose "New Branch" right clicking on the commit in your IDE or do it via GitHub interface. Do not forget to do fetch if you do it on remote, else you may not yet see the newly created remote branch in your IDE (IDE may also do it automatically at certain time interval).

### origin
In Git, "origin" is a shorthand name for the remote repository that a project was originally cloned from. More precisely, it is used instead of that original repository's URL - and thereby makes referencing much easier. 
For example you might have noticed that your IDE's "git view" lists remote and local branches separately from the remote-tracking branches (e.g. PyCharm) and all the remote branches are prefixed with the `origin/`, or you may use the `git branch -r` command in your terminal to list all the branches that are present on the remote. 

```bash
git branch -r
```
_The above command lists all the remote branches that are currently cached on your system's git._

```bash
git fetch
git branch -r
```
- `git fetch`: updates the view of remote branches.
- `git branch`: lists branches (by default it lists only local branches with non info about tracking).
- `-r`: from "remote", it a flag to the `git branch` command that makes it list remote branches instead.

In case you want to display more information about local branches and the tracking information (so which remote branch each of the local branches tracks).

### force-pushes on feature branches

You might've noticed the problem when we were first practicing git and made toy commits and PRs on our dev branch and force-push was required to clean it all up.
Force-pushing means overwriting history of commits. How version control works it let's you track what happens step by step, but if you commit something wrong (e.g. your credentials) and need to necessarily get rid of it, you do force-push to overwrite commits, get rid of some, etc. Force-pushing is useful for a single person working on their own to modify commit history as they wish, in collaborative environment it causes just the type of problems we experienced. 

It is still very useful to put those little changes we forgot about into a single commit back in history of our branch that we'd otherwise need to create a separate commit for or sneak elsewhere(not a good practice). Undoubtedly it helps having things organised. That is why it is used and it is fine to use it on your own branch.

I want to show a simple little trick to get the latest updates from your colleague's branch without having to worry about facing the problem of disparate history between what you have locally (previous version of your colleague's branch) and what is the newest version of your colleague's branch—and it does not involve deleting your local version of it. 
_**Simply checkout the `origin/your-colleagues-branch` and that's it!**_