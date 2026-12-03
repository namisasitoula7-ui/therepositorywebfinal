# Arisuu — Bloxburg Portfolio

This is the GitHub-ready version of the Arisuu Bloxburg portfolio.

## What's included

- `index.html` — the complete website.
- All 12 portfolio photos are embedded directly inside `index.html` as image data. There is no separate `assets` folder to upload.
- The Google Forms responder link is already connected and displayed inside the commission section.
- The site includes the earthy colour palette, gallery/lightbox, mobile navigation, cozy cursor, bubble-pop click sounds, commission section, payment choices, and owner link to Google Forms.

## Publish with GitHub Pages

1. Download and extract the ZIP.
2. Open the extracted `Arisuu-GitHub-Ready` folder.
3. Open your GitHub repository.
4. Choose **Add file → Upload files**.
5. Upload **`index.html` and `README.md` together into the repository root**. Do not upload the enclosing folder as a nested folder.
6. Commit the changes.
7. In the repository, open **Settings → Pages**.
8. Under **Build and deployment**, choose **Deploy from a branch**, select your main branch and `/ (root)`, then save.
9. When GitHub Pages finishes publishing, open the URL shown in Settings → Pages.

## Preview before publishing

Open `index.html` with VS Code Live Server. The images are embedded, so they should display without any additional image files.

## Google Forms and private responses

The commission section uses the Google Forms responder URL already provided for Arisuu. Form responses are stored in the Google account that owns the form. To read them, sign into that Google account and open Google Forms → Arisuu's form → **Responses** (or open its linked response spreadsheet).

The website uses the public responder link only. It does not expose the private form editor link or response spreadsheet link. Keep those private.

After publishing, submit one test request and confirm it appears in the form's **Responses** tab. Check the form owner's email notification if the Apps Script notification trigger was enabled during setup.

**You do not need to run the Apps Script setup again, add a separate config file, or upload an `assets` folder.**
