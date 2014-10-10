# An introduction to the JDA source code

## The Dev Server, Your Fork, and The Local Machine

On the dev server, each of you have a folder which contains a copy of the website. When you go to http://dev.jdarchive.org/YOURNAME/web/en/home, that website pulls in the contents of your folder on the dev server to create a copy of our main site. 

Your folder on the dev server should be linked to your forked copy of  the JDArchive repo. That is, the "origin" remote is linked to YOUR fork. However, the "upstream" remote is linked to the JDArchive repo. 

You should clone your forked repository on your local machine. That way, on your computer, you have a code base that you can edit with your own text editor.

## Making updates

Note: For these instructions, I'm assuming you're on "stable" - if you're not on stable, substitute your branch name into these instructions for "stable" (except for when they say "upstream/stable")

1. **On your local machine**, open up gitbash/terminal and cd to your git repo - the clone of your forked repo. Use `cd directory_name` to enter that directory. 

2. From the stable branch, run `git pull origin stable`, then run `git fetch upstream` and `git merge upstream/stable`. Now your local machine has the newest production code on it.

3. TO MAKE CHANGES: you can either make changes on stable branch or switch to a different branch. If you switch to an already existing branch, _you will have to merge the upstream code there as well (repeat step 2)_ . If you create a new branch from stable, you will already have the correct code. Use `git checkout -b BRANCHNAME` if you want to make a new branch. Use `git checkout BRANCHNAME` to switch to an existing one (and then repeat step 2!). 

4. Once in the branch you would like to change, use your preferred text editor on your local machine to make changes to the code. 

5. Once you are done, commit your changes `git commit -a -m "message about changes"` 

6. Push it to your forked repo: `git push origin stable` or `git push origin BRANCHNAME` if not on stable.

7. TO UPDATE/VIEW ON DEV SERVER: SSH into the dev server either from putty (PC) or terminal (MAC). On putty enter `dev.jdarchive.org` as the host, hit connect, then enter username and password. On mac, use `ssh username@dev.jdarchive.org` from the terminal. 

8. When you first log on, you will be in /home/username. Go to your repo with `cd /var/www/YOURNAME`.

9. TO UPDATE: run `git pull origin stable` or `git pull origin BRANCHNAME`- You want to pull from wherever you make the changes you wish to view. This updates your folder on the dev server with the changes that you just pushed to your forked repo. 

10. Look at the changes on your dev site.

11. IF YOU WANT TO MAKE THESE CHANGES TO PRODUCTION: If you're on a branch other than stable, then on your local machine, merge the branch into your stable and push to your github. I only want to be merging things in from stable branches, so please do not skip this. It's also good so that you have the right code on your stable branch.  

12. Then from the github page for your forked repo, you can go to "pull requests" and submit a new pull request. Even if it says "able to merge" - DO NOT MERGE IT. Simply "Open" it. Then, email your Technical Lead so that they can review it. If everything looks right, it will be merged in.

## Initial Dev Server Setup 

1. On Github, "fork" this repo to your own account: https://github.com/Japan-Digital-Archives/Japan-Digital-Archive

2. SSH into the dev server either from putty (PC) or terminal (MAC/Linux). On putty enter `dev.jdarchive.org` as the host, hit connect, then enter username and password emailed to you. On terminal, use `ssh username@dev.jdarchive.org` from the terminal and it will prompt you for the password.

3. Type in `passwd` and hit enter, this will prompt you to change your password to something secure that isn't the default password emailed to you. 

4. Once you're sshed in, you'll be in ~/home/USERNAME. From here, generate your ssh key and add it to your github account. [Instructions here] (https://help.github.com/articles/generating-ssh-keys) - Start on step 2, and if you can't get the clip command to work, sftp (not ftp) into the directory to get the contents of the file. (For sftp you can use something like pfstp (no GUI) or FileZilla (GUI))

5. Next, `cd /var/www/`. Then do `ls` and you should see a lot names - that means you're in the right spot. 

6. Get the **SSH** clone url of your forked repo (its on your forked repo's github page in the lower right, but click SSH to get the right URL): it should be like git@github.com:username/Japan-Digital-Archive.git

7. In `/var/www`, do `git clone CLONE-URL **username**` - the username is important because that will make a folder called your name, like all the other folders.

8. `cd username` so that you are in your folder.
 
9. Check `git remote -v` - it may have the origin and upstream remotes if you set them up on your local machine already, but I can't remember if those transfer.

10. If you don't have the following remotes, add them:

`git remote add origin "git@github.com:YOUR-GITHUB-USERNAME/Japan-Digital-Archive.git"`

`git remote add upstream "git@github.com/Japan-Digital-Archives/Japan-Digital-Archive.git"`

11. Check if http://dev.jdarchive.org/USERNAME/web/en/home works! It should look like the regular jdarchive homepage. 




## Pushing the new code to production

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