Once you are in your branch simply 

	git checkout yourBranchName

	git add

	git, commit -m " "

	and git push without worrying about killing anyone elses code. 

*** Please do not push to origin master!!!

if you are checkout into your branch at the time of a git add and git commit, just git push.

    * Branch handling:


        • to see the branches that are created run:

	    git branch -vva


        • to see recent information:

	    git log



        • to create a new branch:

	    git checkout currentSprintBranch

	    git branch initials/currentTask

	    git checkout yourNewBranch




• Prior to merge rebase your branch with the current sprint branch. This is only necessary for the graphing purposes. To do this rebase run the update command right below.


• to update or "take in changes from the "sprint1" branch run:

	git checkout yourBranch

	git rebase sprint1

this will update your working branch with the changes that anyone else has pushed to the "sprint1" branch.


* This is also to be run before a merge to save the graphing format.

• When doing a merge use this syntax:

	git checkout sprintBranch

	git merge --no-ff branceToBeMerged


• to show log history:

	git log branch name

