# Git from the command line

You certainly don't need to use a GUI such as RStudio to run Git - all of its power can be harnessed using the command line.  See [https://git-scm.com/book/en/v2/Getting-Started-The-Command-Line](https://git-scm.com/book/en/v2/Getting-Started-The-Command-Line) for more information. 

Here are some useful commands (thanks to [hgerritsen](https://github.com/hgerritsen))

* git add -- all (or) git add file1 file2 file3 (add all or specific files to ‘staging’ status)
* git add --update (stage all tracked and modified files)
* git pull
* git commit -m "Message goes here."
* git push
* git reset --soft (if you commit before you pull you might get an error when trying to push – this removes the staging but leaves the local copy still modified)
