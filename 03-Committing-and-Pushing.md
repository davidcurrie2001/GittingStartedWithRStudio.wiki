# Committing to Git and pushing to GitHub

Files in a repo go through 3 stages before being under version control with git:
1. **Untracked**: the file exists, but it is not within git's version control.
1. **Staged**: the file has been added to git's version control but changes have not been committed.
1. **Committed**: the change has been committed to Git.

In our Git tab the question mark shows that a file is currently untracked – we want to add our .Rproj file into version control so that we can put it in our repo.  To do this the first step is to click the “Staged” tick box beside it – after a couple of seconds it now has the status of “A” showing that it will be added to the repo.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image017.png)

Our changed file is currently **staged** – it is ready to be committed but has not been committed yet.  If we decide we actually don’t want to commit the changes to this file we can just untick the “Staged” check-box.
To actually commit our changes into version control we now need to click “Commit”

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image018.png)

This brings us to a new screen which shows the staged files (in this case just the project file), and (for relatively short text files) a preview of the changes (in this case all the lines are green to signify that the file is being added).  There is also space for a commit message in the right hand side of the screen – this is mandatory and should be short, but descriptive.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image020.png)








