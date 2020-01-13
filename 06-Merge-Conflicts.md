# Merge Conflicts

Ok, we’ve seen how we can commit changes, and then pull and push them to GitHub.  When you’re working collaboratively there is a situation which could often arise – 2 people make a change to the same file.  We’ll now create that situation and show how to deal with it – this is called a merge conflict and just indicates that Git can’t deal with it automatically.

First, go to our repo on GitHub and change the README.md file again, and commit the change as we did before.  Our file now looks something like this on GitHub:

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image065.png)

No go and edit the README.md  file in our local repo using RStudio and save the changes – this file might now look something like this:

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image067.png)

Now we will commit those changes to our local Git, by going to the Git pane, ticking the “Staged” check box, and clicking Commit.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image069.png)

When the “Review changes” window appears, add a commit message and click “Commit”

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image070.png)

All should go well and you can then close the “Git Commit” dialogue and the “Review Changes” window.

We now want to push those changes to GitHub however we remember the lesson of the previous section and realise we need to pull first – so click the “Pull” button.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image072.png)

Oh no - we have a merge conflict!  This is because we have changed the same file on both our GitHub repo and our local repo – Git tells us it can’t merge these changes automatically and that we need to fix the conflicts.  Close this dialogue.

You should now see the README.md file looking something like the image below, with both sets of changes present:

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image074.png)

In the Git pane we also see that the README.md file has a status of “U – Unmerged”

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image075.png)

To fix this Merge Conflict we just need to edit README.md in RStudio and keep the changes we actually want.  I edited and saved my file to look like this:

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image076.png)

I can then stage and commit the change using the Git Pane

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image077.png)

Once the change is committed, I will then pull down again just to make sure there are no further changes on GitHub.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image078.png)

There are no other changes, so I can close that dialogue and then click “Push” – hopefully all will now be well and my changes will be pushed to the GitHub repo.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image080.png)

Ok, everything went fine that time.  You can now go to GitHub and verify that the changes you made during your resolution of the merge conflict are now visible.



















