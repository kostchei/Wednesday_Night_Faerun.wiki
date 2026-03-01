# Repository Structure & Deployment Explanation

You currently have two separate Git repositories for your project. This document explains the difference and why your recent changes to the Wiki repository didn't immediately update your live site.

## The Repositories

1.  **Main Repository (`Wednesday_Night_Faerun`)**
    *   **Path:** `d:\Code\Faerun5E\Wednesday_Night_Faerun`
    *   **Purpose:** This is the primary source for your project.
    *   **Deployment:** Your **GitHub Pages** site (`https://kostchei.github.io/Wednesday_Night_Faerun/`) is built and served directly from this repository (specifically the `main` or `master` branch).
    *   **Action Required:** Updates intended for the public website MUST be pushed here.

2.  **Wiki Repository (`Wednesday_Night_Faerun.wiki`)**
    *   **Path:** `d:\Code\Faerun5E\Wednesday_Night_Faerun.wiki`
    *   **Purpose:** This repository controls the **GitHub Wiki** tab on your repository page. GitHub treats the Wiki as a completely separate Git repository.
    *   **Deployment:** Changes pushed here update the *Wiki tab* on GitHub, but **DO NOT** automatically update the *GitHub Pages* site.
    *   **Current Situation:** You were editing files in this repository, which is why your site didn't update until we manually synced the files to the Main repository.

## Recommended Workflow

To avoid confusion and ensure your site is always up-to-date, I recommend the following:

### Option A: Edit in Main Repo (Recommended)
Treat the **Main Repository** as your source of truth.
1.  Open `d:\Code\Faerun5E\Wednesday_Night_Faerun` in your editor.
2.  Make your edits there.
3.  Commit and push using `git push origin main`.
4.  Your GitHub Pages site will update automatically.
*(Note: If you want the Wiki tab to match, you would need to manually copy changes to the Wiki repo, but usually for a Docsify site, people just use GitHub Pages).*

### Option B: Sync Process (If you prefer editing the Wiki)
If you prefer editing the Wiki repo, you must remember to copy your changes to the Main repo to update the site.
1.  Edit in `Wednesday_Night_Faerun.wiki`.
2.  Push to update the Wiki tab.
3.  **Manually copy** the changed files to `Wednesday_Night_Faerun`.
4.  Commit and push the Main repo to update the site.

## Files Created

I have added a `.gitignore` file to both repositories to prevent accidental commiting of system files (like `.DS_Store` or `Thumbs.db`) and build dependencies (`node_modules`).
