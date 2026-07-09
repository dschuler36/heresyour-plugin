# heresyour — Claude Code plugin

The [heresyour.site](https://heresyour.site) skill for Claude Code. Turn an HTML
file (report, dashboard, presentation) into a clean, shareable live link in ~2
seconds — no servers, no Git pushes, no "right-click to open in Chrome"
explanations.

Once installed, just tell Claude Code to **"ship it"**, **"share this"**, or
**"make me a link"** for any HTML you've generated, and it will publish it via
the `npx heresyour` CLI and hand you back a `https://heresyour.site/<slug>` URL.

## Install

```
/plugin marketplace add dschuler36/heresyour-plugin
/plugin install heresyour@heresyour-marketplace
```

Or from the CLI:

```bash
claude plugin marketplace add dschuler36/heresyour-plugin
claude plugin install heresyour@heresyour-marketplace
```

## Auth

The CLI needs a token. Create an API key at **heresyour.site → dashboard → API
keys**, then either:

- set it in your environment so Claude Code can use it non-interactively:
  ```bash
  export HERESYOUR_TOKEN=hys_xxxxxxxx
  ```
- or run `npx heresyour login` yourself in a terminal (it opens a browser).

## What's in here

```
.claude-plugin/marketplace.json      # the marketplace catalog
plugins/heresyour/                    # the heresyour plugin
  .claude-plugin/plugin.json          # plugin manifest
  skills/heresyour/SKILL.md           # the skill Claude Code loads
```

## License

MIT © David Schuler
