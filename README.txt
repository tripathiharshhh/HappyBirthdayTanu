💙 Tanya's Birthday Website — Setup Guide

WHAT'S INSIDE
-------------
index.html      → the password gate (opens first)
home.html       → the hub with the hero photo + 4 links
journey.html    → "Our Journey" timeline
love.html       → "Why I Love You" (6 reasons)
memories.html   → "Special Memories" photo gallery (8 photos)
letter.html     → "For You" — click the envelope to open the letter
css/style.css   → all the styling (colors, fonts, layout)
images/         → all photos live here as placeholders right now


1. HOW TO VIEW IT RIGHT NOW
----------------------------
Just double-click "index.html" — it opens in your browser.
Password: HarshTripathi  (not case-sensitive, spaces are ignored)


2. ADDING YOUR OWN PHOTOS
---------------------------
Inside the "images" folder, replace these files with your own photos —
just KEEP THE EXACT SAME FILE NAME (e.g. your photo must also be named
"photo1.jpg", even if the file itself is a totally different picture):

  hero.jpg    → the photo on the home page
  photo1.jpg … photo8.jpg → the 8 photos in "Special Memories"

Tip: if your photo is a .png or .heic, just rename it to end in .jpg —
browsers don't actually check the file contents, only really old software
does.


3. EDITING THE TEXT
--------------------
Open any .html file in Notepad / TextEdit (or right-click → Open With →
Text Editor). Every spot that still needs your words is wrapped in
[ square brackets ] and written in italics, for example:

  [Write about the moment you first met Tanya — where you were...]

Just delete the bracketed sentence and type your own line in its place.
Do this in:
  - journey.html   (6 milestones — dates + short stories)
  - love.html      (6 reasons — one line each)
  - memories.html  (8 captions under each photo)
  - letter.html    (the birthday letter, 3 paragraphs)

Two dates are already filled in on journey.html (17 Jan 2026 and
23 Jul 2026) since you gave me those — the rest are marked
"[Placeholder date]" for you to fill in.


4. SENDING IT TO TANYA
------------------------
A file on your computer can't be opened from a link, so to actually send
it to her you'll want to put it online somewhere for free, for example:

  Netlify Drop — netlify.com/drop
  Just drag the whole folder onto the page and it gives you a live link
  in about 10 seconds. No account needed.

Once it's live, send her the link on July 23rd — she'll land on the
password screen first. 💙


5. CHANGING COLORS / FONTS (optional)
---------------------------------------
Everything is controlled from the top of css/style.css under ":root" —
change any of those hex codes and it updates the whole site at once.
