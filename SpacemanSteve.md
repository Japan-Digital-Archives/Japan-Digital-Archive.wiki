
I'm currently adding heatmaps to JDA maps, replacing the data from geops.

## Things To Revisit

Clicking on the map brings up a list of nearby items. Clicking on an element in this list brings up the item's detail page. Creating the detail page failed in web/js/app/views/fancybox/jda.view.fancybox._fancybox.js on this.model.get('text').replace(/\r\n/gi, '
') because model.get('text') returns null or undefined. This code is the same on both dev and prod. I added a check for when the item has no text. It isn't clear why this was needed. When data came via get Featureinfo was there code to handle this? Did the field default to an empty string? Some other field's value? 

## Operational Trivia

Rebecca logs into prod by going through dev.