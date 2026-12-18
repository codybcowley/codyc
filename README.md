# Basketball and résumé site

This folder contains a small static website for the assignment. The résumé page is `index.html`; the from-scratch page is `basketball.html`, with its own stylesheet `basketball.css` and local logo image at `assets/nba-logo.svg`. The kid-friendly number guessing app is `number-game.html`; its HTML, CSS, and JavaScript are all in that one file.

## Make it yours

1. Open `index.html` in a text editor (Visual Studio Code is a good choice).
2. Search for square-bracketed text such as `[School name]` and replace it with true details. Remove sections that do not apply. Do not leave sample claims that are not yours.
3. In `basketball.html`, you can change the introductory paragraph and the list to your own thoughts. Keep `basketball.css` in the same folder and keep the `assets` folder beside the HTML files.
4. To preview, open `index.html` in a browser. You can also use VS Code's Live Server extension. Third-party video and Tableau embeds need an internet connection and may be blocked by some school networks.
   The number game runs in the browser without extra files.

## Publish with GitHub Pages

1. Sign in to GitHub and create a new **public** repository, for example `my-student-site`.
2. Upload the complete contents of this folder to the repository's top level. Upload the `assets` folder too; do not upload only the HTML files.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**. Choose the `main` branch and `/ (root)`, then select **Save**.
5. Wait for GitHub Pages to publish. Its URL appears in **Settings → Pages**, usually `https://YOUR-USERNAME.github.io/my-student-site/`.
6. Open that URL, click the navigation links, and check the YouTube and Tableau embeds. The game page URL ends in `/number-game.html`. If you changed filenames, update the matching links in the HTML first.

The page uses a Bootstrap stylesheet CDN only on the professional résumé page. `basketball.html` does not load Bootstrap and uses the original `basketball.css` file.
