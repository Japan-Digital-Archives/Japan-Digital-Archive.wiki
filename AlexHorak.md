# 6/5/16
### 1086 
        - tailing the solr log file and adding items
            - /opt/solrHeatmap/solr-5.5.0/server/logs
              solr-8080-console.log
            - tail -f solr-8080-console.log (keep polling that file and see if it changes)
        - steve added the solr field = wkt string, begins with "P"
        - sent stacktrace to Steve, see what he thinks, looks like solr issue
        - looks like it's not reproducing for updates or for new ads
        - so let's check if 1 still holds
            - was able to replicated for item 1828597
            - now logging out itemTransformer file thing
                - two locations.... for some reason none of these are even printing anything...
                - ah maybe i need to print them to a different file, maybe the one i' tailing.... duh
                - how are things logged in the first place?
                - waiting for steve to implement logs

# 6/7/16
  - ADK
  - talk to them about kahoku experience
### 1086
  -  ok so grab a single item and try to re-ingest it somehow
  - ok doesn't seem to have anything to do with uploader identity, strangely enough it won't even upload under my name....
        - now trying to unpublish and republish... nope
        - next try the enabled flag, nope
        - next try my id and check my db page, nope
        - i've seemingly checked every possible thing
            - try url
            - try preview
            - see if i can find it on the creator's page, even after removing all the attributes and tags
        WOAH - just uploaded original (after removing tags and attrs) and it works! so problem remains in there. what's the      
   - next step here?
            take another item: back up tags, upload to /var/www/zeega, strip tags and upload and that's it

# 6/9/16
    - tail tail -f solr-8080-console.log &
    - So play around with attr of ItemTransformer
    - try setting attributes key values as strings

# 6/10/16
    - even non-japanese letters cause problems
    - just attributes
    - ok investigate the other ItemTransformer files in /tmp 
        - try comments
        - try try removing serialization and see if editing an item while tailing fails then.

# 6/15/16 
   - #1096
   - Using the pop-up editor to add tags, overwrites existing attributes.
       - payload doesn't include attributes anywhere and there's no way they have complex merging code, so they probably just overwrite tags from anywhere. This might be solvable by including the attributes in the payload... or by updating just the tags if possible. Let's checkout the payload on save first. So payload includes a blank attributes tag. Let's remove that. So it looks like on line 176 in `jda.view.fancybox._fancybox.js`, that only tags are being saved. But i'm not seeing any network requests. Actually attributes are being grabbed apparently, let's log that out, those should be blank because i'm not seeing any cross the wire. 
       - the attribute field just needs to be not called on that page

# 6/16/16
Investigated more into #1096. Turns out that attributes are sent back to the server regardless of what I do on the frontend. So the problem might be what steve did in preventing them from reaching the frontend in the first place. Reach out to him first and then try to find the initial Item call which currently brings down an empty array of attributes.

# 6/29/16
I'm now investigating what changes took place in the code when this started failing. So June 11th. Damn. None of Steve's changes are tracked. Ok let's see what Koko says about these changes having persisted. Only thing to do is to look into how the server is delivering the payload since it's not the frontend's fault for not receiving the data it needs! I could also look into the handling of the payload that is sent back to the server, try to make it ignore the "attributes".

# 7/6/16
Looking into how to setup an automatic RSS feed for importing the Asahi news headlines:

http://www3.asahi.com/xml/portal/ajw.xml

I have access via curl. Now to setup a cron job. Let's put this all within the '/sftp/ftp-user/' directory on the development server to maintain the process as before.

# 7/7/16
- cron job for a specific time
- ok installed feedparser onto production for some xml parsing tests

# 7/8/16
- log onto production and continue working with `asahi_test` feedparser

# 7/9/16
Setup ADK on development and production environment.

# 7/11/16
Finish Setting ADK on development and production environment.

# 7/12/16
RSS scheming and trying to debug sebastian's issue

# 7/15/16
- #1100 ideas:
  - put files in one place via cron job
  - once a month combine files manually or via cron
- ok so right now, for some reason, my subscriber.txt feedparser is not pulling down the whole xml file, so let's do that with bash instead and then feed that through my new converter.py file

## thoughts on setting up Asahi upload automatically
- upload images to AWS S3 upon reception
- would need error reporting on failure of some kind - email?
- create a python file that automates the formatting and JSON linting
- and then a bash file that just itself runs on a cron

# 7/19/16
- Great, ok got the proper file formatted properly and coming down via a script and bash. It's sitting within `/var/www/zeega/asahi_rss_test`

# 7/21/16
- debug session with sebastien notes:
- two different `/items` requests are going out, one 200s, the other 401s. Both are XHR requests
- a `PUT` 401s on Seb's computer when he drags an item to the collection box
- investigate request headers. A succesful ones looks like: `text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8` and a failed one looks like: `image/webp,image/*,*/*;q=0.8` so it might be getting chopped off somehow. The failed one also accesses: `.../collection/null` while the other hits `.../collection/2053818`
- test out whether or not I can use my VPN to replicate the issue

# 7/25/16
- Checking out if Steve's re-ingest worked. Unfortunately there are still blank pages for items (and these items are not blank in our db). So let me see if having attributes is still the problem, as it was before. Ok very strange, I removed the attributes and it still didn't load, then added them back and now it does. Maybe I didn't wait for enough time to propagate. Ok, trying this again but with logging, to see if that was even fixed... Ok, not seeing any errors in `./opt/solrHeatmap/solr-5.5.0/server/logs/solr-8080-console.log`. 
- Ok, my theory is that removing attributes and readding them fixes the problem. Steve's change in how attributes are stored didn't change pre-existing items are stored (only new ones)... even though that's what the reingest is supposed to have accomplished. How else would my manual attribute upload (via the dashboard) fix things otherwise? 
- Damn, ok so I removed a single attribute, then saw [this](https://gist.github.com/horak/743095c88e7449d4475f2c87f545ba32) output and then the item loaded. I couldn't discern anything out of the ordinary in there but let's also test to see if _any_ edit would accomplish this: Sweet! Ok so deleting a tag will also work, but it takes time for some cron job to update the entity. 
- Next up, maybe just a small edit to the title or something, will that also fix the display problem: Yup
- **In summary: Steve performed a re-ingest, blank items are still not propagating. But I discovered that any edit on an item's metadata will populate all the necessary info. Asking Steve if he thinks we should setup a script to try and do that. **

# 7/26/16
- Ok so issue 1099: 
- Tested out "button" on client with clean cache and from Japanese IP address, was not able to replicate.
- But I did get a GET `collections/null` at one point though I don't know how to replicate it.
- so what's happening is that the request isn't going through for some reason (unauthorized) and this then leads to the collection being unable to be accessed which then prevents the button that is assigned that route from pointing to it correctly... so I could try to find that code, thing is, are they authorized before or just incorrectly on that page?
- what makes the collection request there so different? Actually I think it has less to do with the collection request and more with... 
- ok interesting, i'm on the VPN, on the search route and when I search for "fire" with "all formats", I get a 404 (Not Found) on a GET request `http://jdarchive.org/en/null`, though nothing else seems to fail. Going to that collection works perfectly and also allows dragging etc. So this 404 seems to have zero impact. So let's just focus on the `401`s for now.
- to try on Seb's computer: are there any authorization issues on logon?
- so what if I throw some debugging into the zeega API? Maybe log some 
- Gearing up for a stackoverflow question:
```
I've encountered a very perplexing problem. I'm not looking for a solution as much as I'm looking for some debugging ideas.

I have a php server running symfony. Here are the strange facts:

1. Users experiencing this problem are successfully authenticated and 200 on all requests except a specific route, on which they 401.
2. Users in the US can access this route, those in Japan can't.
3. This issue happens across browsers
4. A VPN was not able to replicate the issue.
```
- For some reason there are `PUT` requests that 401 on their end that 200 for me. Let's examine those differences. I'm going to sched another chat with Seb to investigate those further. Let me first put some logging in `/var/www/zeega/src/Zeega/ApiBundle/Controller/ItemsController.php:445`, since it's the only place that could be throwing out that 401. That code indicates that the user just isn't set. So the next thing to test would be to see if Seb is actually logging in properly. 

# 8/1/16
Spoke with Sebastien last night. It seems, strangely, that he's getting different console logs than I am. He's able to login successfully and doesn't seem to trip any wires until he start adding things to the collection box. I tested out using a different account with him but all the same problems arose. Console.logging in `ux/jda.ux.home.js` did propagate. 

# 8/3/16
Sebastien wasn't feeling well, rescheduled but worked on what I should test:
- test propagation first in ux/jda.ux.home.js (REMOVE)
- log ItemsController user object at line 444 (REMOVE - and remove backup file as well)
    - logging to `/var/log/apache2/horak-errors.log`
- I'm not sure how to "release" code for zeega... ok to figure this out I'm grep'ing for the presence of a string elsewhere, maybe these files are also concatenated and minified somewhere.  

- tail `/var/log/apache2/error.log`
- what events, other than the collection box, can I get to throw unauthorized logs? 
- could try to see where http event are happening and log something out there.
- Can I somehow log some authentication related thing on the collections page, maybe on login? 

# 8/6/16
- issue 1100 - moved everything onto dev server where it belongs. `/var/www/zeega/asahi_rss_test`
- So these guys come in like every 5 minutes. The question is, do they repeat? Well they must, because if not there would be 5*60*24*31 = 223,200 per month. So that means I'll need something to handle duplicates... let's test out these assumptions. Ok, yeah even after 15 minutes, a `diff` doesn't show any changes. But every five minutes I should draw anyway. So a cron job runs `./sub` every 5 mins. Then another cron diffs them and if there is a diff output, it adds them to a monthly file. Converter That monthly file could still have duplicates, but those can be removed later. So let me work on the actual data formatting first.
- ok that's coming along nicely, now to iterate through the different items in a given file.

# 8/8/16
- test propagation first in ux/jda.ux.home.js (REMOVED)
- log ItemsController user object at line 444 (REMOVE - and remove backup file as well)
     - maybe try logging to the regular one 
     - nice ok big lesson: the live php server files are located in `/var/www/jda/src/JDA/CoreBundle/Controller`, but huh there aren't any files there that have anything to do with my problem. no 401s or `PUT`s to look for.
     - ok so chmod itemscontroller... and then log user itme on login 
     - log user item to error log on put....
- Can I somehow log some authentication related thing on the collections page, maybe on login? 
- two steps forward:
   1. see where I need to log for php output
   2. stackoverflow this strange 401 put issue
   3. why doesn't chmod 777 still give me this error (in `error.log`): `[error] [client 184.73.177.100] PHP Warning:  error_log(/var/log/apache2/error.log): failed to open stream: Permission denied in /var/www/jda/src/JDA/CoreBundle/Controller/ItemController.php on line 26`

# 8/11/16
- worked on grabbing and formatting text on issue 1100

# 8/14/16
- REGEX out that full width paren (WHY WOULD THEY PUT THAT IN THERE WHO KNOWS) on issue 1100

* 8/17/16
- issue 1100 - Extract author from paragraph text and partially format that text as well.

* 8/19/16
- test if previously problematic items are being displayed on new system: 
- if they are then toss over those items that were lost for import through their system.
- they are!
- check if those items are already there! Go into backedup DB and find an item and then search for it...
- finish processing string in issue 1100
- worked with ADK on rss strategy

# 8/21/16
- There are some submission issues as reported by Seb, looking into it now.
- Added items myself that didn't show up in the db...
- maybe tail error reporting and try again.

8/23/16
- diagnose waku issue
- debug kahoku students' problems
- setup call with seb
- 1100: parse through all items in feed, then throw into item array, check metadata visually, then test an upload
- might need a way to check for dups in the conv process...

# 8/23-9/3 
- in concussive state 

# 9/3 - 9/5/16
- JDA solr errors
- wrote tohoku students' recommendations for fixing issues with submissions

# 9/6/16
- created banner and new page to announce the updates
- looked into SMTP credentials

# 9/7/16
- exported missing items and sent them to James

# 9/11/16
- fixed URI parsing for Asahi feed
- now iterated through all items and worked on de-duping process because of cron frequency

# 9/13/16
- setup cron job for pulling down asahi feed every 5 minutes

# 9/19/16
- exported older ASAHI data, formatted metadata, uploaded images to S3, and sent over files to ADK

# 9/20/16
- Create separate files for each new item to handle duplicates more effectively. 
- Remove old xml files after processing

# 9/21-22/16
- Documentation for Asahi cron job process
- Iron out bugs

# 10/7/16 
- worked on kahoku shimpo script
- downloaded more kahoku items

# 10/8/16
- set/by uses `date_created`
- API doesn't allow date sorted retrieval even though it has the "by" url param...
- Ok, the kahoku script to pick up wherever it last left off during pulling
- I had investigated different date options none would have worked for our use case.

# 10/10/16 - 10/15/16
- Add de-duplication service, add to documentation
- re-organize and documentation

# 10/15/16
- asahi only has one image, which they download, and then link to on S3 as a "uri". 
- download higher res image and created S3 link for its future location

# 10/15-24
- added command line parsing
- added separate output folders
- combined files, validated json, and ensured proper formatting
- wrote instructions for ADK 

# 10/25/16
- Incorporated movies, images, and documents into scraper.

# 10/26/16 - 10/27/16
- Finish consolidating different scraper types.
- Finished documentation: added cron and calls and more instructions.
- take care of last of bugs