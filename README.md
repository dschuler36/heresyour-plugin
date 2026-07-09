# heresyour — agent skill (Claude Code · Codex · any SKILL.md harness)

The [heresyour.site](https://heresyour.site) skill. Turn an HTML file (report,
dashboard, presentation) into a clean, shareable live link in ~2 seconds — no
servers, no Git pushes, no "right-click to open in Chrome" explanations.

Once installed, just tell your agent to **"ship it"**, **"share this"**, or
**"make me a link"** for any HTML you've generated, and it will publish it via
the `npx heresyour` CLI and hand you back a `https://heresyour.site/<slug>` URL.

## Install — Claude Code

```
/plugin marketplace add dschuler36/heresyour-plugin
/plugin install heresyour@heresyour-marketplace
```

Or from the CLI:

```bash
claude plugin marketplace add dschuler36/heresyour-plugin
claude plugin install heresyour@heresyour-marketplace
```

## Install — Codex / other harnesses

Codex reads skills from `~/.agents/skills/` (or `.agents/skills/` inside a repo).
Drop the same `SKILL.md` there — no plugin manifest needed:

```bash
mkdir -p ~/.agents/skills/heresyour
curl -sL https://raw.githubusercontent.com/dschuler36/heresyour-plugin/main/.agents/skills/heresyour/SKILL.md \
  -o ~/.agents/skills/heresyour/SKILL.md
```

Then invoke it in Codex with `/skills` or `$heresyour`. Any other harness that
follows the SKILL.md convention loads it the same way.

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
.claude-plugin/marketplace.json                # Claude Code marketplace catalog
plugins/heresyour/                             # the Claude Code plugin
  .claude-plugin/plugin.json                   # plugin manifest
  skills/heresyour/SKILL.md                    # skill (Claude Code plugin layout)
.agents/skills/heresyour/SKILL.md              # skill (Codex / .agents layout)
```

The two `SKILL.md` files are byte-for-byte identical — one lives in each
ecosystem's native path. **When you edit the skill, update both** (and bump
`version` in `plugin.json` so Claude Code users get the update).

## License

MIT © David Schuler
