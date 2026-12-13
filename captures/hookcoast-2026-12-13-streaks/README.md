# Horizontal streaks, Hook Coast slot 4, build 36 (4a72d9e), 2026-12-13

Mods 60fps + screenfx-off + flares-off, debug.hakux.dither unset.

1. `debug.hakux.skipvsh 24c0edec3cb8b2b7` (logcat: "draw dropped (skipped (debug)): n=6 ... tex=228,228,228,228 rt=1"):
   the horizontal streaks are gone everywhere (walls, posts, snow, sky) together with the haze layer. So the streaks come from #266.
2. Pixel histories (h = 1280x960 host pixels of the main target):
   - pix_streak_h874_131.txt: picked by diffing a fog-on and a fog-off rtdump of the main target (two different frames).
     Here #266 (draw 2871327) left the pixel unchanged (98c6 -> 98c6): it's wall drawn by vsh 409f50681a1cd9fa.
     The pick is probably a geometry edge that shifted between the two dumps, not a streak. Treat it with caution.
   - pix_clean_h874_128.txt: sky; #266 (draw 3089767) changed c653 -> c231.
   The two histories are of different swaps (4283, 4604), and their main target is reported as rt 270 vs rt 1.
