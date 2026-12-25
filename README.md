# Space Station Social Documentation

Standalone engineering documentation repository for **Space Station Social (SSS)**.

This repository is designed to be:

1. Built and deployed automatically as a static site via **MkDocs Material** and **GitHub Pages**.
2. Mounted as an optional Git submodule at `docs/` inside the main engineering repository (`ss14-art/s-s-s`) so AI agents and contributors access `docs/project/*` at canonical paths.

## Local Build

```bash
python -m pip install -r requirements.txt
mkdocs build --strict
mkdocs serve
```

## Public Repository Policy

This repository is public to support GitHub Pages deployment. Never commit secrets, credentials, tokens, private user data, private URLs, or unlicensed third-party assets here.
