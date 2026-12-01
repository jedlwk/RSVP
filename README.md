# Kah Ming & Jed's wedding invitation

One page with a unique link per invite. Replies go to a private Google Sheet, and you get an email for every new or changed reply.

## Files

- `site/index.html` is the invitation page. Open it on its own to preview with sample guests.
- `apps-script/Code.gs` is the backend. It runs inside the Google Sheet.
- `guests-template.csv` shows the guest list columns.

## Set it up

1. Make a new Google Sheet. Go to Extensions > Apps Script and paste in `Code.gs`.
2. Reload the sheet. Run Invites > Set up sheets.
3. Fill in the Guests tab. Use one row per link with one or two guests. Gender is F or M. Solemnisation is Y or N.
4. Publish `site/` to a static host such as Netlify or GitHub Pages. Put its address in `SITE_URL` in `Code.gs`.
5. Run Invites > Make links for new guests. Each row gets a token and a link.
6. In Apps Script, go to Deploy > New deployment > Web app. Set Execute as: Me and Who has access: Anyone. Copy the web app URL.
7. Paste that URL into `API_URL` at the top of the script in `index.html` and publish again.

Run Make links again whenever you add guests. Old links keep working.

When you deploy, Google asks you to allow Drive access. That lets the script save guest photos to a folder called "kah ming & jed: photos from guests" in your Drive. Only you can see it.

## Notes and photos

Guests can write you a note and add photos of you both on the "Leave us a note" page.

- Notes go to the Notes tab in the Sheet, and you get an email for each one.
- Photos are shrunk to a sensible size in the guest's browser, then saved to the Drive folder above.

## Your photos

The "A little of us" page, right after the cover, shows four photos: `site/assets/us-1.jpg` to `us-4.jpg`. Portrait photos work best. Swap a file to change a photo, keeping the same name.

## Music

Put your song in `site/assets/music.mp3`. It starts when a guest opens the envelope, and a small music button lets them pause it. If the file isn't there, the button stays hidden.

## What guests see

- Their names on the envelope and the cover
- Ladies' or gents' dress code, or both for a mixed pair
- The solemnisation section and a 10.30am countdown, only for solemnisation guests
- One RSVP block per person with a menu choice for each course

Replies can change until 06 January 2027, 11.59pm Singapore time. After that the form closes and asks guests to message you.

## Privacy

- Guest names live only in the sheet. The page asks for one invite at a time using its token.
- Tokens are random, so links can't be guessed.
- The page and `robots.txt` ask search engines not to index the site.

## Still to do

- Add the itinerary to `ITINERARY` in `index.html`.
- Add a WhatsApp preview image (`og:image`).
