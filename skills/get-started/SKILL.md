---
name: get-started
description: >-
  Start working with the user's Marcomm AI workspace: check the connection, list press releases and blog posts, summarize news coverage, or save a draft. Use when the user mentions Marcomm, press releases, news coverage or media outlets.
---

1. Call `get_workspace` to confirm which workspace is connected and which modules the user can use.
2. Offer three starting points: list the latest press releases, summarize the last 30 days of news coverage about the company, or draft a press release.
3. Drafts are saved unpublished and follow the workspace approval settings. Publishing and sending email are irreversible: those tools first return a preview and a `confirm_token`. Show the preview and call again with the same arguments and the token only after the user agrees.
4. Never ask for or return journalist email addresses or phone numbers.
