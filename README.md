# Chris & Kristina – Save the Date and Wedding Details

An interactive save the date and a wedding details page for the wedding of Chris Nicolaou and Kristina Langer on Saturday 28 August 2027.

- Save the date: https://chrisandkristina.au
- Wedding details: https://chrisandkristina.au/details/

> **Do not rename, move or delete the `details` folder.** The QR code printed on the invitations points to `chrisandkristina.au/details/`, and printed invitations can't be changed. The page inside it can be edited freely; only the address has to stay the same.

## Wedding details page (`details/`)

The page guests reach by scanning the QR code on the invitation. It skips the envelope and goes straight to the information:

- Order of the day: ceremony 1:30 pm, drinks and canapés 3:30 pm, reception 5:30 pm, last dance 9:30 pm, farewell 10:00 pm.
- Ceremony at St George Greek Orthodox Church, with parking notes. Reception at The Alpen, Mount Cotton.
- Directions buttons that open Apple Maps on iPhone and Google Maps everywhere else.
- Dress code, a Wishing Well note, the RSVP date, and Call and Text buttons for RSVPs. The Text button starts the message with a line about the wedding.
- "Add to calendar" with the real times (1:30 pm to 10:00 pm), handled per device in the same way as the save the date.
- A live countdown to the ceremony, petals, and sections that fade in as you scroll. Tapping the flowers or the wax seal scatters petals.
- Ceremony, Reception and RSVP buttons under the countdown jump straight to that section.
- **The order of the day is a scrolling watercolour scene.** A painted scene pins to the top of the screen while the timeline scrolls underneath, and a group of four guests walks through it as you scroll: past St George's (with falling petals), through the amphitheatre garden with champagne, into the pavilion at golden hour with festoon lights, past the last dance under string lights, and through a sparkler send-off at the farewell. Each scene paints itself in as the guests arrive, and the matching stop in the timeline lights up. The guests never go faster than a brisk walk, however fast someone scrolls; after a big fast scroll, the scene dissolves forward once the page stops so they don't have to race to catch up. Guests with "reduce motion" switched on see a single still painting instead.
- A floating music button plays "Dahil Sa Iyo" (piano). It only plays when tapped, and a small "Play music" label points it out for the first few seconds.

| File | What it is |
| --- | --- |
| `details/index.html` | The whole details page in one file. |
| `details/wedding-day.ics` | The calendar entry for Apple Calendar and Outlook. Google Calendar uses a link inside the page instead. |
| `details/preview.jpg` | The image shown when the details link is shared. |
| `details/music.mp3` | The song for the details page. |
| `details/art/` | The watercolour artwork: `scene-1.webp` to `scene-5.webp` (one per stop) and `guests.webp` (the walking guests). They only load as guests scroll near the order of the day, so the top of the page stays quick. |

The RSVP phone number is written in a coded form in the page source, so simple spam bots that scan websites for numbers are less likely to pick it up. The page also asks search engines not to list it.

## Save the date page (`index.html`)

- Opens on a sealed envelope with petals drifting in the background.
- Tapping the envelope breaks the wax seal, folds the flap up to show the lining, and lifts a rolled scroll out. The scroll unrolls, the flowers bloom and the names write themselves in.
- Shows a live countdown to the wedding day.
- Plays music once the envelope is tapped, with a speaker button to mute it.
- Has an "Add to calendar" button. On Android it opens Google Calendar with the date filled in, on iPhone (Safari) it opens Apple Calendar's add screen, and on other devices it offers a choice of the two.
- Responds to touch: dragging a finger or moving the mouse leaves a trail of gold sparkles, nudges the petals and tilts the card. Tapping the flowers scatters petals.
- The envelope button under the scroll closes it again so it can be replayed.
- Scales to fit any phone, tablet or computer screen.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page: layout, styling, animation, fonts and script in one file. |
| `music.mp3` | The track that plays when the envelope is opened. Optional: without it, the page plays a built-in piano piece. |
| `save-the-date.ics` | The calendar entry used for Apple Calendar and Outlook. Google Calendar uses a link inside `index.html` instead. |
| `preview.jpg` | The image shown when the link is shared in Messenger or a text. |
| `CNAME` | Created by GitHub Pages. Holds the custom domain, so don't delete it. |

File names are case sensitive and the page looks for them exactly as written above.

## Hosting

The site is hosted on GitHub Pages from the `main` branch, root folder, with the custom domain `chrisandkristina.au`.

DNS is managed at VentraIP:

- Four `A` records on the bare domain pointing to `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`
- One `CNAME` record for `www` pointing to `sergen93.github.io`

## Making changes

- **Text, names or date:** edit `index.html`. If the date changes, also update the countdown target (search for `Date.UTC`), `save-the-date.ics` and the Google Calendar link (search for `calendar.google.com`).
- **Wedding details:** edit `details/index.html`. If a time or venue changes, also update `details/wedding-day.ics` and the Google Calendar link in the page, and the countdown target if the ceremony time moves.
- **Details page music:** replace `details/music.mp3` with another file of the same name.
- **Artwork:** the scenes and guests were painted with code, so changes such as different outfits or another stop in the timeline mean re-making the files in `details/art/` rather than editing them by hand.
- **Music:** replace `music.mp3` with another file of the same name. Keep it to a few megabytes so it loads quickly on mobile data.
- **Link preview image:** replace `preview.jpg` with another image of the same name, 1200 × 630 pixels.

## Uploading changes

On GitHub, open the repository, choose **Add file**, then **Upload files**, and drag the files in. GitHub keeps the folder structure of whatever is dragged in, so open a folder and drag what's inside it rather than the folder itself. Dragging a `details` folder that has another `details` folder inside it creates `details/details/`, and the page won't be at the address the QR code points to.

After committing, the top level of the repository should show `CNAME`, `README.md`, `index.html`, `music.mp3`, `preview.jpg`, `save-the-date.ics` and the `details` folder, and `details` should hold `index.html`, `music.mp3`, `preview.jpg`, `wedding-day.ics` and the `art` folder directly.

After committing, GitHub Pages republishes the site within a minute or two. Phones may show the old version for a short while until their cache refreshes, and apps such as Messenger can keep an old link preview for links that were already shared.

## Notes

- The save the date's countdown runs to midnight at the start of 28 August 2027, and the details page's countdown runs to the ceremony at 1:30 pm, both in Queensland time.
- Phone browsers only allow sound after a tap, so the music starts when the envelope is opened.
- The fonts, Pinyon Script and Cormorant Garamond, are built into `index.html`, so the page makes no requests to outside services. Both are under the SIL Open Font License.
- Guests who have "reduce motion" switched on in their phone settings get a still version with no petals or animation.
- Only use music the couple has the right to share publicly, since the file can be downloaded from this repository.
