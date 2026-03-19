# Apocalypz Survival Hub

A fully offline-capable survival assistant and map viewer designed to run entirely on GitHub Pages.

## Features
- **Map Viewer:** Uses Google Maps API. Caches tiles as you browse for offline use.
- **Survival AI:** Uses Gemini API when online, falls back to a local rule-based system when offline.
- **Tools & Guides:** Built-in, offline-ready survival manuals.
- **Offline Resources:** Manage local storage and view cached modules.
- **PWA Ready:** Installable as a standalone app on mobile and desktop.

## GitHub Pages Deployment

This app is built with Vite and React, and uses `vite-plugin-pwa` to generate a Service Worker for offline capabilities. I have fully automated the deployment process using **GitHub Actions**.

### How to Deploy

1. **Push to GitHub:** Push this code to a repository on GitHub (make sure your default branch is `main`).
2. **Enable GitHub Actions for Pages:**
   - Go to your repository on GitHub.
   - Click **Settings** > **Pages** (on the left sidebar).
   - Under "Build and deployment", change the **Source** dropdown to **GitHub Actions**.
3. **Wait for Deployment:**
   - GitHub will automatically detect the `.github/workflows/deploy.yml` file and start building your app.
   - You can watch the progress in the **Actions** tab of your repository.
   - Once it finishes, your site will be live!

*Note: The app is configured with `base: './'` in `vite.config.ts`, meaning it will automatically work regardless of whether it's hosted at a custom domain or a `github.io/repo-name` sub-path.*

### Note on Offline Functionality
The Service Worker (`sw.js`) is automatically generated during the build process. Once a user visits the site for the first time, the Service Worker will cache all necessary HTML, CSS, JS, and image assets. Subsequent visits will load from the cache, allowing the app to function without an internet connection.
