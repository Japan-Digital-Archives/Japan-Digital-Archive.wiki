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
    |__ /web                          # Javascript and CSS files

## Branch structure

* the [master branch](https://github.com/Zeega/Japan-Digital-Archive/tree/master) has the latest development code 
* the [stable branch](https://github.com/Zeega/Japan-Digital-Archive/tree/stable) has the code in production at [beta.jdarchive.org](beta.jdarchive.org)

## Making small updates to [beta.jdarchive.org](beta.jdarchive.org) (text, css tweaks, etc)

**Make the changes in the development server**

