MY WINS — UPDATE-AWARE PACKAGE

Upload ALL files in this folder to the ROOT of the existing GitHub repository, replacing the existing files. Keep the icons at the repository root.

New file: version.json. The app checks this file periodically and displays an “Update now” prompt when a newer app version is published. The service worker cache has also been updated and page navigation prefers the latest published page, with offline fallback.

Existing localStorage key remains my-wins-v2; this update does not intentionally clear habit records.
