# Security & Privacy Architecture

## Static Hosting & Credential Policy
- **Static GitHub Pages Architecture**: ViSHALUNIVERSE serves static HTML, CSS, and client-side JavaScript on GitHub Pages with no backend database or stored user passwords.
- **Zero Exposed Server Credentials**: No private API keys or backend secrets are embedded in client-side source code. Standalone apps that support optional AI features (such as JyotiQ) accept a user-supplied key stored strictly in the visitor's own browser.
- **Client-Side IP Deterrence**: Production JavaScript modules are minified and bundled to deter casual copying; client-side obfuscation is treated strictly as intellectual-property deterrence, never as cryptographic security.
- **First-Party Storage & External Requests**: On-site reading progress and Nova AI personalization use first-party `localStorage` and the `vu_vprof` cookie. Optional Nova AI chat queries are sent over HTTPS to `text.pollinations.ai` without personal credentials.
- **Repository Hygiene**: `.gitignore` excludes environment files, tokens, and temporary backups.

## Copyright & Responsible Disclosure
All original essays, stories, apps, and games are copyright © 2026 Vishal Golekar (`vishalg.main@gmail.com`).
