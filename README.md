# Dancehall Fighters

Browser game hosted at https://memphisbleek82-art.github.io/dancehall-fighters/.

The six `game-part-*.zip` archives contain the hosted release. GitHub Actions
extracts them, validates the archives, and publishes their contents to GitHub Pages
on pushes to `main`. Keep all six parts together when updating the game.

The game uses the `/dancehall-fighters/` path for its scripts, styles, character
artwork, stages, configuration and audio. The original 144 MB standalone offline
HTML is omitted because it duplicates the hosted assets and exceeds GitHub's
single-file limit. The original downloaded ZIP remains unchanged.

For local testing, unpack all six archives into one folder named
`dancehall-fighters`, serve its parent folder with `python3 -m http.server`, and
open `/dancehall-fighters/` in a browser.

Fan project by @thepassionateeye.
