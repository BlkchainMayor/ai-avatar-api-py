# ai-avatar-api-py (Python API client)

Is that avatar generated?

Many fake accounts use AI-generated faces. Check an avatar with the detector.

This is the Python API client version of that page. It shows the ai and deepfake detector widget from FaceSeek, so visitors can try the check without leaving.

No GPU, no install: try the hosted Space at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

## Get it running

1. `pip install -e .`
2. Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from ai_avatar_api_py.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

## The snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Notes

A thin `requests` client for a face-search or OSINT API: rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. I do not hard-code endpoints or response fields; set them from the provider's API docs.

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

---
A working starting point rather than a finished product. MIT licensed.
