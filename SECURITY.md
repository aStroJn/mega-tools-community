# Security Policy

## Reporting a vulnerability

Please report security issues **privately** through GitHub's private vulnerability reporting on this repository (Security tab → Report a vulnerability).

Please do not open a public issue for security bugs, and never attach real passwords, tokens, personal documents, or sensitive files to a report. A minimal synthetic sample that reproduces the problem is enough.

Please include:

- The tool/workspace affected and a description of the issue
- Steps to reproduce (synthetic files only)
- Browser, OS, and approximate file type/size involved
- Impact you believe the issue has

We aim to acknowledge reports within 7 days and will coordinate a fix and disclosure timeline with you. Please give us reasonable time to patch before disclosing publicly.

## Supported versions

mega-tools is a continuously deployed web app at [megatools-local.vercel.app](https://megatools-local.vercel.app/); fixes go live with the next deployment. Only the live version is supported.

## Privacy model (what "local" means)

- All tools process files entirely in the browser tab. Dropped files are read locally and are never transmitted to a server operated by this project.
- The app stores only theme, favorites, and recent-tool state in your browser's `localStorage`.
- Exceptions that only happen at your direction: the HTTP Client tool sends requests you enter, and the in-app feedback form prepares a `mailto:` draft in your own mail app.
- There is no analytics or tracking beacon bundled with the app.
