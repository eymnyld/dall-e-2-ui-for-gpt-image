# DALL-E 2 Nostalgia

An unofficial, local-first recreation of the DALL·E 2 Labs interface. It brings back the early Labs workflow—four-image generations, a history/gallery, image variations, and a canvas editor with outpainting and masked object removal—using the official Codex CLI's native ImageGen capability for new images.

**This project is not affiliated with or endorsed by OpenAI. It is not the DALL·E 2 service.** The interface is a nostalgia project; image requests are handled by the Codex CLI and the ImageGen access available to your signed-in account.

[Türkçe README](README.tr.md) · [Architecture](docs/ARCHITECTURE.md) · [Privacy](docs/PRIVACY.md) · [Security](SECURITY.md) · [MIT License](LICENSE)

## Features

- Responsive, single-file HTML interface with sample artwork embedded in the page.
- Four independent square generations, image variations, and a recent-generation history.
- Canvas editing with a movable 1024 × 1024 generation frame for outpainting.
- Brush-mask object removal, optional replacement prompt, adjustable brush size, Undo/Redo buttons, and keyboard shortcuts.
- PNG exports and an optional DALL·E 2 Nostalgia watermark.
- A small Python bridge that serves the interface and invokes the installed Codex CLI. The bridge listens on `127.0.0.1` only.

## Requirements

- macOS or Linux (Windows may work with a compatible Python, `uv`, and Codex CLI setup, but is not currently documented).
- [uv](https://docs.astral.sh/uv/) to run the backend and install the image-processing dependencies declared in its script metadata.
- The [Codex CLI](https://developers.openai.com/codex/cli/) installed and available as `codex` on `PATH`.
- A Codex sign-in with ChatGPT and access to the native ImageGen tool. Run `codex login` and confirm with `codex login status` before starting.

No separate API key is required by this app. Do not add Codex credentials, API keys, or generated private images to the repository.

## Run locally

From a clone of this repository:

```sh
uv run --script nostalgia_backend.py --port 8150
```

Open <http://127.0.0.1:8150/>. Stop the server with `Ctrl+C`.

To choose a different port or image-storage folder:

```sh
uv run --script nostalgia_backend.py --port 8160 --data-dir "$PWD/.nostalgia-data"
```

The backend binds only to the loopback address. It is designed for one person's local browser and is not a public web server. Opening `dall-e-2-nostalgia.html` directly can show the static interface, but generation and editing require the backend.

## Using the editor

1. Generate an image or upload one from the local device.
2. Choose **Eraser**, paint over an object, and optionally describe what should replace it. Use **Undo**, **Redo**, `⌘/Ctrl+Z`, `⌘/Ctrl+Shift+Z`, or the brush-size slider as needed. Select **Erase selected area** to create the edited result.
3. For outpainting, choose **Generation frame**, move the square past an image edge, optionally describe additions, then select **Outpaint**.
4. Download the result as PNG. The Nostalgia watermark can be switched off in Settings; **Download original** preserves the imported/generated source file.

Image generation can take a while. It runs through the Codex CLI and requires the CLI's ImageGen access. Outpainting and erasing send both the source image and a visual guide/mask to ImageGen; see [Privacy](docs/PRIVACY.md).

## Repository layout

```text
.
├── dall-e-2-nostalgia.html   # Self-contained UI and browser-side editing controls
├── nostalgia_backend.py     # Loopback HTTP server and Codex CLI bridge
├── docs/
│   ├── ARCHITECTURE.md
│   └── PRIVACY.md
├── README.md
├── README.tr.md
├── LICENSE
├── SECURITY.md
└── .gitignore
```

Runtime images are stored under `.nostalgia-data/` by default and are excluded from Git. The app also saves gallery/history preferences in browser local storage.

## License and attribution

The original project code and documentation are licensed under the [MIT License](LICENSE). It permits reuse and modification while requiring the copyright and license notice to be retained. The license does not grant rights to third-party logos, trademarks, or other assets included in the project. DALL·E and OpenAI names and marks belong to their respective owners; see the scope note in the license file.
