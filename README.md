# Formation

Plan dance formations, line them up against a video on a timeline, and export the result.

- Drag dancers on the stage, add formations, set how long each one lasts on the timeline.
- Upload a video (it never leaves your device) and match the formations to it.
- Export a single video (your video on top, the formations below), PNG diagrams, or the project as JSON.

The interface is available in English and Japanese (日本語). It follows the browser's language at first; use the button next to the logo to switch.

Everything runs in the browser. Projects are saved in this browser (localStorage); use **Export JSON** to back them up or move them to another device. Videos are not stored, so re-attach the video when you reopen a project.

## Publish on GitHub Pages

1. Create a repository and upload `index.html` (and this README) to the `main` branch.
2. Open **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. After a minute the app is live at `https://<your-name>.github.io/<repository-name>/`.

Free GitHub Pages needs a public repository.