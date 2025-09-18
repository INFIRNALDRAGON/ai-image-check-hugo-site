# ai-image-check-hugo-site

## Use it when

You run a site for anyone who wants to check an image and want a face search or detector right on the page: Drop an image into the detector and get a quick read.

## Do not use it when

- you want to find out who a stranger is
- you will search with photos you have no right to use
- a wrong match could hurt someone and nobody will check it

## What is inside

Two shortcodes, `facesearch` and `aidetector`, read the referral code from `params.faceseekRef` in `hugo.toml`. A tiny base layout and two content pages show them in use.

## Quick start

- Install Hugo (extended not required).
- Set `faceseekRef` in `hugo.toml`.
- `hugo server`

```bash
hugo server
```

## Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Also worth a look

Related hosted service: https://faceecho.com

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

MIT licensed. Written for a real page, kept deliberately small.
