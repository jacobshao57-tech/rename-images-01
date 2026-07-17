# Project Guide

## Architecture

This is a static, client-only Netlify site. The complete application lives in `index.html`; there is no server-side code, build pipeline, database, or package dependency.

## Key Files

- `index.html`: Application markup, styles, and browser-side file-renaming logic.
- `netlify.toml`: Static publish configuration and response headers.
- `README.md`: Local usage, browser requirements, and deployment instructions.

## Conventions

- Keep the application dependency-free unless a requested feature clearly requires otherwise.
- Preserve Chinese interface copy and accessible button states.
- Keep all file operations in the browser; do not upload user files or filenames.
- Treat File System Access API compatibility as a core product constraint.
- Do not add a build command unless the project architecture changes.

## Non-obvious Decisions

Netlify HTTPS provides the secure context required by the File System Access API. The publish directory is the repository root because the site consists of a single HTML entry point. Search engine indexing is disabled because this deployment is intended for shared testing.
