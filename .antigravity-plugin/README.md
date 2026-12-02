# Marcomm AI plugin for Antigravity

Connects Antigravity (CLI, App and IDE) to your Marcomm AI workspace over MCP (`https://app.marcomm.works/api/mcp`).

- Read: press releases, blog posts, press events, reports, journalists, media outlets, monitored companies and news coverage.
- Write: unpublished drafts and approval requests only. Publishing and email sending ask for a second confirmation.
- Sign in: the first tool call opens a browser window. The connection works as the signed-in person, within that person's role in the chosen workspace. Workspace administrators can turn AI tool connections off in Settings > AI tools.

## Install

    agy plugin install https://github.com/alex-digitalog/marcomm-gemini-extension

(After Marketplace approval: `agy plugin install marcomm-ai@antigravity-plugins-partners`.)

Authentication uses OAuth with Dynamic Client Registration. The server accepts the two Antigravity callbacks: `https://antigravity.google/oauth-callback` (App, CLI, IDE) and `https://antigravity.google.com/oauth/callback` (Remote Agents).

Privacy: https://marcomm.works/privacy. Terms: https://marcomm.works/terms. Support: https://marcomm.works/contact.
