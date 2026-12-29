This folder is a website of notes, made to be read, and locked with a password. Reading it changes nothing in it.

TO READ IT
1. If it came as a zip archive, unpack all of it first. index.html opened from inside the archive shows an empty page.
2. Open index.html with a web browser and give the password. It needs no server and no network.

TO PUT IT ON THE WEB
Upload everything in this folder, as it is, to a place that serves plain files: GitHub Pages, an S3 bucket with static website hosting, Netlify, or any web server.
It also works in a folder below the top of a site. The address has to be one with https: a browser gives a page opened with http nothing to open the lock with.
The site reads its notes through frames that are not seen. A server that sends X-Frame-Options: DENY or frame-ancestors 'none' with every page keeps the notes from opening: allow frames from the same origin (SAMEORIGIN, 'self').
On the web too, only those who have the password can read the notes. Everyone can get the files, so a short password is found by trying.

WHAT IS IN IT
index.html   the page to open
app/         the script, the style sheet and the font of the site, and their licenses (LICENSES.txt; not locked: nothing of the notes is in them)
app/pdf*     what makes a PDF of a note, in the browser, when the reader presses the button for it. The PDF is not locked.
data/        the notes, the pictures and other files, and what the search looks through, all locked

Not locked: how many files there are, how large they are, and the version of the plugin. The names and the text of the notes, the folders and the files are locked.

Built from an Obsidian vault with the plugin vault-to-site. It shows the notes as they were when it was built.
