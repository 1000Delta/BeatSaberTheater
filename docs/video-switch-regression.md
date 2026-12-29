# Video switching and preview checks

Use a disposable custom level and two distinct local videos. Back up the level's
video configuration and media before testing. Removing a configuration also
removes its downloaded videos.

1. Select the level, assign video A and wait for the video to prepare. Start
   and stop Preview twice. The label should follow playback and the audio
   should return to normal stereo after stopping.
2. While A is prepared, remove its configuration using the trash button.
   Assign B. Preview B, then select a different level with a known working
   video. Check that neither operation tries to open A.
3. Repeat with Delete Video, keeping the configuration. Download again and
   confirm that the first frame and audio belong to the new download.
4. Start Preview and immediately change levels while the clip loads. Repeat
   by stopping and starting Preview on the same level. Only the most recent
   request should start audio or change stereo panning.
5. Play a level and return to the menu. Confirm that its video starts at the
   configured offset and the next level still previews normally.

Check the game log for attempts to reopen the deleted file, empty media
sources, and task-start exceptions in OnPreviewAction. Repeat with MP4
and WebM if both formats are available.
