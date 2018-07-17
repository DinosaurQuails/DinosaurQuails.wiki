## Overview
This is a non-rebase version of the gitflow that we can follow, it is fairly straight-forward and would allow for a more comprehensive pull history. The downside, as sighted in the learn app, is that over time the request history will become noisy. 

## Branches
Whenever you add something to the codebase, be it a new feature, a bug fix, a typo correction, or anything else, you should do so on a new branch.

You can create a branch by typing the below command into your terminal/command prompt window

$  git checkout -b branch-name-here
This will create the branch, and check you out onto it, so you are immediately ready to start working on it.

## Making changes on your branch
Naturally you will be making changes to the codebase while working on your branch. These changes will eventually need to be made available to other developers on your team, so that they can review and eventually merge it into the main branches.

## Committing & Pushing
You can add changes that you have made and tested to the recorded history of your branch by running the below series of commands (assuming that you are in the root of the project directory tree)

    # Show what's changed
$   git status

    # Stage all changes, ready to be committed (you can also add individual files by running git add your-filename-here
$   git add .

    # Commit all staged changes, with a message written in the quotes
$   git commit -m "Made some changes"
    
    # If you have not yet pushed your branch to the remote...
$   git push --set-upstream origin your-branch-name

    # If you have already pushed from this branch before...
$   git push
Creating a pull request
Once you've made your changes and are ready to have your code reviewed, you need to create a pull request for your branch. You can do this by going to your branch on the Github site, and click the Pull Request button at the top of the list of files.

You should add at least one other person as a reviewer, and ideally the other members of the team as well, so we all have an understanding of how things work.

## Merges
You can accomplish this with the git merge command. To begin merging, you'll need to check out the branch you wish to merge into and then run the command:

$ git checkout master
$ git merge feature
Under the hood, when you execute git merge, Git creates a new snapshot uniting (1) the most recent commit on the base branch, (2) the most recent commit on the branch you are merging in, and (3) the commit that is the closest common ancestor of those two branches. Git then creates a new merge commit on the base branch pointing to that snapshot. Hooray!

Merge Conflicts Unfortunately, things aren't always that easy. A merge can execute seamlessly only when there are no conflicts in the branches you're merging together. If you've changed the same line in the same file differently in each branch, Git will tell you there's a merge conflict:

$ git merge feature
Auto-merging app.js
CONFLICT (content): Merge conflict in app.js
Automatic merge failed; fix conflicts and then commit the result.
A merge conflict pauses the merging process until the conflict is resolved. Once you've identified a merge conflict, make sure to do a git status and carefully read what Git directs you to do.