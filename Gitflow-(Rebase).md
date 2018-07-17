### Update to latest master changes

< git checkout master >
< git pull >

### Checkout to feature branch to begin working 
(keeping your work separate from the master branch)

< git checkout -b my_cool_feature >

### As you go developing my feature, you’ll make a few commits… 
< git add . >
< git commit -m 'This is a new commit, yay!'>

_Note: while I’m developing it’s likely that my fellow developers will have shipped some of their own changes to remote master. That’s ok, we can deal with that later._

Now that I’m done developing my feature, I want to merge my changes back into remote master. To begin this process I’ll switch back to local master branch and pull the latest changes. This ensures my local machine has any new commits submitted by my teammates.

### Merge into remote master
< git checkout master > 
< git pull >

### Checkout feature branch / rebase against local master.  
**Additionally, Git will let me know if I have any conflicts**

< git checkout my_cool_feature >
< git rebase master >

Now that you KNOW your feature branch is conflict free, switch back to your master branch and place my changes onto master.

< git checkout master >
< git rebase my_cool_feature>

### Push changes up to remote master without issues

< git push >


## Checklist:

_Did I cut my work branch off of master (don't cut new branches from existing feature branches)?_

 _Did I follow the correct naming convention for my branch?_

 _Is my branch focused on a single main change?_

 _Did I rebase the upstream master branch after I finished all my work?_


If you follow all of these guidelines and make good changes, you should have no problem getting your changes merged in.