---
name: songtoolkit
description: Opens the Songwriter Tool Kit, a songwriting page for beginners with a guided first song, lessons, lyric sheet, Claude chat, rhymes, chords, lyric checks and printing. Use when the user types /songtoolkit, or asks to open, install, update or reset the Songwriter Tool Kit. Not for the Suno Song Kit, which has its own command.
---

# Open the Songwriter Tool Kit

The kit is one web page that lives in the user's own Claude account as a private artifact. The files are in `assets` next to this file:

- `index.html` is the page. Its version is in the `stk-version` meta tag near the top.
- `rhymes.txt` is a 5,000-word starter list for rhymes.

Each user gets their own copy, so songs save to their account and the chat uses their own Claude usage.

## Steps

1. **Look for their copy.** List the user's own artifacts and find the title "Songwriter Tool Kit". Don't mix it up with "Suno Song Kit". That's a different page, so never publish over it. If there are two copies, use the newest one and mention the other.

2. **If they have one, open it now.** Use the Artifact tool's open action, and don't ask first. Then read the first 15 lines and compare `stk-version` with the one in `assets/index.html`. Versions go up by 0.01.
   - Same or newer: you're done. Never put an older page over a newer one.
   - Older: say in one line that an update is ready and their songs are safe. If they say yes, publish `index.html` and `rhymes.txt` over their copy (same slug, `base_version` from the listing), leave the other files alone, check step 4, and open it again.

3. **If they don't have one,** publish a new artifact from `assets/index.html` (as `index.html`) and `assets/rhymes.txt` (as `rhymes.txt`). Title: `Songwriter Tool Kit`. Icon: `music`. Don't edit the files.

4. **Declare what the page can use,** right after the first publish:
   ```
   { "db": {}, "user": {}, "sample": {}, "downloads": true }
   ```
   `db` and `user` save songs to the account. `sample` lets the page ask Claude. `downloads` saves the print page. Then open the page.

5. **Build the big rhyme list** for a new copy, once the page is open. Follow the `rhyme-builder` skill in this plugin with the default size. If there's no shell or no network, skip it. The starter list still works, and they can ask for it later.

6. **Tell them** in two or three short lines:
   - The link goes first, every time: **[Open the Songwriter Tool Kit](the url)**
   - On a new copy, say it's private to them, that Claude may ask permission the first time they save or use a Claude button, and to start with the Guide.

If they typed something after the command, like "help me with my chorus," open the kit first and then help with that.

## If something goes wrong

- **No Artifact tool here:** say the kit needs Claude's artifact feature (claude.ai or the desktop app), and offer to help with the song in this chat using the `song-coach` skill. Don't send the HTML file. Saving and the Claude buttons don't work outside an artifact.
- **Publishing is refused:** say what the message said in plain words. Don't host the page somewhere else.
- **Reset:** publish the files over their copy. Their songs stay. If they want to delete the whole thing, warn them first that their songs are stored with it.

Never put the user's lyrics or account details into the page files.
