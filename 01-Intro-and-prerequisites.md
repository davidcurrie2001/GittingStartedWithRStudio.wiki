# Introduction

This guide is intended to help beginners get up and running with Git/GitHub in RStudio so it only covers basic topics.  Once you’re happy with the basics and want to know more feel free to head out into the web and look for help – there is plenty of information out there.

**Git** is a free, open source version control system.  It allows you to keep track of the changes you make to your source code, revert to older versions of your code if required, and create and merge branches of your code to implement new features.  Git is installed on and runs on your local PC.

Git uses **repositories** (“**repos**”) to group files together – a similar idea to keeping all your project files in a directory.  A repo contains all of your project's files and stores each file's revision history.

**GitHub** is an online service that stores code pushed to it from Git repos. Repos can be publicly viewable or private.  You can also give different people different access rights to the repo – for example you might want your repo to be publically viewable but only allow the people working on the project to be able to edit its contents.  

GitHub is a particularly useful tool for sharing code and collaborating with other people.  For example the ICES secretariat [https://github.com/ices-tools-prod](https://github.com/ices-tools-prod) and ICES expert groups [https://github.com/ices-eg](https://github.com/ices-eg)  use GitHub to work collaboratively.  The ICES Transparent Assessment Framework (TAF) also makes heavy use of GitHub [https://github.com/ices-taf](https://github.com/ices-taf)

**R** is a free software environment for statistical computing and graphics.  **RStudio** is a development environment for R.

# Prerequisites

Go to [https://github.com/](https://github.com/) and create a GitHub account (if you don’t already have one)

Download and install Git [https://git-scm.com/downloads](https://git-scm.com/downloads) (if you don’t already have it installed) Just accept the default settings during the installation process unless you have a good reason not to.

Download and install R [https://www.r-project.org/](https://www.r-project.org/) (if you don’t already have it installed) Just accept the default settings during the installation process unless you have a good reason not to.

Download and install the free version of R Studio [https://rstudio.com/products/rstudio/download/](https://rstudio.com/products/rstudio/download/) (if you don’t already have it installed)

We now need to make sure that Git on your local PC knows what your GitHub account name and email address are.  (If you don’t do this you can still use RStudio with GitHub but it will guess at your name and email address, based on your PC’s name.)  To do this open a command line on your PC ([https://www.howtogeek.com/235101/10-ways-to-open-the-command-prompt-in-windows-10/](https://www.howtogeek.com/235101/10-ways-to-open-the-command-prompt-in-windows-10/)) and run the following commands

**git config --global user.name "JohnDoe"**

**git config --global user.email johndoe@example.com**

Obviously replace “JohnDoe” with your GitHub username and johndoe@example.com with the email address associated with your GitHub account.

You can show the values of these configuration items by running the following on the command line

**git config --list --show-origin**

More help on setting up Git can be found here: [https://help.github.com/en/github/getting-started-with-github/set-up-git](https://help.github.com/en/github/getting-started-with-github/set-up-git)

