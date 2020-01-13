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

If you had staged multiple files then you would see them all, and could click on them to show the changes.  At this point you can still tick or untick the “Staged” check-box to add or remove files from this commit.

If we’re happy we can simply click the “Commit” button.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image022.png)

Hopefully the commit will go smoothly and you will see something like this:

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image024.png)

Your changes have now been committed to your **local** git version control.  **They have not been pushed to the GitHub repo yet** – you can verify this be visiting your repo on GitHub and noticing that the project file is not present.

To send you changes to the GitHub repo we need to **push** them.  We can do this now by closing the “Git Commit” dialogue box and clicking the “Push” button.

If this is your first push to GitHub, you will be asked to enter your GitHub username and password – these should be cached for subsequent pushes so you won’t need to enter them every time.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image026.png)

If all goes well then you should see something like this – congratulations, you have now committed changes to Git and then pushed them to GitHub.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image028.png)

Close the “Git Push” dialogue box and the “Review Changes” windows to return back to the usual RStudio screen.

You’ll probably want to commit quite regularly when you are working – often when you a reach a small milestone e.g. a new function is working, you have removed a bug in a particular section of code etc.  However, you might not always want to push those committed changes to GitHub immediately, instead you might do that once or twice a day.  You can also push your changes to GitHub from the Git tab – just click on the “Push” button there and any changes that haven’t already been pushed will be.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image030.png)
