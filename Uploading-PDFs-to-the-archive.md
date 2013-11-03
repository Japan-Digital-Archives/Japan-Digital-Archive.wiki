# Background

We've received a number of PDF files over the years that would be great in the archive. However, we don't host any of our own content, so we have to upload them to DocumentCloud. This document outlines the process

# Uploading

1. ssh into production
2. `cd ~/jda-scripts/pdf/` (*Note:* this is a clone of the [scripts](https://github.com/Japan-Digital-Archives/scripts) repo)
3. Copy all of the PDFs you want to upload into **this** directory. You will probably need to use [scp](http://unixhelp.ed.ac.uk/CGI/man-cgi?scp+1) to do this.
4. `./uploadPDFs.sh`
5. If you got any messages saying a document upload has failed, continue to step 6, else skip to 9.
6. If some pdfs failed to upload, the ones you still need to upload will remain in the directory. The rest will have been deleted. You will need to manually upload these to DocumentCloud. The credentials we use can be found in `upload.py`
7. Once you have these uploaded, you'll need to run `./manualAdd.py` and generate a new JSON import file.
8. After you've finished adding all of the items and created the JSON file, you need to run `./manUpload.sh`
9. You now need to reload SOLR. You should be able to do this by simply running `r_solr` on production.
