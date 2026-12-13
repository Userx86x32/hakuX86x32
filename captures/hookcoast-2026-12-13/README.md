# Hook Coast fog captures, 2026-12-13

- APK: hakuX-debug-master-35-23e61f4-sd865up.apk (build 35, master 23e61f4)
- Scene: savestate slot 4, Hook Coast village street (made by the user)
- Mods during the captures: 60fps + screenfx-off + flares-off
- Device: SM-S926U, Android 17

Mod A/B (60fps only, +bloom-off, +screenfx-off, +screenfx-off+flares-off): streaks in all four.

Files (text only; screenshots, videos and the .raw targets stay on the test PC):
- psframe.txt: `debug.hakux.psframe 7`, swap 295 (core pid 23971)
- logcat_psframe.txt, logcat_rtdump.txt: hakuX-hle-back/pipe/hle logcat after each step
- rtdump_files.txt: names of the dumped targets for `debug.hakux.rtdump "2+173,1,180,228,230,178"`, swap 1993
  (180, 228, 230, 178: "skipped: no surface")
- pix_sky_200_150.txt + logcat_pixhist_sky.txt: `debug.hakux.pixhist "200,150"` (sky band), swap 5123
- logcat_pixhist_ground.txt: the ground trace (`"380,780,k"`, then `"380,780"`, then `"380,781,k"` after
  a reload) never armed or wrote a pix file
