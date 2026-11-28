# NOTEVIA

NOTEVIA is a tablet-first Android notebook project built with HTML, CSS, JavaScript and Capacitor.

## Current working modules
- Notes: create, edit, delete, duplicate, search, subject filtering, tags, page colour, autosave and text export.
- Drawing Studio: pen, ballpoint, fountain-style, pencil, highlighter, whole-stroke eraser, pixel eraser, undo/redo, clear, shape tools (line, rectangle, circle, triangle, arrow, star, heart), basic straight-line auto recognition, stylus-only input, PNG export and local save.
- Planner: task checklist and simple habit toggles.
- PDF Studio: import and preview a local PDF using the device PDF viewer; print/save through the viewer.
- Creative Studio: local image sticker shelf and idea cards for mind-map brainstorming.
- Settings: JSON backup and restore.

## Important scope notes
This is a functional local-first foundation, not the complete originally specified product. PDF annotation/merging/reordering, advanced shape recognition and transform/lasso editing, multi-page notebook layouts, rich sticker editing, cloud sync, authentication, friends/chat and live Draw Battle are not implemented yet. Online/social features require a secure backend. Do not describe these as finished.

## Build Android APK
GitHub Actions workflow: `.github/workflows/build-apk.yml`.
The workflow creates the Capacitor Android project, syncs the web app and builds a debug APK. Download the `NOTEVIA-APK` artifact from a successful Actions run.

## Local development
- Node.js 20
- Java 17
- `npm install`
- `npx cap add android` (only once, if `android/` does not exist)
- `npx cap sync android`
- `cd android && ./gradlew assembleDebug`


## Version 3 drawing improvements
- Expanded shape palette: oval, square, diamond, pentagon, hexagon, curved, dashed, dotted, zigzag, speech bubble, cloud, crescent, lightning, cross, bracket, and flowchart symbols.
- Select/move, duplicate, rotate, and delete selected strokes or shapes.
- This remains an offline-first starter; cloud sync, social accounts, full PDF annotation/reordering, and the full confirmed Auto Shape recognition system are not yet implemented.
