## Git-Github Workflow

We can use the following workflow for our `pull-commit-review-merge` cycle:

### Git-Github - First time only setup

1. **First time only** Fork this repo through github i.e. this will create https://github.com/**your-username-here**/scikit-learn-sandbox
2. On your local computer projects directory clone your fork i.e. `git clone git@github.com:**your-username-here**/scikit-learn-sandbox.git`
3. Access the cloned repo: `cd scikit-learn-sandbox`
4. Set the upstream remote: `git remote add upstream https://github.com/Yu-Group/scikit-learn-sandbox`
5. Check the remotes: `git remote -v`. You should see:

```bash
origin	git@github.com:**your-username-here**/scikit-learn-sandbox.git (fetch)
origin	git@github.com:**your-username-here**/scikit-learn-sandbox.git (push)
upstream	git@github.com:Yu-Group/scikit-learn-sandbox.git (fetch)
upstream	git@github.com:Yu-Group/scikit-learn-sandbox.git (push)
```

### Git-Github - Typical Workflow

With the one-off setup complete we are ready to start coding! The main rule to remember is:

*Never commit/ merge new code **directly to master**!*

The typical workflow is as follows:

1. [Create](https://github.com/Yu-Group/scikit-learn-sandbox/issues) a **github issue** for every task e.g. [example](https://github.com/Yu-Group/scikit-learn-sandbox/issues/19).

* Add as many helpful links and details as possible.
* This is our main form of assigned work documentation - so use judgement on what to include.
* Typically I begin each issue with "FIX:"

e.g. **FIX: Explore Binary Tree Traversal** *Insert Issue details here*

2. Assign a person to the issue e.g. shamindras, kkumbier etc
3. Locally update master i.e.:

```bash
git checkout master
git pull upstream master  # update local master
git push -f origin master # update origin master
```

5. Create a **new branch** for the issue: `git checkout -b issue-**issue-number**-**short-description**`

e.g. `issue-17-binary-tree-traverse` is one such typical branch name. Note you are now checked into the new branch and ready to go!

6. Do your great coding here :). Commit regularly with helpful messages e.g.:

*FIX: Issue #15, create first draft of all features in decision path to the leaf node predicted leaf node values and depth of the leaf node*

7. Once you are ready to send a pull request you just commit and then run:

```bash
git checkout master
git pull upstream master  # update local master
git checkout issue-**issue-number**-**short-description** # go back to working branch
git rebase master # sync branch with upstream master
```

8. Fix any merge conflicts and then commit branch
9. You can now commit the branch as `git push -f origin issue-**issue-number**-**short-description**`
10. In the [upstream github page](https://github.com/Yu-Group/scikit-learn-sandbox) you will see the pull request.
11. Ask the reviewer to review as required. For all code review changes requested, just repeat **step 7** onwards until reviewer is satisfied
12. Once all changes are put in - the reviewer can merge the changes in upstream master
13. Then start a new issue from **Step 1** onwards!