# ChatSweep

**Clean up your ChatGPT, effortlessly.**

A mobile-first Progressive Web App preview for finding, filtering, sorting and selecting conversations.

## Important: current status

This is a **demo using sample conversations only**. It is not connected to a ChatGPT account and does not delete real ChatGPT conversations. OpenAI does not currently provide a public API for listing and deleting a user's ChatGPT conversation history. Do not enter ChatGPT passwords, session cookies or other account secrets into this app.

## Run locally

Open `index.html` in a browser, or serve this folder with any static web server. For install/offline features, host it over HTTPS.

## Deploy with GitHub Pages

In the repository, open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then Save. The site will be published at the GitHub Pages URL shown there.

## Included

- Responsive mobile-first layout
- Search, date filters and sorting
- Select one or all sample conversations
- Demo-only removal with confirmation
- Dark/light theme
- PWA manifest and service worker

## Next milestone

Investigate a permitted, secure integration path before implementing any real account access or deletion. Never collect passwords or session tokens.
