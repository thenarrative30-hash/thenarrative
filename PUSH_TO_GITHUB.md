# Upload The Narrative website to GitHub

This folder contains the full extracted static site. No npm install or build process is required.

## Recommended: GitHub Desktop
1. In GitHub Desktop, choose **File → Clone repository**, selecting `thenarrative30-hash/thenarrative`.
2. Copy everything **inside this extracted folder** into the cloned `thenarrative` folder (replace README.md and .gitignore). Do not copy the outer ZIP.
3. In GitHub Desktop, review all changed files, commit as `Upload complete The Narrative website`, then click **Push origin**.

## Command line (macOS/Linux/Git Bash)
From the **parent folder** containing the extracted `The_Narrative_GitHub_Ready` directory:

```bash
git clone https://github.com/thenarrative30-hash/thenarrative.git
cp -R The_Narrative_GitHub_Ready/. thenarrative/
cd thenarrative
git add -A
git commit -m "Upload complete The Narrative website"
git push origin main
```

## GitHub Pages
Open repository **Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save**.

Google Drive video embeds require `Anyone with the link → Viewer` permissions as documented in `README.md`.
