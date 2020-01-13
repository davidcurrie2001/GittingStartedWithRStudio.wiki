# Pulling from GitHub

Ok, we have now created a repo, created an RStudio project based on it, made a change, committed the change to Git, and pushed the changed to GitHub.  This allows us to make use of Git for version control and is also allowing us to store and share our code on GitHub which is great.  

If we imagine we are working on a project with other collaborators we now have a one-way street where we can tell them about the changes we have made.  The next step is to create a two way street that will allow us to see the changes that other people have made to a project.  We’ll simulate this by making a small change to the README.md file via the GitHub website and then updating our local copy of the code with that change – this is called **pulling** from GitHub.

First go to our repo on the GitHub website, make sure you’re on the “Code” tab (this should be the default) and then click on “README.md”.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image031.png)

You should now see a screen looking something like the image below.  Click on the pencil icon to edit this text file.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image033.png)

You should be taken to a text editor – make a change to the text.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image035.png)

Now, at the bottom of the screen you should see a “Commit changes” button below some fields where you can describe the changes – we’ll just accept the default values and click “Commit Changes”

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image037.png)

You should now see your README.md with your changed text

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image039.png)

Our local RStudio project is now out of sync with the GitHub repo.  We can verify this by opening our README.md in RStudio.  You should still see the old text in it.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image041.png)

To update our project with the latest file from GitHub we need to pull. To do this, we can just click the “Pull” button in the Git pane.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image043.png)

Once you have clicked the button you should see something like this

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image044.png)

This tells you that it found that 1 file on GitHub had been changed (README.md), and in this case there was 1 line inserted and 4 lines deleted.

We can now check that our local README.md is showing the correct text:

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image046.png)

Success!  We are almost ready to stride into the world of collaborative R programming using GitHub!

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/gitcycle.PNG)

