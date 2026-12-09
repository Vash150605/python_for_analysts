# Publish Python for Data Analysts on GitHub Pages (Windows)

Use the **student edition**, not the instructor/source edition. Answers are already included at the end of each PDF by design. A public repository and its Pages site are visible to anyone. Review the content and your distribution rights before publishing. No license has been selected on your behalf.

## 1. Extract and open the student folder

Install Git for Windows if needed (https://git-scm.com/downloads/win), then in VS Code choose File > Open Folder and select the extracted `python_for_analysts` directory. The terminal must be inside the folder that directly contains `index.html`, `questions`, `data`, and `.nojekyll`. Run in PowerShell:

```powershell
Get-Location
Get-ChildItem -Force
Test-Path index.html
Test-Path .nojekyll
```

The last two commands should show `True`.

## 2. Create an empty repository

Open https://github.com/new, sign in, name the repository `python-for-analysts`, select Public, and leave README, .gitignore and license initialization disabled (these local files are already provided, except a license). Create the repository. If you have an existing repository, use a new name or clone it and merge your changes rather than overwriting its history.

## 3. Commit and push

From the extracted student folder in the VS Code terminal:

```powershell
git --version
git init -b main
git add .
git status
git commit -m "Release Python for Data Analysts v1.0"
git remote add origin https://github.com/YOUR-USERNAME/python-for-analysts.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. If Git asks for identity, run `git config user.name "Your Name"` and `git config user.email "YOUR-EMAIL"` in this repository, then retry the commit. Authenticate through Git Credential Manager or GitHub CLI; do not use an account password as a Git HTTPS credential or place tokens in the repository. If `origin` already exists, inspect `git remote -v` before making changes. Do not force-push to resolve a conflict.

## 4. Enable GitHub Pages

Open the new repository, select **Settings > Pages**, then under Build and deployment choose **Deploy from a branch**. Select branch **main**, folder **/(root)** and **Save**. The included empty `.nojekyll` file bypasses Jekyll for this static site. Use the repository's **Actions** tab to check deployment status, then **Settings > Pages > Visit site** once deployment succeeds. The expected project site address is:

`https://YOUR-USERNAME.github.io/python-for-analysts/`

Check the actual address in Settings > Pages. Verify that chapter links, PDF links and data links open, search and theme work, and progress persists across reload. Progress is browser-specific and not synced between offline and hosted copies.

## 5. Share the materials

Students can open the Pages URL or use the repository's Code > Download ZIP option. They should extract the ZIP before opening the notes offline. A ZIP download of the repo does not require Git. If desired, create a GitHub Release tagged `v1.0.0` and attach the student ZIP manually. Keep the instructor source locally or in a separate private repository.

## 6. Publish future changes

```powershell
git status
git add .
git commit -m "Update study kit"
git push origin main
```

Changes to the publishing branch trigger the Pages deployment. Check Actions and Settings > Pages for any failures. Do not commit personal data, credentials, your Python virtual environment, or generated practice outputs. If you change PDFs, notes, or data, update the release manifest before distributing a new ZIP.

Official documentation:
- https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
