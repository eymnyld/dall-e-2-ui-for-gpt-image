# Security policy

## Intended deployment

This project is designed to run locally for one user. The backend binds to `127.0.0.1`, checks same-origin requests, validates image types and dimensions, and uses the installed Codex CLI for authentication. It is not designed to be exposed to the public internet, shared across users, or placed behind a public reverse proxy.

Do not publish Codex credentials, API keys, private input images, or `.nostalgia-data/`. Keep your Codex CLI up to date and review its sign-in and ImageGen policies.

## Reporting a vulnerability

Please do not open a public issue containing credentials, private images, or a working exploit. Use the hosting provider's private vulnerability-reporting feature if enabled; otherwise contact the repository maintainer privately and include the affected file, reproduction steps, and impact. Do not include private user data in the report.
