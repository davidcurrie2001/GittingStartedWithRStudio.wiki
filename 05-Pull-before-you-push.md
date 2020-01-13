# Pull before you push

I am now going to describe a problem you will probably come across fairly soon in your Git/GitHub journey – that is, trying to push changes from your local PC to GitHub, without having pulled down changes from GitHub first.

To simulate this problem, go to your repo on GitHub and make a change to the README.md file in the same way we did earlier.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image053.png)

Now go to RStudio and add a new R Script called MyScript.R to your project 

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image055.png)

In the Git pane you should see the name of this new file appear (if it doesn’t click on the circular arrow to refresh the Git pane)

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image056.png)

We will now stage, and commit this change in the same way we did earlier – tick the “Staged” check-box, then click the Commit button. If all goes well you should see the “Commit Changes” window

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image057.png)

Add a short commit message, then click the “Commit” button.  This change should commit successfully.

Now go back to the Git pane and click the “Push” button to send our changes to GitHub

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image030.png)

Oh no – we have an error message that is difficult to read!

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image059.png)

The problem has been caused because we have tried to push our changes to GitHub **without first pulling down the changes that were already on there** i.e. “Updates were rejected because the remote contains work that you do not have locally.”

Luckily, there is a simple solution to this, we just need to pull down the changes first – close the “Git Push” dialogue, then click the “Pull” button in the Git pane

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image043.png)

If all goes well you should see something like this

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image061.png)

We have now pulled the changes from GitHub so we should be ok to push our new changes to GitHub – close the Git Pull dialogue and click the “Push” button in the Git pane.  You should see something like this:

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image063.png)

Success!  **The moral here is to get used to pulling down any changes from GitHub before you push your new changes.**  If you are the only person working on a repo you’ll probably get away without doing this but as soon as you are working collaboratively you’ll need to follow this pattern.








