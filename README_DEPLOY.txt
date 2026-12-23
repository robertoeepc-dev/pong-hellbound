PONG: HELLBOUND — RENDER DEPLOY PACKAGE

This package is prepared for Render Web Services. The game page and Socket.IO server
are served from the same public URL, so no separate client/server URLs are needed.

PUBLISH
1. Create a GitHub repository named pong-hellbound-online.
2. Upload every file in this folder to the repository root.
3. In Render, choose New + -> Blueprint and connect that GitHub repository.
4. Render detects render.yaml. Confirm creation of the Web Service.
5. When deployment finishes, open the *.onrender.com URL Render provides.

The /health endpoint should return JSON with ok:true.

IMPORTANT LIMITATIONS
- The free Render service may sleep when idle and can take a short time to wake.
- This starter uses data.json on the service filesystem. On a free instance, local
  filesystem data is not durable across all restarts/redeploys, so leaderboard/ELO
  may reset. Durable ranked progress needs a persistent disk or external database.
- The public service URL is assigned by Render during deployment. This package cannot
  create the hosting account, authorize GitHub, accept terms, or publish without the
  account owner's login/approval.
