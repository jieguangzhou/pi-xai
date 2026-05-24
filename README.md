# pi-xai

Install with pi:

```bash
pi install npm:@jieguangzhou/pi-xai
```

Then sign in:

```text
/login
```

Choose **Use a subscription**, then choose **xAI Grok**.

`pi-xai` adds the `xai-grok` provider for Grok subscription OAuth.

## Models

Registered models:

- `xai-grok/grok-4.3`
- `xai-grok/grok-4.20-0309-reasoning`
- `xai-grok/grok-4.20-0309-non-reasoning`
- `xai-grok/grok-build-0.1`
- `xai-grok/grok-code-fast-1`

## Tools

Tools are disabled by default. Enable or disable them with:

```text
/xai
```

Available tools:

- `search_x_posts` — search public X.com/Twitter posts with Grok's server-side X search.
- `generate_xai_image` — generate one Grok Imagine image and save it as a local JPEG file.

The `/xai` menu also shows the Grok usage page:

```text
https://grok.com/?_s=usage
```
