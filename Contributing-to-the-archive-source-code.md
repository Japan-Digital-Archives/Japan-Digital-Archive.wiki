# An introduction to the JDA source code

## Figuring Out Where Your Problem/Code Is
This is like web developer 101 but fine. Example: there's a problem with the [testimonial submission page](http://jdarchive.org/en/testimonial/), and you want to figure out where the code lives and what's happening.

1. Go to the page where the problem is (in this case the testimonial site)
2. Right click something unique to the page, and click "Inspect Element" on chrome or whatever it is on firefox. 
3. Look for a unique div title, in this case I'm using "testimonialForm". Copy it. 
4. On Github, when you're in the Japan-Digital-Archives/Japan-Digital-Archive pages (including this wiki), there is a search bar at the top of the page that let's you search the code repository. Paste your div name into there to see a list of files that include that item.
5. The problem you're trying to solve is in those files, or in files related to those files. If the problem is in Javascript, you will probably have to do a bit of digging in our backend to find it. For example in my attached image, the actual testimonial "form" page tells you very little about what's happening to the data, but the second result, the form.js, tells you much more. And you can see that the blue links give you the exact path to the files, so you can find them. ![screen shot 2015-01-05 at 12 34 24 am](https://cloud.githubusercontent.com/assets/3768712/5609640/7f89dbbe-9473-11e4-8983-1fae185effbf.png)
6. Be warned that much of our outside packages and "zeega" files **are not synced to Github**. Sometimes you won't get any hits searching through the Github toolbar, in which case you should do a "grep" search through the files on the terminal. Instructions not included. So if github isn't pulling up what you want, use grep. It's uglier but necessary in those situations. And if you're still not getting anything, try different divs/items on the page. Even look through the "Network" tab on Chrome's "Inspect Element" tool to figure out different files that are coming into play on the page. 


## Making updates

Note: For these instructions, I'm assuming you're on "stable" - if you're not on stable, substitute your branch name into these instructions for "stable" (except for when they say "upstream/stable")

1. **On your local machine**, open up gitbash/terminal and cd to your git repo - the clone of your forked repo. Use `cd directory_name` to enter that directory. 

2. From the stable branch, run `git pull origin stable`, then run `git fetch upstream` and `git merge upstream/stable`. Now your local machine has the newest production code on it.

3. TO MAKE CHANGES: you can either make changes on stable branch or switch to a different branch. If you switch to an already existing branch, _you will have to merge the upstream code there as well (repeat step 2)_ . If you create a new branch from stable, you will already have the correct code.

4. Once in the branch you would like to change, use your preferred text editor on your local machine to make changes to the code. 

5. Once you are done, commit your changes `git commit -a -m "message about changes"` 

6. Push it to your forked repo: `git push origin stable` or `git push origin BRANCHNAME` if not on stable.

7. TO UPDATE/VIEW ON DEV SERVER: SSH into the dev server either from putty (PC) or terminal (MAC). On putty enter `dev.jdarchive.org` as the host, hit connect, then enter username and password. On mac, use `ssh username@dev.jdarchive.org` from the terminal. 

8. When you first log on, you will be in /home/username. Go to your repo with `cd /var/www/YOURNAME`.

9. TO UPDATE: run `git pull origin stable` or `git pull origin BRANCHNAME`- You want to pull from wherever you make the changes you wish to view. This updates your folder on the dev server with the changes that you just pushed to your forked repo. 

10. Look at the changes on your dev site.

11. IF YOU WANT TO MAKE THESE CHANGES TO PRODUCTION: If you're on a branch other than stable, then on your local machine, merge the branch into your stable and push to your github. I only want to be merging things in from stable branches, so please do not skip this. It's also good so that you have the right code on your stable branch.  

12. Then from the github page for YOUR OWN forked repo (not JDA's), you can go to "Pull Requests" on the right hand side, click "New Pull Request", and submit a new pull request. Even if it says "able to merge" - DO NOT MERGE IT. Simply "Open" it. Then, email your Technical Lead so that they can review it. If everything looks right, it will be merged in.

**Basically this amounts to the following:**
* Make changes on local machine
* Push it to forked repo
* Pull it into dev server and check if it looks good
* Submit pull request through github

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

## The Dev Server, Your Fork, and The Local Machine

On the dev server, each of you have a folder which contains a copy of the website. When you go to http://dev.jdarchive.org/YOURNAME/web/en/home, that website pulls in the contents of your folder on the dev server to create a copy of our main site. 

Your folder on the dev server should be linked to your forked copy of  the JDArchive repo. That is, the "origin" remote is linked to YOUR fork. However, the "upstream" remote is linked to the JDArchive repo. 

You should clone your forked repository on your local machine. That way, on your computer, you have a code base that you can edit with your own text editor.


## Software libraries and frameworks used

The Japan Digital Archive relies heavily on the following frameworks:
* [Symfony 2](http://symfony.com/doc/current/index.html)
* [backbone.js](http://backbonejs.org/)


## Branch structure

* the [master branch](https://github.com/Zeega/Japan-Digital-Archive/tree/master) has the latest development code 
* the [stable branch](https://github.com/Zeega/Japan-Digital-Archive/tree/stable) has the code in production at [jdarchive.org](jdarchive.org)