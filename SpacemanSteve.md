
I'm currently adding [heatmaps](Heatmap-Details) to JDA maps, replacing the data from geops.  A [test site](http://dev.jdarchive.org/heatmap/web/en/search#view_type=event&) is available.

## Things To Revisit

Clicking on the map brings up a list of nearby items. Clicking on an element in this list brings up the item's detail page. Creating the detail page failed in web/js/app/views/fancybox/jda.view.fancybox._fancybox.js on this.model.get('text').replace(/\r\n/gi, '
') because model.get('text') returns null or undefined. This code is the same on both dev and prod. I added a check for when the item has no text. It isn't clear why this was needed. When data came via get Featureinfo was there code to handle this? Did the field default to an empty string? Some other field's value? 

## Operational Trivia

[how to put changes in a github feature branch](http://stackoverflow.com/questions/1394797/move-existing-uncommited-work-to-a-new-branch-in-git)

php logs to /var/lib/apache2/error.log, after chmod, it is easy to tail -f

On dev, connect to the local mysqld with "mysql".  The database is empty.

Rebecca logs into prod by going through dev.

on dev, Solr 5.3.1 is running from /opt/solr5.3.1/solr-5.3.1/ on port 8983.  Logging goes to /opt/solr5.3.1/solr-5.3.1/server/logs/solr-8983-console.log.  It is started with ./bin/solr start.  The old version of Solr jda used is still running on it same port (8080?).

On production, Solr can be stopped with
> sudo service tomcat7 stop.

And, apache with
>sudo service apache2 stop

Log files that need to be rotated out include:
> /var/log/tomcat7/catalina.out

> /var/log/apache2/access.log

> /var/log/auth.log

> /var/log/updatesolr.log

To delete the contents of a file: 
> echo > foo.txt

To compress a file: 
> tar cvzf foo.txt.gz foo.txt

## Login On Dev
Contemporaneous notes while I'm investigating the [login problem on dev](https://github.com/Japan-Digital-Archives/Japan-Digital-Archive/issues/1003)

in src/Zeega/UserBundle/Controller/SecurityController.php:
 $user = $this->container->get('security.context')->getToken()->getUser();
but $user is set to 'anon'
authentication uses code from FriendsofSymfony (FOS), which builds on Symfony. 

In vendor/symfony/symfony/src/Symfony/Component/Security/Http/Firewall/AbstractAuthenticationListener::onSuccess function is passed a good token:
UsernamePasswordToken(user="SpacemanSteve", authenticated=true, roles="ROLE_USER")
However, when SecurityController::successAction is called, the token has changed:
 AnonymousToken(user="anon.", authenticated=true, roles="")

in vendor/friendsofsymfony/user-bundle/FOS/UserBundle/Resources/config/routing/security.xml, /login is routed to the controller FOSUserBundle:Security:login.

vendor/friendsofsymfony/user-bundle/FOS/UserBundle/Controller/SecurityController:loginAction is called when the login panel is displayed.

From the log file: [2015-11-01 19:00:56] security.INFO: Populated SecurityContext with an anonymous Token [] []
I think the dev server some is configured to use anonymous authentication, perhaps in appDevDebugProjectContainer.php?

## Unofficial Tasks

Good JDA ideas come up but are sometimes outside of the scope of the current contract.  These tasks will be completed if they are easy or if there are funds remaining and Harvard approves the development work.

- Clicking on the map brings up a list of nearby items.  This pop-up forces a map pan.  It shouldn't.  Consider a wider popup that scrolls.
- This pop-up window should include a title that includes the number of items in the result.
- The time slider isn't fully functional, perhaps only one half of it works.
- The heatmap layer should appear on the list of selectable layers.  The user may want to turn it off as they turn other layers on.
- Is there a way to indicate the region the pop-up list of items comes from?  The list includes the 50 closest within 10km of the click.
