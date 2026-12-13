# Build 36 dither test, Hook Coast, 2026-12-13

- APK: hakuX-debug-claude-vibrant-cerf-lmdbik-36-4a72d9e-sd865up.apk (claude/vibrant-cerf-lmdbik 4a72d9e)
- Scene: slot 4 (Hook Coast village), mods 60fps + screenfx-off + flares-off
- dither_game_lines.txt: the `dither:` lines after a fresh load with debug.hakux.dither unset
  (DITHERENABLE 1: 898 lines, DITHERENABLE 0: 896: the title switches it per draw batch)

| debug.hakux.dither | Hook Coast sky/fog |
|---|---|
| 0 | hard-edged cloud contours + horizontal bands (same as build 35) |
| 1 | smooth; contours and bands gone |
| unset (as the title), fresh load | smooth, same as 1 |

- Live switch: going from 0 back to "" (empty) did not return to "as the title"; hakuX kept "off" until the next core start.
- dither 1: a fine regular grid (the 4x4 ordered pattern, upscaled) is visible in flat hazy areas at full resolution on the phone screen.
- Slot 1 (route.cfg calls it Bowerstone) now holds a Hook Coast archway scene, not Bowerstone; checked with dither 1, no crash, HUD fine.
