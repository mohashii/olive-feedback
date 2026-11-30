## Privacy Policy

**Last updated: 2026-11-29**

Olive is a Markdown editor developed by Mohashi. This policy covers every edition of Olive: the apps for macOS, iOS and Windows, and the extension for Visual Studio Code.

### Summary

**Olive does not collect any data.** There are no accounts, no analytics, and no crash reporting. Your notes stay on your device and in the folder you choose. A copy of the macOS app downloaded directly from GitHub checks for its own updates; nothing else goes online unless you ask for it.

### What Olive stores

- **Your notes** are plain `.md` files in a folder you pick. Olive never moves them anywhere you did not choose.
- **Local application data** — unsaved drafts, the file recovery history, a copy of the text of the notes Olive has read (so that search, offline reading and opening notes that are not downloaded to the device work without reading every file again), your theme, and your window and sidebar preferences — is stored on your device only, in the app's own storage. Copies of notes in a folder you have not opened for 90 days are deleted automatically. Deleting the app deletes all of it.
- If you keep your folder in iCloud Drive, Google Drive, or another file-syncing service, that service syncs the files as it would for any other folder on your device. Olive is not involved in that transfer, and the service's own privacy policy applies.

### Network access

Olive contacts a server on its own in one case only: a copy of the macOS app that was downloaded directly from GitHub checks whether a newer version of Olive has been released. Every other request below happens only when you start it.

- **Checking for updates (macOS app downloaded from GitHub only)** — a copy of the macOS app that was downloaded directly from GitHub, rather than installed from the App Store, checks GitHub for a newer version shortly after it starts and once a day while it stays open. The request carries no information about you or your notes; GitHub sees it and your IP address, as it would for any download. If a newer version is available, Olive downloads and installs it quietly, and the new version is used the next time you open Olive — it never interrupts you to ask. You can also check at any time with **Olive ▸ Check for Updates…**. No other edition makes this request: a copy installed from the App Store, on macOS or iOS, is updated by the App Store, the Visual Studio Code extension is updated by Visual Studio Code, and the Windows app does not check for updates.
- **Import from Notion (macOS and Windows apps)** — when you paste a Notion API token and start an import, Olive contacts Notion's API and the attachment URLs it returns, in order to download your pages. The token is used for that import and is not sent anywhere else.
- **Images and links you put in your notes** — if a note references an image on the web (an `https://` URL), your device fetches that image to display it, exactly as a web browser would, and again when you copy it with **Copy image**. The image's host sees that request. Images stored in your folder never leave it.
- **Pictures in content you paste** — when you paste content copied from a web page or from another app, and that content includes pictures hosted on the web, Olive downloads those pictures once and saves them in the `assets/` folder beside the note, so that they keep working offline and are not fetched again each time the note is opened. Each picture's host sees that request, as it would from a web browser; Olive sends no cookies and no referring page with it. A picture that cannot be downloaded stays in the note as a link to the web, and is then fetched for display as described above.
- **The PDF engine (Visual Studio Code extension only)** — if Olive cannot find a Chromium-based browser on your computer for PDF export, it offers to download a print-only engine. It is downloaded only if you accept that prompt, or if you run **Olive: Update PDF engine**.

### What Olive never does

- No analytics, telemetry, usage statistics, or advertising identifiers.
- No crash reporting.
- No account, sign-up, or login for Olive itself.
- Your notes are never sent to Mohashi or to any third party.

The macOS, iOS and Windows apps keep a diagnostic log on your device. It records file operations and errors, including file and folder names, but not the contents of your notes. The log is never sent anywhere; it leaves your device only if you choose to share it, for example when you report a problem.

### Children

Olive is not directed at children and collects no personal information from anyone, including children.

### Changes to this policy

If this policy changes, the updated version will be posted at this URL with a new "Last updated" date.

### Contact

Questions and reports: https://github.com/mohashii/olive-feedback/issues
