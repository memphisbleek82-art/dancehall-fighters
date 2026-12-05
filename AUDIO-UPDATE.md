# Song selection and audio volume fixes

- Added a visible four-song picker to fighter and arena selection, including Training and Arcade fighter selection. Q/E, controller triggers, previous/next buttons and the dropdown change tracks.
- Remembered the chosen song and carried it into fights and subsequent rounds.
- Added Audio settings during selection and matches, with live Music and Effects & announcer sliders, mute and an effects test.
- Connected settings to music and combat effects globally rather than only while the Settings scene is open.
- Routed music through Web Audio gain controls, with a native media fallback.
- Removed the announcer's minimum volume; zero and mute also cancel queued speech.
- Prevented blocked browser storage and repeated Settings scene handlers from interrupting volume changes.

The `audio-update-source.zip` package contains the readable interface, deterministic
release patch, and regression checks. All four MP3 tracks are from the original
game package. The controls redesign and sequential P1 Training selection remain
part of the release.
