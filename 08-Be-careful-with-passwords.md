# Be careful with passwords!

It’s easy to get into the swing of programming using RStudio/Git/GitHub and be happily committing, pulling, and pushing.  Just remember that if your GitHub repo is public then anybody can see the code you put into it.  **So, make sure you don’t include passwords, server names, user names and any personal data or other information you want to keep private in your code!**  It’s very easy to forget about this and accidentally end up sharing passwords with the whole world.

Git provides a good way of dealing with this information you don’t want to share – the .gitignore file.  This is a file which specifies the files that you **don’t** want Git to add to its source control.  If you remember, when we created our repo on GitHub we said that we wanted to create a .gitignore file, and picked R from the drop-down list.  Let’s take a look at this file now

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image084.png)

Because we picked R for the type of the .gitignore file it has been populated with common types of R files that we want to ignore – in this case we don’t want Git to include our .Rhistory file, for example.  This file is not needed for other people to run our code, but might contain information that we don’t want other people to have.

Let’s say we have a script that needs to use a username and password to connect to a database for example, and we don’t want to share this username or password with the rest of the world.  The following is a method to store this information in our local R project, but to ensure it doesn’t end up in our GitHub repo.

First, let’s create a CSV file to hold our top secret password information

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image085.png)

Now we’ll edit our MyScript.R file to read this information

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image086.png)

Looking at our Git pane we now see that Git has spotted the “passwords.csv” file but it is not yet within its version control system.  It has also spotted the modification to the MyScript.R file.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image088.png)

Now we could just leave it like that and as long as we don’t stage and commit passwords.csv then it will not be pushed to GitHub.  However, in the future we might forget why the file isn’t in Git and inadvertently stage and commit.  If we did that then it would find its way to GitHub on a future push.

A better way of making sure its doesn’t get pushed to GitHub is to edit our .gitignore file to contain this file name i.e.  add passwords.csv to it and save the changes.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image089.png)

If we refresh the Git pane now we can see that the passwords.csv file is now not in the list (it is being ignore) but we are still seeing the changes to MyScript.R, and the changes to .gitignore.

We can now stage, commit, and push our changes to GitHub without worrying that we have accidentally shared our passwords.

![](https://github.com/davidcurrie2001/GittingStartedWithRStudio/blob/master/images/image090.png)

Note that our script now has a dependency on the passwords.csv file, so if somebody else pulls our code from GitHub the script will not run successfully unless they are able to provide their own version of this file in the expected format.  It would be useful to provide a description of the file format in the code so that other users will know what they need to provide.  For trusted collaborators you could also choose to share your passwords.csv file with them in a private, secure way.










