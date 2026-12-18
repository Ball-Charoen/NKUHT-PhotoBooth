# NKUHT Photo Booth

A one-page photo booth for iPad Safari in the NKUHT house style. It works with an external USB camera, such as a Sony ZV-E10 in USB Streaming mode, or with the iPad's own camera.

**Open it:** https://ball-charoen.github.io/NKUHT-PhotoBooth/

## How guests use it

1. **Choose a frame:** Pearl Film Strip or Forest & Gold.
2. **Take the photos:** tap the shutter, a 3-second countdown runs, then the photo appears. Tap **Retake** or **Use this photo**. Repeat for all three photos.
3. **Share or save:** tap one of the share buttons (Facebook post or story, X, Threads, Instagram post or story). Each one opens the iPad share menu with the strip attached, and the page says which app and option to tap there. **Download PNG** saves the full-quality PNG.

All camera options are under **Settings** at the top right: camera choice, restart, mirror, full screen and the diagnostics log. With **Mirror the camera** on, the finished photos are mirrored too, so they match the preview.

### About sharing

- A web page cannot drop a photo straight into an app's post or story screen. The buttons use the iPad share menu, and the guest picks the app there.
- The shared copy is a high-quality JPEG (smaller than the PNG, which X and Instagram handle better). Download PNG gives the full PNG.
- Posts go from the accounts signed in to those apps on the booth iPad.

## Privacy

Photos stay in the browser's memory, and the booth itself never uploads them. A strip leaves the iPad only when a guest shares it. The page loads only its own files: no fonts, analytics or other outside services, and the app logos are drawn in the page. Only two things are remembered on the iPad: the camera choice and the mirror setting.

## Files

- `index.html`: the whole app (HTML, CSS and plain JavaScript).
- `frames/`: the two strip frames (2250×4000 PNG) and their preview thumbnails. Each solid black box in a frame becomes a photo spot, filled from top to bottom.
- `assets/`: the gold crest and the home-screen icon.

To add a frame, put a PNG with black photo boxes in `frames/` and add it to the `FRAMES` list near the top of the script in `index.html`.
