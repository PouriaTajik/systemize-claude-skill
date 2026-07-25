# Contributing

Thanks for your interest in improving Business Process Architect. This tool is a Claude skill — plain Markdown, no build step — so contributing is mostly editing text and repackaging.

## Ways to help

- **Sharpen a business-model file.** The deep-dives in `references/models/` are where the tool gets its edge. Better leaks, sharper probing questions, or more accurate KPI stacks are always welcome.
- **Add a new business model.** Franchises, brick-and-mortar retail, info-products, and non-profits could each use their own file. Copy an existing one in `references/models/`, keep the same section structure, and add it to the selection list in `SKILL.md`.
- **Improve the interview.** If you've watched it stall, over-ask, or miss something, propose an edit to the interview guidance in `SKILL.md` or the question bank in `references/discovery-interview.md`.
- **Fix typos, tighten wording, clarify examples.** All fair game.

## How to contribute

1. Fork the repo and create a branch.
2. Make your edits. Keep the voice plain and practitioner-first — this reads like a sharp consultant, not a textbook. Explain *why* a piece of guidance matters rather than piling on rules.
3. If you touched anything a model reads, sanity-check it: paste the `process-architect-paste-prompt.md` into Claude, run a quick interview on a made-up business, and confirm the output still holds together.
4. Repackage the `.skill` if you want to test the installed version (see below).
5. Open a pull request describing what you changed and why.

## Repackaging the `.skill` file

The `.skill` file is just a zip with `SKILL.md` at its root, renamed. Either use Anthropic's skill packager (from the skill-creator tooling), or do it by hand:

```bash
cd business-process-architect
zip -r ../business-process-architect.skill . -x "*.DS_Store" "*__pycache__*"
```

The only hard requirement the packager enforces: exactly one `SKILL.md`, at the root, with valid `name` and `description` frontmatter.

## Style notes

- Every recommendation should be specific enough that it *couldn't* apply to any business. Generic advice is the one thing this tool exists to avoid.
- Keep the core promise intact: **fix the process before automating it.** A broken process never belongs on the automation list.
- Tie processes to numbers. If a change can't be measured, it's a wish, not a process.
