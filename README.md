# Academic Profile Website — K. Fadil

A responsive, one-page academic portfolio built with plain HTML, CSS, and JavaScript. It is designed for GitHub Pages and does not require a build tool.

## Files
- `index.html` — page content and profile details
- `style.css` — visual design and responsive layout
- `script.js` — mobile navigation and small interactions
- `assets/` — place your profile photo and other images here

## Before publishing: personalize these items
1. In `index.html`, replace `K. Fadil` with the preferred public name.
2. Replace the email address, Google Scholar, ORCID, and LinkedIn placeholders with your real details.
3. Add DOI/article URLs for each publication. Remove any publication you do not want to feature.
4. Verify the job title, university wording, degree dates, and all biographical details.
5. Add a portrait image at `assets/profile.jpg` if desired. To use it, replace the `.portrait-placeholder` block in `index.html` with:
   `<img class="profile-photo" src="assets/profile.jpg" alt="Portrait of K. Fadil">`
   Then add this to `style.css`:
   `.profile-photo{width:100%;height:310px;object-fit:cover;display:block}`
6. Update the page title and description in the `<head>` section.

## Publish with GitHub Pages
1. Sign in at https://github.com/ (create an account if needed).
2. Create a new **public** repository named exactly `YOUR-USERNAME.github.io`, replacing `YOUR-USERNAME` with your GitHub username.
3. On the repository page, choose **Add file → Upload files**.
4. Upload `index.html`, `style.css`, `script.js`, and the `assets` folder (or upload the ZIP contents after extracting them). Do not upload the ZIP as the only file.
5. Commit the files to the `main` branch.
6. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**. Select branch `main` and folder `/ (root)`, then click **Save**.
7. Wait a few minutes. Your site should appear at `https://YOUR-USERNAME.github.io/`.
8. To make changes later, edit the relevant file in the repository and commit the changes. GitHub Pages will redeploy automatically.

## Notes
- Keep the repository public for the straightforward free GitHub Pages setup.
- The first publication can take several minutes.
- Check the website on both desktop and mobile after deployment.
- Do not publish private contact details or unpublished/confidential research information.
