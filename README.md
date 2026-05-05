# hugo-secnews

**Hugo shortcodes** for security readers.

## What is it?

Readers asked for hands-on tools mentioned in our coverage. It embeds the face search widget.

## How do I use it?

1. Install Hugo (extended not required).
2. Set `faceseekRef` in `hugo.toml`.
3. `hugo server`

```bash
hugo server
```

## Where does my referral code go?

Wherever `YOURCODE` appears. The snippet is:

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

## How does it work in this stack?

Two shortcodes, `facesearch` and `aidetector`, read the referral code from `params.faceseekRef` in `hugo.toml`. A tiny base layout and two content pages show them in use.

## Anything that can go wrong?

- Hugo escapes some content in Markdown; keep the shortcodes on their own lines.
- If you use a theme, copy the two shortcode files into the theme's `layouts/shortcodes/`.

## Is it okay to run searches on anyone?

No. Use responsibly and read the terms. Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

## Is there more?

No GPU, no install: try the hosted Space at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

## License

MIT
