# Touch controls and Arcade pressure

Approved for publishing after the local review. Touch controls now occupy reserved side rails in landscape and a separate lower deck in portrait, leaving the arena unobstructed. Match Options pauses play and contains controls help, audio and Training tools. Playing surfaces prevent pinch and double-tap zoom; native settings scrolling remains available. Held inputs are cleared on rotation and focus loss.

Arcade opponents close strike distance before attacking, decide more frequently and use more attack follow-ups. Existing guard reactions, difficulty scaling and rivalry tactics remain. Non-Arcade CPU behavior, Training and local versus are unchanged.

Validation: nine touch/input/gesture checks and six Arcade checks passed. In a deterministic stationary close-range sample, attack decisions increased from 164/200 to 200/200, with mean decision delay reduced from 534 ms to 273 ms. These are code-level checks, not a real-device touch test. Live layout and navigation are checked after deployment.

New assets have distinct URLs so already-open pages remain compatible during rollout. The deterministic patch and source are in touch-arcade-update-source.zip.
