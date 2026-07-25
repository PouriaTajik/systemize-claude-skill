# Publishing a release

The repo holds the *source* (Markdown). A **release** is where you attach the ready-to-install `business-process-architect.skill` file so people can download it in one click — that's what the README's install link points to.

## One-time setup

Nothing special. You just need push access and, if you want to do it from the terminal, the [GitHub CLI](https://cli.github.com/) (`gh`).

## Cutting a release

1. **Build the `.skill` file** from the current source:

   ```bash
   cd business-process-architect
   zip -r ../business-process-architect.skill . -x "*.DS_Store" "*__pycache__*"
   cd ..
   ```

2. **Tag and publish**, attaching the `.skill` as a release asset.

   With the GitHub CLI:

   ```bash
   gh release create v1.0.0 business-process-architect.skill \
     --title "v1.0.0" \
     --notes "Business Process Architect — installable Claude skill. Download the .skill file below and add it to Claude, or use the paste-prompt for zero install."
   ```

   Or in the browser: **Releases → Draft a new release → choose a tag (e.g. `v1.0.0`) → drag `business-process-architect.skill` into the assets box → Publish.**

3. **Confirm the README link works.** The install line points at `../../releases`, so once a release exists with the `.skill` attached, the download just works.

## Versioning

Use simple semantic-ish tags:

- **Patch** (`v1.0.1`) — typo fixes, small wording tweaks.
- **Minor** (`v1.1.0`) — a new business-model file, sharper questions, better output.
- **Major** (`v2.0.0`) — a change to how the interview or blueprint fundamentally works.

Mention what changed in the release notes so people know whether to re-download.

## Don't commit the `.skill` to the repo

Keep the built `.skill` out of the main branch (it's a build artifact) — it lives on the Releases page, not in the source tree. Add it to `.gitignore` if you like:

```
*.skill
```
