# Lantern 0.3.7 for Windows

- Shake recovery now checks for repeated movement from the mouse itself, so desktop cursor jumps alone cannot trigger it.
- Opening a full-screen window while already idle no longer cancels idle dimming.
- Display rescans preserve active software dimming when hardware control appears late.
- The local rolling log now records recovery, brightness requests, confirmed writes, hardware changes and display power transitions without verbose logging.
