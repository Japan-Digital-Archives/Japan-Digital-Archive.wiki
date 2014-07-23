# An introduction to the JDA source code

## The Dev Server, Your Fork, and The Local Machine

On the dev server, each of you have a folder which contains a copy of the website. When you go to http://dev.jdarchive.org/YOURNAME/web/en/home, that website pulls in the contents of your folder on the dev server to create a copy of our main site. 

Your folder on the dev server should be linked to your forked copy of  the JDArchive repo. That is, the "origin" remote is linked to YOUR fork. However, the "upstream" remote is linked to the JDArchive repo. 

You should clone your forked repository on your local machine. That way, on your computer, you have a code base that you can edit with your own text editor.

## Making updates

Note: For these instructions, I'm assuming you're on "stable" - if you're not on stable, switch every instance of "stable" (except for upstream/stable) to whatever your branch name is. It doesn't really matter what branch you're on, as long as you ALWAYS are merging from upstream and pushing+pull-requesting whatever changes you make. Make sure your branch never gets to "1 commit ahead of stable" or anything like it. Merge it in.

1. On your local machine, open up the git terminal and cd to your git repo - the clone of your forked repo. From the stable branch, run `git pull origin stable`, then run `git fetch upstream` and `git merge upstream/stable`. Now your stable branch has the newest production code on it. You can either make changes on stable branch or switch to a different branch. If you switch to an already existing branch, you will have to merge the upstream code there as well. Use `git checkout BRANCHNAME` and then the pull, fetch, merge commands as above. If you create a new branch from stable, you will already have the correct code. Use `git checkout -b BRANCHNAME` if you want to make a new branch. 

2. Once in the branch you would like to change, make changes to the code that exists on your local machine.
3. Once you are done, commit your changes `git commit -a -m "message about changes"` 
4. Push it to your forked repo: `git push origin BRANCHNAME`
5. SSH into the dev server, `cd /var/www/YOURNAME`, run `git pull origin BRANCHNAME` - This updates the folder on the dev server with the changes that have just been pushed to your forked repo. 
6. Look at the changes on your dev site.
7. If everything looks good, then from the github page for your forked repo, you can go to "pull requests" and submit a new pull request. Even if it says "able to merge" - DO NOT MERGE IT. Simply "Open" it. Then, email your Technical Lead so that they can review it. If everything looks right, it will be merged in.

## Initial Dev Server Setup 

On Github, "fork" this repo to your own account: https://github.com/Japan-Digital-Archives/Japan-Digital-Archive

1. ssh into dev.jdarchive.org using the username and password emailed to you.
2. Once you're sshed in, you'll be in ~/home/USERNAME. From here, generate your ssh key and add it to your github account. [Instructions here] (https://help.github.com/articles/generating-ssh-keys) - Start on step 2, and if you can't get the clip command to work, sftp (not ftp) into the directory to get the contents of the file. For sftp you can use something like pfstp (no GUI) or FileZilla (GUI). 
3. Next, cd into ~/var/www/USERNAME. 
4. Run `git checkout stable`

`git remote rm origin`

`git remote add origin "git@github.com:YOUR-GITHUB-USERNAME/Japan-Digital-Archive.git"`

`git remote add upstream "git@github.com/Japan-Digital-Archives/Japan-Digital-Archive.git"`

To start a new branch and push it to github: 

`git checkout -b BRANCHNAME` 

`git push -u origin BRANCHNAME`

5.  If you go to your forked repository, at https://github.com/YOUR-GITHUB-USERNAME-HERE/Japan-Digital-Archive, click the "Clone in Desktop" button on the right hand side under the clone URL. 

6. This will create a local copy of your forked repo on your desktop! This is where you make changes to the code.

What all this does: Basically, this checks out the "stable" branch from the JDA repository, so it downloads the code currently in JDA's repository and makes sure that's what all your files look like. But after this, we want to stop associating with the JDA repo, so we rm, or remove, the "origin" - the JDA repo. Next, we make a new origin: your forked repo! However, we still want to be able to pull from the JDA repo in case things change there, so you set the "upstream" there. Then, you checkout a new branch titled something different so that you make changes THERE, and not on the stable branch, because the stable branch is meant to be like a 'home base' that you don't mess up. Then, you push your branch back to your own fork, so that Github has this branch too. 

**Pushing the new code to production**

Note: Since all development should be taking place in separate branches and pull requests. **ALL MERGING SHOULD BE DONE FROM THE GITHUB INTERFACE**

The following steps are for once a pull request has been merged into stable.

1. ssh to the production web server and go to `///var/www/jda`
2. `git pull origin stable`
3. `release` *Note* This is an alias, to see the actual command being run, look in `/home/ubuntu/.bashrc` on production for the alias.
4. Go to [http://jdarchive.org](http://jdarchive.org) and check if everything is OK

## Directory structure highlights

    app
    |__  console 
    |__ /config                       # Application configuration
    |__ /logs                         # Application logs
    src                               # Symfony bundles 
    |__ JDA
    |     |__ CoreBundle
    |          |__ Resources
    |                |__ views        # Webpages / templates
    |                |__ translations # Translations
    |__ Zeega
    |     |__ UserBundle
    |          |__ Resources
    |                |__ translations # Security Translations (login, logout, etc)
    |
    web                               # Javascript and CSS files

## Physical architecture
   
    jdarchive.org <------------------------> web server <--------------------> database server
     |__ nginx  reverse proxy / cache         |                                 |
                                              apache                            mysql
                                              |    |__ Zeega instance                     
                                              |    |__ JDA instance
                                              solr       

## Software libraries and frameworks used

The Japan Digital Archive relies heavily on the following frameworks:
* [Symfony 2](http://symfony.com/doc/current/index.html)
* [backbone.js](http://backbonejs.org/)

## Update workflow

* Make changes on local machine
* Push it to forked repo
* Pull it into dev server and check if it looks good
* Submit pull request through github

## Branch structure

* the [master branch](https://github.com/Zeega/Japan-Digital-Archive/tree/master) has the latest development code 
* the [stable branch](https://github.com/Zeega/Japan-Digital-Archive/tree/stable) has the code in production at [jdarchive.org](jdarchive.org)
