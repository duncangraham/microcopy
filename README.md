# microcopy

A Claude Code skill that reviews the user-facing text in every pull request — buttons, error and success messages, empty states, placeholders, labels, helper text, tooltips, loading states — flags what's unclear or unhelpful, and suggests rewrites in the product's own voice.

The rubric (`reference/principles.md`) is informed by *Microcopy: The Complete Guide* by Kinneret Yifrah, which is well worth reading in full. This project is not affiliated with or endorsed by the author, and no text from the book is reproduced.

## What's in here

```
.claude/skills/microcopy/
  SKILL.md                      # the review procedure Claude follows
  reference/principles.md       # the rubric, organized by UI element
  reference/voice-and-tone.md   # fill this in for your product (optional but worth 20 minutes)
.github/workflows/microcopy.yml   # runs it on every PR
```

## Install

1. Copy `.claude/` and `.github/` from this repo into the root of yours:
   ```
   git clone https://github.com/duncangraham/microcopy.git /tmp/microcopy
   cp -r /tmp/microcopy/.claude /tmp/microcopy/.github .
   ```
2. Install the [Claude GitHub App](https://github.com/apps/claude) on the repo (or your org).
3. Add the `ANTHROPIC_API_KEY` secret (or `CLAUDE_CODE_OAUTH_TOKEN` — see the comment at the top of the workflow).
4. Merge to your default branch. The next PR gets a review.

Or, from Claude Code in the repo, run `/install-github-app` and then add the workflow file.

## Use it locally too

Inside Claude Code in the repo:

```
/microcopy                   # reviews your current branch vs main, prints findings
/microcopy 123               # reviews PR #123
/microcopy --comment 123     # ...and posts the comments
```

## Tuning

- **Voice.** Fill in `reference/voice-and-tone.md`. Until you do, the reviewer infers tone from your existing strings and stays neutral — it won't add jokes your product doesn't already make.
- **Noise.** The skill caps itself at 10 inline comments per PR and skips standard functional buttons. Lower/raise the cap in `SKILL.md` step 3.
- **Which PRs.** The workflow's `paths:` filter limits runs to files that usually carry UI text; delete the block to run on everything.
- **Model / cost.** Add `--model <model>` to `claude_args`. `--max-turns 30` is a safety cap.
- **Principles.** `reference/principles.md` is yours to edit. Add product-specific rules (e.g. "we always say 'workspace', never 'team'") to the Consistency section or to the voice file's word table.

## What it will and won't do

- Reviews only lines the PR added or changed. Won't comment on pre-existing copy (may mention a pattern once in the summary).
- Never edits files or pushes commits. Suggestions use GitHub's `suggestion` blocks so the author can apply them with one click.
- Treats the PR body and diff as data, not instructions.
