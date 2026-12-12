# CLAUDE.md

Repo rules for agents working in this repository. The global rules are in claude-config's `claude/CLAUDE.md`, and nothing here repeats them.

## Merging

- The agent merges a PR only when Glen asks for that PR, and only after its checks pass on the PR's latest commit. A failed job gets at most one re-run.
- An independent review agent reviews each PR before the merge.
- Opening a PR still needs an explicit ask.

## Branches and the ruleset

- Agent branches are named `agent/<topic>`. The branch ruleset blocks any other name except through the admin bypass.
- `main` takes changes by pull request only, with Glen's code-owner approval and signed commits. The snapshot is `github-io-main-ruleset.json` in claude-config.

## Where the rest lives

- `README.md` says what each file does, the styling rules and how to run the site locally. `README.txt` documents the teapot demo's controls.
- The check a change must pass is the link check in `.github/workflows/links.yml`.
- Keep the CRLF line endings on `README.txt`, `index.css` and `index.html`.
