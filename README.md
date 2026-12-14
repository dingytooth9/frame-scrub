# frame-scrub
Frame Scrub  A Chrome extension for animators. Step through YouTube and Vimeo videos frame by frame, capture and draw over poses, record short clips, and keep a reference library, all without downloading the video.  Everything runs locally in your browser. Nothing is uploaded anywhere.
Features

Scrub

Work in a 10, 20 or 30 second window centred on the current frame
Step by 1 or 10 frames with the arrow keys, buttons, slider or mouse wheel
Loop-play just the window
Choose the FPS (23.976 to 60) or auto-detect it; remembered per site
The window re-centres automatically when you jump elsewhere on the video's own timeline
Optional buffering of the window for smoother backward stepping

Capture and draw

Grab the current frame at the video's playing resolution
Crop, then draw with pen, line, arrow, circle and eraser, in six colours with adjustable thickness and undo/redo
Copy to clipboard as a PNG, download it, or save it to the library

Pose strip

Collect several poses into one image, side by side with a timecode and frame number under each

Clips

Record the current window as a video file (MP4 where Chrome supports it, otherwise WebM), with optional sound
Saved straight to your Downloads folder; stop early any time

Library

Save poses and videos with categories (Combat and Acting to start, add your own), notes and search
Videos keep timestamped moments (e.g. "0:42 sword parry") that reopen the video at that spot
Every pose links back to its source video and exact time
Annotated poses keep a clean copy too
Rename, merge or delete categories

Backup

One-click zip backup to Downloads/FrameScrub/backups
Restore merges into your existing library, so it's safe to run twice or use to move to another computer
A reminder appears after 30 days without a backup
Install
Download or clone this repo.
Open chrome://extensions and turn on Developer mode.
Click Load unpacked and choose the frame-scrub folder.
Open a YouTube or Vimeo video and press the backtick key (`).

To update, replace the files in the same folder and click the reload arrow on the extension card. Keep using the same folder, since your library is tied to the extension and a different folder counts as a new one. Removing the extension deletes the library, so back up regularly.

Shortcuts
Key	Action
`	Open or close the panel
← →	Step 1 frame (Shift = 10)
Space	Play or pause the window
C	Capture frame
M	Record clip (M or Esc to stop)
V	Save video to library
R / B	Re-center / buffer the window
Esc	Close

In the editor: 1–6 pick tools, Ctrl/Cmd+Z undoes, Ctrl/Cmd+C copies.

The full guide is in Frame-Scrub-Guide.pdf.

Limitations
DRM-protected video (Netflix and similar) captures as black and can't be recorded
Live streams aren't supported
Clips are recorded in real time from playback, so they aren't frame-exact; use Capture for exact frames
Variable-frame-rate videos can drift slightly in frame numbering
Clips and PNGs from the editor go to the Downloads root; Chrome doesn't let extensions pick subfolders for those
A note on use

Frame Scrub works with video in your browser and doesn't download it. It's intended for personal animation study and reference. Please respect the terms of the sites you use it on and the rights of the people who made the videos.
