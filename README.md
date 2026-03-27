# UX Discovery Tool — Web App

A standalone web app version of the UX Discovery Tool. No install required — just open `index.html` in any browser.

## Running locally

Just double-click `index.html` — it opens directly in your browser. No server needed.

## What you need

1. **Anthropic API key** — from https://console.anthropic.com/settings/keys
2. **Figma personal access token** — from https://www.figma.com/settings → Personal access tokens → Generate new token

Both are entered in the top bar of the app each time you open it.

## Deploying to the web

### Vercel (easiest)
1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` inside this folder
3. Follow the prompts — it'll give you a public URL in ~60 seconds

### Netlify
1. Go to https://app.netlify.com
2. Drag this entire folder onto the deploy area
3. Done — live URL in seconds

### GitHub Pages
1. Push this folder to a GitHub repo
2. Go to Settings → Pages → Deploy from branch
3. Select main branch, root folder

## Making changes

Open `index.html` in VS Code (or any editor), edit, save, refresh the browser. That's it.

## Notes

- The Figma export uses the Figma REST API. If your plan doesn't support programmatic file creation, the app will fall back to downloading a structured text file you can paste into Figma manually.
- Your API keys are never stored — you'll need to re-enter them each session.
- All file uploads are processed locally in your browser — only the extracted text is sent to the Anthropic API.
