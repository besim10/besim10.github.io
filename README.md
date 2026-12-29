# Website of Taxi Jam

The start page, the privacy policy, `app-ads.txt` and the levels for the game Taxi Jam.

- `index.html` is the start page, with the contact address for players.
- `privacy.html` is the privacy policy. AdMob, both stores and the game need its address, so do not rename the file.
- `app-ads.txt` tells AdMob that the ads in the game belong to this account. It must stay in this folder, next to `index.html`.
- `levels.json` holds the levels that the game loads when a player opens it. The "Publish" button of the level editor writes it and puts it online, so do not change it by hand. The game needs its address, so do not rename it either.

There is nothing to build. Change a file, commit and push it, and GitHub puts it online after a minute or two.

When the game starts to handle data in another way, for example with a second ad network or with statistics, change `privacy.html` and the date at the top of it.
