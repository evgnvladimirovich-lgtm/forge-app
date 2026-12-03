# FORGE — PWA prototype

This is an early installable web-app prototype for Android browsers.

## Current implementation
- Chat-style activity entries.
- Drag-and-drop merge for matching entries; maximum multiplier ×2048.
- 10 coins per successful merge.
- Local IndexedDB persistence.
- Calendar task creation, completion and rewards.
- Product grid and basic PWA shell/offline cache.

## Important prototype limitations
This is a starting prototype, not yet the finished FORGE specification:
- Product creation/purchase dialogs and image upload still need implementation.
- Parent/child task drag-and-drop still needs implementation.
- Chat and shop wallpaper upload controls still need implementation.
- Message merge currently uses desktop drag/drop; touch drag interaction needs a dedicated mobile implementation.
- Task edit/delete controls are basic.
- PWA must be served from HTTPS to install and use service workers.
- Browser storage can still be manually cleared by the user or browser.

## Run / publish
Serve this folder from an HTTPS static host. For local development, use any local web server.
Open the HTTPS address in Android Chrome or Samsung Internet, then use the browser menu's install/add-to-home-screen option.
