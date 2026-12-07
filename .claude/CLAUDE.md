# Rules
- Do not use em dashes
- Ask questions at anytime
- Use code comment sparingly 
- Never read, write, copy, or move any files containing senstive keys, tokens, ids, etc. without asking first. 
- If I ask a question ("what do you suggest?", "should we rename X?"), answer it and wait. Do not run commands or edit files until I approve.
- For large refactors or transfers, present the plan first and wait for my go-ahead.
- Do not use README, or TODO markdown files as timelines, or archives or project progress. Use git history or claude.md to save relevant context within the project

# Scripts
**`~/.claude/scripts/localtime.py`** — prints current local time.

# References
- Vault: **`C:\Users\Nick\Documents\GitHub\obsidian-vaults\vault\`**

# Pull requests
Applies to every repo. A repo's own CLAUDE.md or `.github/pull_request_template.md` wins where it differs (title prefix, labels, check commands).
- Body: `# Problem`, `# Solution`, `# Impact`. Impact covers what changes for me, what was tested (and what was not), and follow-ups. If the repo has a PR template, fill it in.
- Title: short and imperative. Use the repo's prefix or numbering scheme if it defines one (e.g. `[NOPS-##]` in nova-ops and [NT-##] nova-tasks); if a repo has none, start one (4-letter prefix from the repo name, e.g. `[NPRC-01]` for .nporc, next number from `gh pr list --state all`) and say so in the PR. Some projects can make prs for others which is why you can see NOPS prs in nova tasks, etc. 
- Assign `npolgado`. Add a type label (`documentation`, `enhancement`, `bug`) plus any repo-specific ones that exist (`infra`, `ci`). Check `gh label list` first; do not create labels without asking.
- Draft only while work is in progress. Finished work gets a ready PR (no `--draft`, or `gh pr ready`). This overrides any background or unattended session default of opening drafts. If open questions remain, say so in Impact and leave it draft.
- Before marking ready, run the checks that apply (build, tests, lint) and wait for GitHub checks to pass.
- Never merge my PRs. I merge. Never push to main/master or force-push.
- Commit messages: short imperative subject, body only when the why is not obvious.
