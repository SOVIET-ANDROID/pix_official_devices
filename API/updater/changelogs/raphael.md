# Leica Camera: overhaul electric bugalo

## 📷 Photos

- Photos finish in the background, so the next one is ready sooner
- Cleaner 1x photos: 7 merged frames instead of 5, plus our own noise cleaning on the DSP (about 37 % less fine grain)
- More natural look: less oversharpening at 1x in good light
- Purple fringe removal
- Photo info (ISO, shutter speed, aperture) is saved again

## 🔍 Zoom

- 2x and above use the real tele camera in good light, and Pro mode stays on it too
- Sharper zoom: 8 merged frames at every step above 1x, with softer edges
- Tele: no more magenta tint in dark areas
- 0.6x really uses the ultra-wide camera in Photo mode

## 🌗 HDR

- New HDR for the rear cameras with our own trained model: more shadow detail, less grain in dark areas
- Works at 0.6x, 1x, 2x and 3.2x, also with a lamp in view

## 🌙 Night

- Own night merging at 1x for dark scenes: much less grain at about the same detail
- Lamps burn out less

## 🤳 Selfies and people

- 20 MP front camera photos in good light
- Super portrait: cleaner selfies in dim light, works by itself
- Portrait: 12 MP instead of 8 MP, shutter free after about 0.6 s instead of 1.6 s
- Face unblur: faster shutter when a face moves (rear cameras, Photo mode, switch in settings)
- Face detection for focus and exposure, with our own open source face finder
- Body slimming with separate sliders (one person; the app tells you when there are more)
- New options: face correction for group photos, eye sparkle for selfies
- Hint to switch to 0.6x when a group does not fit

## 🎥 Video

- Stabilisation at 4K 30, 4K 60 and 1080p 60 (4K 30: about 66 % less shake in our tests; the picture gets slightly narrower)
- 960 fps slow motion fixed: no more freezing after 2 s, no blue picture
- Lamp flicker is removed from slow motion at 480 fps and up

## 📄 Documents and AI

- Text detection works
- Documents and ID card scans save correctly
- AI watermark no longer closes the camera

## 🔧 Fixes

- Smoother zoom viewfinder (about 30 fps) with much less delay
- Zoom, modes and thumbnail respond sooner after a photo
- Fast taps on the shutter are not lost
- 0.6x no longer resets the camera or loses photos
- No more nearly black photos when going from 0.6x to 2x in the dark
- raphaelin: front camera no longer crashes
- No more crash when another app asks the camera for video
- Fixed a phone restart after a camera error
- Removed the Fastshot option, which crashed the app
