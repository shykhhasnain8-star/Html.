# HTML to APK Converter

This project contains an Android WebView wrapper and a browser-based build controller. The controller uploads a selected HTML file (or ZIP website folder), app name, package ID, and optional PNG icon to your own GitHub repository, then starts the included GitHub Actions workflow. GitHub builds a debug APK artifact.

## Phone-friendly setup
1. Create a **public or private** GitHub repository.
2. Extract this ZIP and upload **the contents of this folder** to the repository root. Do not upload the outer folder itself. Make sure `.github/workflows/build-apk.yml` is present in the repository.
3. In GitHub, open **Settings → Actions → General** and ensure Actions are allowed.
4. Create a fine-grained personal access token for this repository only. Grant **Contents: Read and write** and **Actions: Read and write**. Do not share the token with anyone.
5. Open `builder/index.html` in a browser (or host the `builder` folder as a static page). Enter the repository owner/name and token, choose an `.html` file or a `.zip` containing `index.html`, set the app name and package ID, optionally choose a PNG icon, then start the build.
6. Open the repository's **Actions** tab. When the workflow succeeds, download the `converted-apk` artifact and extract the APK.

## Important limits
- Supports standalone HTML files and ZIP website projects with an `index.html` entry point. A ZIP may include CSS, JS, fonts, and images.
- A plain HTML file cannot include separate CSS/images that were never provided; upload a ZIP for multi-file websites.
- Build requires internet access and GitHub Actions. The build artifact is a **debug APK for testing**, not a Play Store-ready signed release.
- GitHub token is entered into the controller page and is not saved by the page. Use a repository-scoped token and revoke it after use if desired. Never put the token in a public repo or share it in chat.
- Keep uploads under 20 MB for this controller.
