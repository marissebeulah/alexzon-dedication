# The Dedication of Alexzon & Zcyreill

An animated invitation website for the child dedication of two brothers, Alexzon Jay M. Gallo and Zcyreill Prince Latras, held together with Alexzon's birthday celebration on December 27, 2026.

**View the invitation:** https://marissebeulah.github.io/alexzon-dedication/

## What's on the page

- A sealed envelope that guests open to enter
- Photo galleries for Alexzon and Kuya Zcyreill
- A countdown with an "Add to Google Calendar" button
- Date, church, reception and dress code, with map links
- Godparent lists for each child, with a name finder
- A prayer and RSVP section
- Background music with a play/pause button

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole website: layout, styles and code |
| `Alexzon.jpg` | Main photo, also used as the link preview image |
| `photos/` | Gallery photos of both boys |
| `celebration.mp3` | Background song |
| `victory-chapel-logo.png` | Church logo |

## Making changes

Everything is edited in `index.html`. Search for the names below to find the right spot.

| To change | Edit |
| --- | --- |
| Date, time, venue, reception, RSVP contact | `const EVENT` |
| Alexzon's godparents | `NINANGS` and `NINONGS` |
| Zcyreill's godparents | `Z_NINANGS` and `Z_NINONGS` |
| Alexzon's gallery photos | `const PHOTOS` |
| Zcyreill's gallery photos | `const KUYA` |
| Background song | `SONG_FILE` |

- Put each godparent's name in quotes, with a comma between names. The totals update on their own.
- Leave an `EVENT` field as `""` to hide that line.
- `date` is in Philippine time and drives the countdown. If the date changes, update `dateText`, `timeText` and `timeShort` too, plus the December 27 shown in the birthday section.

## Previewing and publishing

To preview, open `index.html` in a browser. There is nothing to install or build. An internet connection is needed for the fonts.

To publish, commit and push to the `main` branch. GitHub Pages updates the live site, usually within a minute or two.

## Credits

- Website made by Louie Marisse Delideli, JANRIS – Tagum Affordable PC Builder
- Music: "Celebration" by Forrest Frank
- Fonts: Cormorant Garamond, Great Vibes and Quicksand, from Google Fonts
