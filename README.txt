# Jaspreet & Himanshi wedding invitation

Upload **index.html** and the **assets** folder to the ROOT of a GitHub Pages repository (or upload the contents of this ZIP). Enable Pages from the main branch / root. Do not upload only index.html: it needs assets/wedding-music.mp3 and assets/cover-photo.jpg.

## What is included
- Original Onkar canvas handwriting animation and rotating Gurmukhi ring preserved.
- Original wedding pages, directions, calendar link, WhatsApp and SMS RSVP links.
- Embedded music extracted to assets/wedding-music.mp3 for more reliable playback. The music loops while the tab is active. iOS Safari and other mobile browsers block unprompted sound; guests can tap the invitation or the visible music button to start it. No website can override this restriction or guarantee background audio when the tab is closed/phone is locked.
- Touch swipe fallback for older Safari, plus CSS sizing fallbacks.

## Important before publishing
- The **Submit RSVP** button has no Google Apps Script endpoint configured (SHEET_URL is empty). It shows a warning. WhatsApp and SMS links are the available RSVP options.
- The Google Fonts stylesheet and external map/calendar/WhatsApp links require internet access.
- Test on a real iPhone Safari and Android Chrome before sharing. Not every obsolete browser can support canvas, SVG and CSS animations identically.
- Ensure you have permission to distribute the embedded song.

Music now attempts autoplay on load, with automatic tap/swipe/keyboard fallback when Safari or Chrome blocks audible autoplay.
