# DEYB – Vercel deployment

## Files
- `index.html`: the updated DEYB interface.
- `api/playlist.js`: Vercel serverless function that securely uses the default YouTube API key.

## Required Vercel setup
1. Upload `index.html` to the repository root.
2. Upload the `api` folder so the final path is exactly `api/playlist.js`.
3. In Vercel, open **Project → Settings → Environment Variables**.
4. Add `YOUTUBE_API_KEY` and paste your YouTube Data API v3 key as its value. Enable it for Production (and Preview if needed).
5. Redeploy the project after saving the environment variable.
6. Open `https://YOUR-DOMAIN.vercel.app/api/playlist?urlOrId=PLAYLIST_ID`. It should return JSON.

Do not put the default API key inside `index.html` or commit it to GitHub. The server function reads it from Vercel's environment.

If `/api/playlist` still shows a Vercel 404 page, confirm that the file is named exactly `api/playlist.js`, that the `api` folder is at the repository root, and that the Vercel project's Root Directory points to that repository root.
