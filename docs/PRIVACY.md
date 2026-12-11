# Privacy

## What stays on the device

- The bridge listens on `127.0.0.1`; it does not offer a public network listener.
- Generated and edited PNGs are written to the selected local data directory. The default is `.nostalgia-data/` beside the backend script.
- Gallery metadata, recent-generation history, and watermark preference are stored in browser `localStorage`.
- The bridge does not read or copy the Codex credential store into the web page. The official CLI uses its own signed-in session.

## What is sent for image generation

When you generate, vary, outpaint, or erase an image, the browser sends the prompt and image input(s) to the local bridge. The bridge passes the prompt and image references to the official Codex CLI's native ImageGen tool. For erase and outpaint, this includes the source image and its mask/placement guide. The image request therefore goes to the ImageGen service through your signed-in Codex account; it is not processed solely on your device. Review the current terms and data controls for the account and service you use.

The web app does not send prompts or images to an analytics service. The backend suppresses request bodies in its HTTP access logs.

## Data retention and cleanup

The bridge does not automatically remove saved output PNGs. Stop the server, then delete the configured data directory yourself when you no longer need its contents. The default runtime folder is ignored by `.gitignore`, but still review `git status` before publishing a repository.

Browser local storage can be cleared through the browser's site-data controls. Clearing it removes local gallery/history metadata but does not delete saved PNG files.
