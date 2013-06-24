# An introduction to the JDA source code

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

* Make changes and make sure that everything works in the development environment.
* Push changes to production after.

## Branch structure

* the [master branch](https://github.com/Zeega/Japan-Digital-Archive/tree/master) has the latest development code 
* the [stable branch](https://github.com/Zeega/Japan-Digital-Archive/tree/stable) has the code in production at [jdarchive.org](jdarchive.org)

## Making small updates to [jdarchive.org](jdarchive.org) (text, css tweaks, etc)

**Making the updates in the development server first**

1. ssh to the development server and go to your /var/www/ folder
2. Pull the latest stable branch `git pull origin stable`
3. Create a new branch `git checkout -b your-branch-name`
4. Make changes to the code
5. Clear the Symfony cache (the translation files are always cached so if you change them you will have to clear the cache to see the changes)

    `app/console cache:clear`

6. When you're done, commit your changes and push your branch to Github

**Pushing the new code to production**

Note: It is highly recommended that only technical team members with experience using GIT push to production. Dealing with merge conflicts can be hard, and can cause the site to explode.

1. ssh to the production web server and go to `/var/www/jda`
2. Fetch the branch list from origin `git fetch`
3. Checkout the branch with your changes `git checkout your-branch-name`
4. Pull the latest stable branch `git pull origin stable`
   1. You may have merge conflicts at this point. Either deal with them, or stop what you're doing. run `git checkout stable` and skip to step 8. You will need to bring in someone technical to fix the merge conflicts at this point. BE VERY CAREFUL. 
5. Checkout the stable branch `git checkout stable`
6. Merge your branch into stable `git merge your-branch-name`
7. Compress the javascript files `node aggregate_final.js`
8. Clear the symfony cache
    
    `app/console cache:clear --env=prod --no-debug`
9. Clear the APC cache
    
    `sudo service apache2 reload`

10. Go to [http://jdarchive.org](http://jdarchive.org) and check if everything is OK
11. Push the stable branch to github `git push origin stable`

## Setting up a new development instance - NEW

0. Make sure a user exists. (`sudo useradd -m USERNAME`) 
1. `git clone git@github.com:Japan-Digital-Archives/JDA-scripts.git`
2. `cd JDA-scripts/`
3. `./createNewDev.sh USERNAME`
4. `cd /var/www/USERNAME`
5. Edit app/config/parameters.init, around line 20, you need to change 'ej/web/' to 'USERNAME/web/'

## Setting up a new development instance - OLD

1. ssh to the development server and go to /var/www/
2. If you are using github for the first time on this server you need to [generate new ssh keys](https://help.github.com/articles/generating-ssh-keys)
3. Clone the git repository `git@github.com:Japan-Digital-Archives/Japan-Digital-Archive.git your-folder-name` 
4. Enter your new folder `cd your-folder-name`
5. Get the stable branch `git fetch origin stable`
6. Check it out `git checkout stable`
7. Create your own branch for changes `git checkout -b BRANCH-NAME`
8. Push it to github `git push origin BRANCH-NAME`
9. Create a parameters file `cp app/config/parameters.ini.dist app/config/parameters.ini`
10. Update the parameters file with database settings, etc.
11. Install the symfony code base `composer install`
12. Update the cache and log directories permissions

   `sudo setfacl -R -m u:www-data:rwx -m u:YOUR-USERNAME:rwx app/cache app/logs`

   `sudo setfacl -dR -m u:www-data:rwx -m u:YOUR-USERNAME:rwx app/cache app/logs`

13. Add an .htaccess file to the web directory
   
   `cp web/.htaccess_dev web/.htaccess`

14. You're all set!

## Creating new users on the development server

1. ssh to the development server
2. Get root access `sudo su`
3. `adduser USERNAME`
4. If the user should have root access run `usermod -a -G admin USERNAME`