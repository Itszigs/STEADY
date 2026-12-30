# STEADY — Motion Studio

Free, local-first video editor. No server, no account, no video uploads.

## Install
Enable GitHub Pages from main / root, then open the HTTPS Pages site in Safari and Add to Home Screen. The service worker caches all app assets.

## Workflow
Import a supported video, select scene stabilisation, subject tracking, or editing only. For subject tracking, tap a textured detail on the first frame and analyse. Use the timeline playhead to split or trim; select a clip to delete; undo and redo are available. Export uses the browser's MediaRecorder: MP4 when supported, otherwise WebM. Keep the app in the foreground during export.

## Limitations
Translation-only block matching, no rotation correction, no AI object recognition. Tracking can drift or fail on fast motion, occlusion, or low texture. Crop limits correction to the visible frame. Analysis supports source videos up to 3 minutes. Export is real-time, up to 1080 pixels on the longest side; audio uses Web Audio when enabled. Recording formats and codec support vary by browser. Offline cache stores app assets, not projects. Closing the page loses unsaved edits. Actual iPhone encoding needs device testing.
