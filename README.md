# Face Transform — Finger Scrub + Move/Resize/Rotate/Zoom Toolkit

## What this version adds
The video frame now has a proper minimal toolkit instead of one
hidden corner handle:

- **Move** — a small move-icon handle at the top-left corner of the
  video. Click/tap and drag it (not the video itself) to reposition
  the whole frame anywhere on screen.
- **Resize** — a small resize-icon handle at the bottom-right corner.
  Drag outward from center to grow the video, drag inward to shrink
  it. Resizing is anchored at the video's center, so it grows/shrinks
  evenly in all directions rather than just from one corner.
- **Rotate** — a small rotate-icon handle at the top-right corner.
  Drag in a circular motion around the video to spin it to any angle.
  Handles the angle wraparound correctly so there's no sudden jump
  when crossing from +180° to -180°.
- **Zoom** — a vertical +/- control fixed to the right edge of the
  screen, with a small fill track showing the current zoom level.
  Click + to zoom in, − to zoom out. This is independent of dragging
  the resize handle — both adjust the same underlying scale, so they
  stay in sync with each other.

All four are built on a single transform system (translate + rotate +
scale), so they compose correctly together — you can rotate the video
45°, then resize it, then drag it, and resizing/rotating still behave
correctly relative to its current state rather than fighting each
other.

## Gesture (unchanged)
- Index fingertip at the left of frame -> video at 0:00
- Index fingertip at the right of frame -> video at the very end
- Proportional in between, smooth glide, gentle magnetic settling
  toward the nearest 3-second face segment when your finger holds
  still.
- The video does NOT play on page load or when the camera is simply
  turned on — it stays paused until a finger is actually detected.

## Layout: docks right, sized for embedding
Still defaults to docking on the right side, sized to fill most of
that half of the available space — tuned for sitting inside a
Squarespace iframe next to text content on the left.

## Files
- index.html — the page
- face-transform-scrub.mp4 — your 41s / 13-face video, tight-keyframe
  encoded for smooth gesture-based seeking
- poster.jpg — first-frame still shown before video loads

## Tuning the toolkit
Near the top of the transform script block:

    const MIN_BASE_WIDTH = 180;   // smallest the base frame can be on load
    const SCALE_MIN = 0.4;        // smallest zoom/resize multiplier allowed
    const SCALE_MAX = 3.0;        // largest zoom/resize multiplier allowed
    const ZOOM_STEP = 0.12;       // how much each +/- click changes scale

If resizing via the corner handle feels too sensitive or too sluggish,
that's governed by the ratio-of-distance-from-center math in
onResizeMove() — it's proportional by design (drag twice as far from
center = roughly double size), which should feel natural, but the
SCALE_MIN/MAX bounds can be widened or narrowed if needed.

## Tuning the gesture itself
    const SMOOTHING = 0.30;         // fingertip-position smoothing
    const X_MIN = 0.10;             // fingertip position considered "fully left"
    const X_MAX = 0.90;             // fingertip position considered "fully right"
    const STILL_THRESHOLD = 0.005;  // how little movement = "holding still"
    const STILL_FRAMES_NEEDED = 9;  // how long to hold still before magnetism kicks in
    const MAGNET_PULL = 0.10;       // how strongly it pulls toward nearest face

## Testing locally
Always use a local server — never double-click index.html directly.

    cd ~/Downloads/"FACE WEB"
    python3 -m http.server 8000

Then open http://localhost:8000 in Chrome by typing it directly into
the address bar. Test each handle (move, resize, rotate) individually,
then try combining them (rotate then resize, etc.) to confirm they
stay in sync.

## Redeploying to Netlify
    cd ~/Downloads/"FACE WEB"
    # copy these new files into your repo folder, overwriting the old ones
    git add .
    git commit -m "Add move/resize/rotate handles and zoom control"
    git push

Netlify auto-redeploys within a minute or two. Hard refresh your
Netlify URL (Cmd+Shift+R on Mac) to bypass cache and see the update.

## Embed into Squarespace
    <iframe
      src="https://your-netlify-url.netlify.app"
      style="width:100%; height:1000px; border:none; display:block;"
      allow="camera; autoplay"
    ></iframe>

The allow="camera" attribute is required or Squarespace silently
blocks the webcam inside the iframe. A taller iframe (1000px or more)
gives the video more room to size itself generously.

## Notes
- All tracking runs locally in the browser. Nothing is uploaded.
- Drag/resize/rotate/zoom state is NOT saved between page visits —
  it resets to the responsive right-docked default each time someone
  loads the page fresh. If you want it to remember a visitor's last
  arrangement between visits, that's a small addition (localStorage)
  — just ask.
- Webcam preview (bottom-right corner) stays fixed in the screen
  corner always, independent of where the main video is moved/rotated
  — this was a deliberate choice from earlier in the project.
