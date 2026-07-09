---
name: heresyour
description: Publish a folder of HTML (or a single .html file) as a live, shareable heresyour.site link using the `npx heresyour` CLI. Use when the user says things like "ship it", "share this", "make/send me a link", "put this online", or wants to send an HTML report, preview, or presentation to someone (especially a non-technical recipient).
---

# Publishing a link with heresyour.site

`heresyour` turns a directory into a live `https://heresyour.site/<slug>` URL in
one command. The site's front page is the `index.html` at the top level of what
you upload.

## When to use
- The user asks to share, ship, publish, or send an HTML file/report/preview.
- You just generated an HTML artifact and the user wants a link to it.

## Auth (do this first)
The CLI needs a token. In an agent/non-interactive context it must come from the
`HERESYOUR_TOKEN` environment variable. Check it exists:

```bash
test -n "$HERESYOUR_TOKEN" && echo "authed" || echo "missing token"
```

If it's missing, tell the user to either set `HERESYOUR_TOKEN` (create a key at
heresyour.site → dashboard → API keys) or run `npx heresyour login` themselves in
a terminal. Do **not** run `npx heresyour login` yourself — it needs a browser.

## Publish
Run from (or point at) the directory containing `index.html`. Always use `--json`
so you can parse the result:

```bash
npx heresyour ./path-to-site --json
```

The command prints JSON to stdout, e.g. `{"slug":"...","url":"https://heresyour.site/...","is_protected":false}`.
Report the `url` back to the user as the shareable link.

### Options
- `--name <slug>` — request a specific link name (e.g. `--name q3-report`).
- `--entry <file.html>` — choose which HTML file is the landing page when a folder
  has no `index.html` (e.g. `npx heresyour . --entry q3_report_FINAL_v3.html --json`).
- `--password <word>` — lock the page; visitors must enter the word.
- `--no-password` — when updating, remove an existing password.

## Updating an existing link
To change the contents of a link you already made, re-publish to the **same
slug** — the files are swapped in place and the URL stays the same. Pass the slug
from the earlier publish (it's in the `url`/`slug` of the previous `--json`
result) via `--name`:

```bash
npx heresyour ./path-to-site --name q3-report --json
```

The JSON response includes `"updated": true` when it replaced an existing link
(vs. `false` for a brand-new one) — use that to tell the user "updated" vs.
"published". Updating works on **any plan**, including free auto-generated names,
so re-shipping a revised report keeps the link the recipient already has.

A password is preserved across updates unless you change it (`--password <word>`)
or clear it (`--no-password`). So if you're just refreshing content on a locked
link, don't re-send the password — it stays locked.

### Requirements & tips
- There must be an `index.html` at the top level of the folder. If the user has a
  single differently-named `.html` file, that's fine — pass the file directly and
  it becomes the index (`npx heresyour report.html --json`). For a folder whose
  landing page isn't named `index.html`, pass `--entry <file.html>` to pick it.
- If you get a 402, the user hit their free-plan limit (link count or storage).
- If you get a 401, the token is missing/invalid — see Auth above.

## Example
User: "ship this dashboard and give me a link, password-protect it."
```bash
npx heresyour ./dashboard --name sales-dashboard --password swordfish --json
```
Then hand the user the `url` and remind them the password is required to open it.
