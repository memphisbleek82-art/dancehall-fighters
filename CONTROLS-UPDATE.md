# Controls and Training update

- Removed the always-visible diagnostic input box and the long control legend from matches.
- Added an on-demand Controls guide with separate Player 1, Player 2 and controller mappings. Opening the guide pauses gameplay; closing it resumes gameplay.
- Replaced Training's six plain text buttons with a compact toolbar, shortcut keycaps, recording status and a Fighters button.
- Restyled touch controls with distinct attack colours, stronger pressed states and clearer labels.
- Training now selects Player 1 first, then the training dummy. Both picks work with arrows, WASD, Enter, F, Space, mouse and the existing gamepad/touch menu input.
- Entering character selection no longer confirms a fighter using the keypress that opened the screen. Held and rapid repeated confirms are ignored.
- Player 1 can choose the dummy's initial character; the dummy moves to another slot. Player 1's ready badge and Escape allow changing the pick.

The deployment still uses all six release archives. This update changes archives
one and six. The previous script URL remains available for cached pages during
deployment. The original offline download is unchanged.

`controls-update-source.zip` contains the readable controls implementation,
release patch script and nine regression checks for Training, local versus,
VS CPU and Arcade. Unpack it beside the six release archives; extract the
archives into `preview/dancehall-fighters` and place the archives in `upload`
to reproduce the patch with `python3 maintenance/patch-release.py`.
