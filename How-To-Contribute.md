
## Basic Workflow
Below is a workflow you can use to contribute using GitHub and GitHub Desktop.

1. Through GitHub’s web interface, “fork” the main repo to your personal GitHub account. (Use the “Fork” button on the main repo at the top right of the page. This sets up your own “version” of the repo on your account.)
2. Clone YOUR version of the repo to your machine, enter the URL and specify local folder. (From GitHub Desktop, click File -> Clone Repository.)
3. Create a new branch for the feature or fix you want to work on. (In GitHub Desktop, click the current branch dropdown and create the new branch there.)
4. Code your new feature. (You should see changes in your GitHub desktop application, indicating which files changed, and what the changes are, along with the option to commit them.)
5. Commit your changes and publish your branch to your personal forked version of the repo. (Use the commit button in the bottom left hand of GitHub desktop to commit. Use the Publish button near the top to push this to your repo.)

## Merging Code into the Main Repo

#### Pull Requests
Once you are ready to submit your feature to the main repository, do the following: On GitHub site, in your forked version of the repo, go to create a pull request by clicking “Compare & Pull Request.” You can choose to pull the code into a branch on the main repository. Enter some details about the changes you’ve made. The owner of the main repo will then need to approve the pull request, and the code will be merged in.

Note: If you notice that your pull request cannot be automatically merged, then you may need to clean it up before the merge can take place. GitHub’s web interface will tell you if it can be merged automatically or not.

#### Avoiding Merge Conflicts

###### Keeping your Master Branch in Sync

Sometimes, you may notice your local repo’s master branch becomes out of sync with the main repo’s master branch (since new code is being pulled into the master branch, and your local branch remains the same.) And it isn’t very efficient to constantly delete and re-fork your forked repo. If you notice your local repo has become out of date, then please try to keep your local master branch in sync to help avoid merge conflicts. One way to do this through GitHub’s web interface is by following this tutorial: https://stackoverflow.com/questions/20984802/how-can-i-keep-my-fork-in-sync-without-adding-a-separate-remote/21131381#21131381. You can also add the main repo’s master branch as a ‘remote’, to help keep them in sync, though I don’t know how to do this in the GitHub desktop app.

###### Cleaning Up “Stale” Pull Requests
If you notice that a feature branch you are working on has become “stale”, you will need to rebase the branch before it can be merged into the main repo. An overview of the concept is reprinted below:

> When many different people are working on a project simultaneously, pull requests can go stale quickly. A "stale" pull request is one that is no longer up to date with the main line of development, and it needs to be updated before it can be merged into the project. The most common reason why pull requests go stale is due to conflicts: if two pull requests both modify similar lines in the same file, and one pull request gets merged, the unmerged pull request will now have a conflict. Sometimes, a pull request can go stale without conflicts: perhaps changes in a different file in the codebase require corresponding changes in your pull request to conform to the new architecture, or perhaps the branch was created when someone had accidentally merged failing unit tests to the master branch. Regardless of the reason, if your pull request has gone stale, you will need to rebase your branch onto the latest version of the master branch before it can be merged. 

> _Excerpt from edx-platform's "How to Rebase a Pull Request", found [HERE.](https://github.com/edx/edx-platform/wiki/How-to-Rebase-a-Pull-Request)_

Note: GitHub Desktop does not support rebasing, so you will either (A) need to use the command line, or (B) use an alternate GUI like GitKraken, which is free for students and has rebasing functionality built in.