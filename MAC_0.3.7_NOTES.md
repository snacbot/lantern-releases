# Lantern 0.3.7 for Mac

- Smaller deliberate mouse shakes can restore brightness. System motion no longer interrupts a shake from a verified Synergy helper.
- Shake detection uses event timestamps and filters out rapid cursor jumps.
- Opening a full-screen window while already idle no longer cancels idle dimming.
- Display rescans preserve active software dimming when hardware control appears late.
- The local rolling log now records recovery, brightness requests, confirmed writes, hardware changes and display sleep transitions without verbose logging.
