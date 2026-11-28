# NOTEVIA Android project starter

This is a buildable Capacitor 6 project intended for Android APK builds through GitHub Actions.

## Included and working in this starter
- Responsive tablet-oriented NOTEVIA interface with champagne/ivory/charcoal styling.
- Create, edit, delete and automatically save text notes using device-local storage.
- Drawing canvas with pen, pencil-style stroke, translucent highlighter, pixel eraser, color and size controls, undo/redo, clear, and optional stylus-only input.
- Simple daily task list with local persistence.
- GitHub Actions workflow to build a debug APK.

## Not yet implemented
PDF import/annotation/export, advanced shape recognition and editing, lasso, full notebook/folder system, stickers, full planner/habit tracking, audio, password protection, cloud backup, user accounts, chat, friends and Draw Battle are not implemented in this starter. Online/social features require a backend. Do not describe this starter as the complete NOTEVIA app.

## Build
GitHub Actions runs `npm install`, `npx cap add android`, `npx cap sync android`, and `./gradlew assembleDebug`.
