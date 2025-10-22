# environment-cons

This repository contains a static HTML site (single `index.html`) and a minimal scaffold to deploy to Cloudflare Pages / Workers Sites using Wrangler.

Quick steps

1. Install Wrangler (recommended via npm):

```bash
npm install -g wrangler
```

2. (Optional) Install the project's dev dependencies:

```bash
npm install
```

3. Local development with Pages (serves `public/`):

```bash
npm run start
```

4. Configure `wrangler.toml`:
- Open `wrangler.toml` and set `account_id` to your Cloudflare Account ID.

5. Login and deploy:

```bash
wrangler login
wrangler deploy
```

Notes
- This repo uses a simple "site" deployment (deploying the contents of `public/`). `public/index.html` is a copy of your original file.
- If you'd prefer Cloudflare Pages (with automatic builds from GitHub/Git), create a Pages project in your Cloudflare dashboard and connect the repository. Use `public/` as the build output directory.

Server-side AI proxy (recommended)

To avoid exposing API keys client-side, this scaffold includes a Pages Function at `functions/generate.js` that proxies requests to the Gemini API. Steps to configure:

1. Add your Gemini API key as a Pages secret (wrangler v4):

```bash
# Use wrangler to put the secret into your Pages environment (replace <your-key>):
npx wrangler secret put GEMINI_API_KEY
# Paste your API key when prompted.
```

2. Deploy or run locally. The function reads `GEMINI_API_KEY` from environment and will proxy `/generate` POST requests from the client.

3. Local dev works with `npm run start`. When running locally, Pages dev will provide the same functions routing and will read secrets you set with `wrangler secret put`.

