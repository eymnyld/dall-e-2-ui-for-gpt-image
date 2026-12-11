# Architecture

## Components

`dall-e-2-nostalgia.html` is a self-contained frontend: styles, interface, sample art, browser-side canvas controls, gallery/history state, and the PNG export path live in one file. With the local bridge enabled, the server injects a `data-live-imagegen` flag into the response so the page can call its same-origin endpoints.

`nostalgia_backend.py` is a Python standard-library HTTP server bound to `127.0.0.1`. It serves the page and local PNGs, validates browser requests, tracks asynchronous image jobs in memory, and invokes the official `codex` CLI. Pillow, NumPy, and SciPy are declared in the script's PEP 723 metadata and resolved by `uv`.

## Image request path

1. The browser sends JSON to `POST /api/image` with a random job ID, operation, prompt, and base64 PNG inputs.
2. The server validates the host and origin, image dimensions, operation, and request size, then starts one background job.
3. The job checks `codex login status` and invokes one native ImageGen request in a temporary directory. The Codex CLI retains its own sign-in state; the bridge removes API-key environment fallbacks from the child process.
4. The generated PNG is saved in the configured data directory. The browser polls `GET /api/jobs/<id>` and displays results served by `GET /images/<id>.png`.

Supported operations are `generate`, `variation`, `expand`, and `erase`. Generation and variations can produce up to four results. Expand and erase return one result.

## Editing behavior

The editor stores brush strokes as coordinates relative to the source image and sends a PNG alpha mask with erase requests. The backend creates a visual checkerboard guide from that mask, supplies the original and guide as references to ImageGen, then composites the generated result only under the requested mask. Outpaint sends the original image and a square placement guide; the server composites newly generated areas while retaining existing visible pixels.

The frontend stores gallery metadata and recent history in browser `localStorage`. Image files are kept on disk, not in that metadata. By default, the backend stores images beside the script in `.nostalgia-data/`; use `--data-dir` to select another location.

## Local-only boundary

The server binds to loopback and checks the `Host` and `Origin` headers. It is intended for one local browser, not for deployment behind a public reverse proxy. Do not expose the process to a network or treat its in-memory job map as a multi-user/session system.
