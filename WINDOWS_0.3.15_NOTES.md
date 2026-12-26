# Lantern 0.3.15 for Windows

**Installation notice**

The Windows installer and app are unsigned. Windows may show an unknown publisher or SmartScreen warning. Lantern verifies in-app updates using a separately signed update manifest.

**Brightness and recovery**

- Waking after an app change now applies the current brightness profile without briefly restoring the previous app’s level.
- A failed display scan no longer triggers a connection preset or applies remembered startup brightness.
- Shake to wake starts a fresh gesture after each cooldown. Repeated restores discard older brightness targets.
- Phone controls now clear queued slider changes when you restore brightness or choose a preset.
- Switching pointing devices keeps the shake cooldown in effect.

**Sign-in**

- Canceling an email sign-in now dismisses late errors from that request.
