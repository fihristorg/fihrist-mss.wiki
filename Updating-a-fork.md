<!-- NOTE: This is a copy of https://github.com/bodleian/medieval-mss/wiki/Updating-a-fork so if you edit this then also edit that (remembering to change the URLs). -->

If you have via a fork of this repository, and need to update it, you can use **one** of the following methods. Whichever you choose, to avoid conflicts it is best to do so after you have committed, pushed, submitted your changes as a pull request, and had that approved and merged into the Fihristorg upstream master.

Using the command line:
   1. `git remote add upstream git@github.com:fihristorg/fihrist-mss.git`
   2. `git fetch upstream`
   3. `git checkout master`
   4. `git rebase upstream/master`
   5. `git push -f origin master`

Using GitHub Desktop:
   1. Ensure you are viewing the master branch of your fork of fihrist-mss
   2. Go to **Repository > Repository Settings**
   3. Copy and paste whatever is currently the **Primary Remote Repository** to a text file, then change it to `git@github.com:fihristorg/fihrist-mss.git`
   4. **Repository > Pull**
   5. Go back to **Repository > Repository Settings** and set the **Primary Remote Repository** back to what it was before
   6. **Repository > Push**

Using the GitHub web interface:
   1. Log in to https://github.com/login
   2. Go to `https://github.com/<myusername>/fihrist-mss/compare/master...fihristorg:master/` where `<myusername>` is replaced with your GitHub username.
   3. Click **Create pull request**
   4. Merge that new pull request into your fork's master branch
   5. Update your local copy. In GitHub Desktop, ensure you are viewing the master branch of your fork of fihrist-mss, then select **Repository > Pull**

If you run into trouble, you can [delete your fork](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/deleting-a-repository) and re-fork from the Fihristorg original. But you will lose any changes made on your fork which hadn't been merged into the Fihristorg repository.