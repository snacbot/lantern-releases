# Lantern 0.3.15 for Mac

**Brightness and recovery**

- Waking after an app change now applies the current brightness profile without briefly restoring the previous app’s level.
- A failed display scan no longer triggers a connection preset or applies remembered startup brightness.
- Shake to wake starts a fresh gesture after each cooldown. Repeated restores discard older brightness targets.
- Phone controls now clear queued slider changes when you restore brightness or choose a preset.
- A failed monitor write no longer discards a newer slider request. Repeated wake commands also leave an active display reconnection alone.

**Sign-in**

- Canceling an email sign-in now dismisses late errors from that request.

This Mac release remains a public preview.
