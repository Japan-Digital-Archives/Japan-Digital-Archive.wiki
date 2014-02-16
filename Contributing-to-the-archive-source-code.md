# An introduction to the JDA source code

## The Dev Server, Your Fork, and The Local Machine

On the dev server, each of you have a folder which contains a copy of the website. When you go to http://dev.jdarchive.org/YOURNAME/web/en/home, that website pulls in the contents of your folder on the dev server to create a copy of our main site. 

Your folder on the dev server should be linked to your forked copy of  the JDArchive repo. That is, the "origin" remote is linked to YOUR fork. However, the "upstream" remote is linked to the JDArchive repo. 

You should clone your forked repository on your local machine. That way, on your computer, you have a code base that you can edit with your own text editor.

## Making updates

1.  On your local machine, open up the git terminal and cd to your git repo. From the stable branch, run `git pull origin stable`, then run `git fetch upstream` and `git merge upstream/stable`. Now your stable branch has the newest production code on it. You can either make changes on stable branch or switch to a different branch. 

* If you switch to an already existing branch, you will have to merge the upstream code there as well. Use `git checkout BRANCHNAME` and then the pull, fetch, merge commands as above. 
* If you create a new branch from stable, you will already have the correct code. Use `git checkout -b BRANCHNAME` if you want to make a new branch. 

2.  Once in the branch you would like to change, make changes to the code that exists on your local machine.
3. Once you are done, commit your changes `git commit -a -m "message about changes"` 
4. Push it to your forked repo: `git push origin BRANCHNAME`
5. SSH into the dev server, cd /var/www/YOURNAME, run `git pull origin BRANCHNAME` - This updates the folder on the dev server with the changes that have just been pushed to your forked repo. 
6. Check out the changes on your dev server.
7. If everything looks good, then from the github page for your forked repo, you can go to "pull requests" and submit a new pull request. Even if it says "able to merge" - DO NOT MERGE IT. Simply "Open" it. Then, email your Technical Lead so that they can review it. If everything looks right, it will be merged in.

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
