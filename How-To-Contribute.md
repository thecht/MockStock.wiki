## Ways to Contribute
Here are two ways to contribute to the project using GitHub and GitHub Desktop, both of which are detailed below. Please take note of the Contribution Workflow Guidelines section of the document.

(1) Contribute as a collaborator by directly pushing to feature branches in the repo. (Collaborator status necessary.) 

(2) Contribute as a non-collaborator by forking the repo and submitting pull requests. (Collaborator status not necessary.)

#### 1 - Contributing as a Collaborator - Basic Workflow

1. Clone the repo locally. (In GitHub's web interface, clone the repo by clicking "Clone or Download" and then "Open in Desktop." It should open in GitHub Desktop, if installed, and you can specify the download destination folder.)
2. Make a new branch. (Click the "Current Branch" button at the top of the GitHub Desktop client, and create your new branch for the code you plan to write. Try to adhere to the Contribution Workflow Guidelines listed further below in the document.)
3. Write your code. (Your code changes should be reflected in the Desktop application as you write them. Commit your changes with the button in the bottom left, and write a short, apt title for your commit.)
4. Publish your feature branch to the main repo. (Just click the "Publish" button at the top of the app to push this branch onto the main repo.)
5. When your feature, bug-fix, or refactor is complete, create a Pull Request using GitHub's web interface. (Select your branch in the web interface. Then click "Pull Request", which can typically be found underneath the green "Clone or Download" button. Request for the code to be merged into "dev," and then when the code is reviewed, it will be pulled into the project and the branch will be closed. If you need to continue working on the branch after submitting a Pull Request, please close the Pull Request so your branch doesn't get deleted prematurely. NOTE: If GitHub's interface says your request cannot automatically be merged, this means there are merge conflicts and your pull request is likely "stale." If this happens, please clean it up, and then resubmit the pull request.)

#### 2 - Contributing as a Non-collaborator - Basic Workflow

1. Through GitHub’s web interface, “fork” the main repo to your personal GitHub account. (Use the “Fork” button on the main repo at the top right of the page. This sets up your own “version” of the repo on your account.)
2. Clone YOUR version of the repo to your machine, enter the URL and specify local folder. (From GitHub Desktop, click File -> Clone Repository.)
3. Create a new branch for the feature or fix you want to work on. (In GitHub Desktop, click the current branch dropdown and create the new branch there.)
4. Code your new feature. (You should see changes in your GitHub desktop application, indicating which files changed, and what the changes are, along with the option to commit them.)
5. Commit your changes and publish your branch to your personal forked version of the repo. (Use the commit button in the bottom left hand of GitHub desktop to commit. Use the Publish button near the top to push this to your repo.)
6. When ready, create a Pull Request for your feature. (On GitHub's site, in your forked version of the repo, go to create a pull request by clicking “Compare & Pull Request.” You can choose to pull the code into a branch on the main repository. To comply with our Contribution Workflow Guidelines, either pull into a new branch or request to pull into the "dev" branch. Enter some details about the changes you’ve made. The owner of the main repo will then need to approve the pull request, and the code will be merged in. NOTE: If GitHub's interface says your request cannot automatically be merged, this means there are merge conflicts and your pull request is likely stale. If this happens, please clean it up, and then resubmit the pull request.)

## Contribution Workflow Guidelines

#### Branching

When writing a new feature, bug-fix, or refactor, create a new branch with an understandable name, like "feature-[insertFeatureHere]" or "bugfix-[insertTitleForBugHere]" or "refactor-[typeOfCodeRefactoredHere]". (NOTE: You can create this branch in your local repo with GitHub desktop by clicking the "current branch" button at the top.)

Branch your new features off of 'dev', and rebase off of 'dev' if your branch becomes stale.

Pull requests into the repo's 'dev' branch. This is a staging area that will eventually be pulled into master after we develop several features and clean them up.

#### Avoiding Merge Conflicts

###### Keeping your forked Master & Dev Branches in Sync

If you are contributing as a non-collaborator, you may sometimes notice your local repo’s master branch becomes out of sync with the main repo’s master branch (since new code is being pulled into the master branch, and your local branch remains the same.) And it isn’t very efficient to constantly delete and re-fork your forked repo! If you notice your local repo has become out of date, then please try to keep your local master branch in sync to help avoid merge conflicts. One way to do this through GitHub’s web interface is by following this tutorial: https://stackoverflow.com/questions/20984802/how-can-i-keep-my-fork-in-sync-without-adding-a-separate-remote/21131381#21131381. You can also add the main repo’s master branch as a ‘remote’, to help keep them in sync, though I don’t know how to do this in the GitHub desktop app, so you may have to use the command line.

###### Cleaning Up “Stale” Pull Requests
If you notice that a feature branch you are working on has become “stale”, you will need to rebase the branch before it can be merged into the dev or master branch. An overview of the concept is reprinted below:

> When many different people are working on a project simultaneously, pull requests can go stale quickly. A "stale" pull request is one that is no longer up to date with the main line of development, and it needs to be updated before it can be merged into the project. The most common reason why pull requests go stale is due to conflicts: if two pull requests both modify similar lines in the same file, and one pull request gets merged, the unmerged pull request will now have a conflict. Sometimes, a pull request can go stale without conflicts: perhaps changes in a different file in the codebase require corresponding changes in your pull request to conform to the new architecture, or perhaps the branch was created when someone had accidentally merged failing unit tests to the master branch. Regardless of the reason, if your pull request has gone stale, you will need to rebase your branch onto the latest version of the master branch before it can be merged. 

> _Excerpt from edx-platform's "How to Rebase a Pull Request", found [HERE.](https://github.com/edx/edx-platform/wiki/How-to-Rebase-a-Pull-Request)_

Note: GitHub Desktop does not support rebasing, so you will either (A) need to use the command line, or (B) use an alternate GUI like GitKraken, which is free for students and has rebasing functionality built in.