JDA Development
=================

The JDA project uses the standard fork & pull request form of development. However, due to the somewhat complicated nature of our server setup, a dev environment must either be built manually on a local machine or a new dev environment must be setup on the dev server by the project lead.

General Workflow
-----------------
1. [Fork the repo](https://github.com/Japan-Digital-Archives/Japan-Digital-Archive/fork)
2. Either setup a local development environment or contact the tech lead to get [setup on the development server.](https://github.com/Japan-Digital-Archives/Japan-Digital-Archive/wiki/Contributing-to-the-archive-source-code#setting-up-a-new-development-instance---new)
3. In your local copy of your fork, make sure to switch to the stable branch (`git checkout stable`), issue a pull command (`git pull origin stable`) before creating a new branch. This ensures that you are working with the latest copy of the code.
4. Create a new branch for your feature `git checkout -b newfeature`
5. Make all changes to this branch, commit them using `git commit -a -m "summary of changes"` and push them to your forked repo using `git push origin BRANCHNAME`. If you set up a different name for your remote other than origin, you will have to substitute that name into the command above, and that can be checked using `git remote`. 
6. When you are done and ready to integrate your code, submit a pull request in your forked repository.
7. The tech lead will then review your code.
8. Once the tech lead is happy with the code, he or she will merge the pull request and [push the changes to production.](https://github.com/Japan-Digital-Archives/Japan-Digital-Archive/wiki/Contributing-to-the-archive-source-code#making-small-updates-to-jdarchiveorg-text-css-tweaks-etc)

**Do not do development in the main repository**

**Note**: When setting up the accounts on the dev server, you will need to make sure the cloned repo for a given user has the correct settings for the origin remote. You may need to edit `/var/www/USERNAME/.git/config` and change the line under `[remote "origin"]` that starts `url = ...` to point to the appropriate repository. 99% of the time, this will be a url that looks like https://github.com/GITHUB_USERNAME/Japan-Digital-Archive

Making Minor Edits (to text files, etc.)
-----------------
1. Fork the repo
2. Copy fork to local machine or other dev environment
3. Set up remote (as above)
4. Pull the latest stable branch `git pull main stable`
5. Create a new branch `git checkout -b branchname`
6. Make changes to file(s)
7. Double-check what has been changed or not changed `git status`
8. Add changes `git add filename(s)`
9. Commit changes `git commit -m "comments"`
10. Push the changes `git push origin minorfixes`
11. Go to github->yourfork and create a pull request

Creating New Development Instance
-----------------
1. ssh into dev server
2. `sudo adduser username`
3. Enter default password, enter default for everything else
4. To give sudo access: `sudo usermod -a -G sudo username`