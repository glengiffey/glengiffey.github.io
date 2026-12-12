# CLAUDE.md

- Merge a PR only when Glen asks for that PR, after an independent review agent has reviewed it and its checks pass on its latest commit. Re-run a failed job at most once.
- `main` takes PRs only, with Glen's code-owner approval and signed commits. Sign every commit. A push after his approval dismisses it.
- Name branches `agent/<topic>`. The branch ruleset rejects any other name.
- Keep the CRLF line endings in `README.txt`, `index.css` and `index.html`.
