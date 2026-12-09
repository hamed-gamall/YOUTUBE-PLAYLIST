Vercel deployment
==================

Deploy the contents of this folder to the existing Vercel project.

The website uses:
- /api/playlist on Vercel for playlist metadata.
- The browser for the existing playlist sorting, searching, video links,
  and Excel export features.

Video/audio downloading and quality detection have been completely removed.
No local helper or media-downloader service is required.

Configure YOUTUBE_API_KEY in Vercel Project Settings > Environment Variables.
