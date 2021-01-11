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

@ricfog - here are the steps to include your new modifications to the sandwich estimator:

1. **terminal:** `cd` to your local `maars` repo
2. **terminal:** `git checkout iss-08-sandwich-vignette` to ensure you are in the correct branch. You should also type `git branch` to verify this
3. **terminal:** `git pull` to ensure you have pulled down the latest changes since your last commit
4. **terminal:** `open -a /Applications/RStudio.app maars.Rproj` which should open up a separate `maars` RStudio project
5. **RStudio:** open the `R/maa-ols.R` and modify the function
6. **RStudio:** Ensure that you add in explicit references to outside packages e.g. `Matrix`. So I believe your code will look like this:
	``` R
	comp_sandwich_var <- function(lm_object) {
	  qR <- base::qr.R(lm_object$qr)
	  J_inv <- base::chol2inv(qR)
	  X <- base::qr.X(lm_object$qr)
	  V <- t(X) %*% Matrix::Diagonal(x = lm_object$residuals^2) %*% X
	  base::return(unname(J_inv %*% V %*% J_inv))
	}
	```
7. **RStudio:** Add the `Matrix` package as a dependency for `maars` i.e. `usethis::use_package("Matrix")`
8. **RStudio:** Click inside the function, and in RStudio select `Code > Insert Roxygen2 Skeleton`. It should update the existing `roxygen2` comment with the `lm_object` parameter. You should manually remove the old, unused parameters `roxygen2` comments
8. I think it would be good to set a seed in our test file i.e. open the `tests/testthat/test-maa-ols.R` file and add a `base::set.seed(seed = )` with any value of your choice
9. **RStudio:** In the console run the line: `devtools::document();devtools::load_all();devtools::test()`. Check that everything passes. Hopefully the tests should be much faster now 👍 
10. **terminal:** Go to the top level `maars` directory i.e. you should be inside the `maars` repo again, but at the top level directory. Now run `make build_pkgdown`. Check that there are no errors.
11. **terminal:** Run `git status` and check that only the files you intended are updated, `pkgdown` will update other files as well
12. **terminal:** Run `git add --all` and then `git status` to check their status has changed correctly
13. **terminal:** Then commit e.g. `git commit -m "FT: #8 speed up sandwich estimator using QR decomposition and Matrix package`
14. **terminal:** Run `git pull` just to ensure that there are no further changes in the repo. If there are you may just have to accept and commit them i.e. `git` will open up the editor with the message and you may have to accept them and close the editor. If there are conflicts 😬 then you may have to fix them, and save and commit. Ask for help if this happens
15. **terminal:** Finally run `git push` and then go to this [PR](https://github.com/shamindras/maars/pull/10) and check that your commit appears.
16. Take a minute to celebrate your win ✌️ , but then focus, there are many more commits to go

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