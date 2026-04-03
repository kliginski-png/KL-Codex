# Local Preview Instructions

If `http://localhost:8000/preview.html` did not work, use one of these options.

## Option 1 (Recommended): open file directly

Open this file directly in your browser:

- `preview.html`
- Absolute path: `/workspace/KL-Codex/preview.html`

Most browsers support opening local HTML files without a server.

## Option 2: run a local server bound to loopback

```bash
cd /workspace/KL-Codex
python -m http.server 8000 --bind 127.0.0.1
```

Then open:

- `http://127.0.0.1:8000/preview.html`

## Option 3: if localhost is blocked, bind all interfaces

```bash
cd /workspace/KL-Codex
python -m http.server 8000 --bind 0.0.0.0
```

Then open:

- `http://<your-machine-ip>:8000/preview.html`

You can find your machine IP with:

```bash
hostname -I
```
