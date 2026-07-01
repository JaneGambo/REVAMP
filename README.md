# Amani Fish Support Widget — Deployment Guide

## What changed from your original file
Your original `amani-fish-support.html` called `api.anthropic.com` directly
from the browser. That only works inside Claude's own tools — on a real
website it fails (no API key, and blocked by CORS) and would expose your
key if you added one. This version calls `/api/chat` on your own server
instead, which holds the key privately.

## Files
- `index.html` — your support widget (same design, fixed backend call)
- `api/chat.js` — a small serverless function that securely calls Anthropic

## Deploy in ~10 minutes (using Vercel, free tier)

1. **Push these files to your GitHub repo** (replace your existing
   `amani-fish-support.html` with this `index.html`, keep the `api/chat.js`
   file inside an `api` folder).

2. **Get an Anthropic API key** (if you don't have one):
   Go to https://console.anthropic.com → API Keys → Create Key.

3. **Deploy on Vercel:**
   - Go to https://vercel.com and sign up/log in with GitHub
   - Click "Add New Project" → select your `amani-fish-support` repo
   - Before deploying, add an Environment Variable:
     - Name: `ANTHROPIC_API_KEY`
     - Value: (paste your key)
   - Click Deploy

4. **You'll get a live URL** like `https://amani-fish-support.vercel.app`
   - Your chat widget is now live at that URL
   - Test it — send a message, try adding something to cart

## Embedding into your Wix site
Once deployed and working:
- **Option A (recommended for a widget like this):** In Wix Editor, add a
  Custom Element / HTML iframe embed (`Add (+) > Embed > Embed a Site`),
  paste your Vercel URL. Resize the box to fit nicely on your Contact/Support page.
- **Option B:** Add a "Chat with us" button in Wix that links to your Vercel
  URL and opens in a new tab.

## Notes
- Every message costs a small amount via the Anthropic API (pay-as-you-go).
  Keep an eye on usage in the Anthropic console.
- If you ever need to change the AI's behavior (menu items, prices, tone),
  edit the `SYSTEM_PROMPT` in `index.html`.
- `history` (the conversation) is only stored in the visitor's browser tab —
  it resets if they refresh the page. That's normal for a widget like this.
