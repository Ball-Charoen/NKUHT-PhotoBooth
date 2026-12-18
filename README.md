# NKUHT Photo Booth

A one-page photo booth for iPad Safari in the NKUHT house style. It works with an external USB camera, such as a Sony ZV-E10 in USB Streaming mode, or with the iPad's own camera.

**Open it:** https://ball-charoen.github.io/NKUHT-PhotoBooth/

## How guests use it

1. **Choose a frame:** Pearl Film Strip or Forest & Gold.
2. **Take the photos:** tap the shutter, a 3-second countdown runs, then the photo appears. Tap **Retake** or **Use this photo**. Repeat for all three photos.
3. **Save:** tap **Save to Photos** and choose "Save Image" to put the PNG in Photos. **Download PNG** saves it to Files instead.

All camera options are under **Settings** at the top right: camera choice, restart, mirror preview, full screen and the diagnostics log.

## Privacy

Photos stay in the browser's memory and are never uploaded or stored online. The page loads only its own files: no fonts, analytics or other outside services. Only two things are remembered on the iPad: the camera choice and the mirror setting.

## Files

- `index.html`: the whole app (HTML, CSS and plain JavaScript).
- `frames/`: the two strip frames (2250×4000 PNG) and their preview thumbnails. Each solid black box in a frame becomes a photo spot, filled from top to bottom.
- `assets/`: the gold crest and the home-screen icon.

To add a frame, put a PNG with black photo boxes in `frames/` and add it to the `FRAMES` list near the top of the script in `index.html`.
