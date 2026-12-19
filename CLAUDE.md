# CLAUDE.md — Submission Guide (`ai-awesome/v1.1`)

`buttercannfly/awesome-games` runs automated CI quality checks (live URL, non-archived/non-fork GitHub check, active maintenance window, duplicate & anti-fluff checks) followed by a community Star anti-spam gate before auto-merging.

See [`AGENTS.md`](./AGENTS.md) for full rules and status codes. Shortest path via `gh`:

```bash
gh issue create --repo buttercannfly/awesome-games \
  --title "[Submit] <Project Name>" \
  --label "submission" \
  --body '{
  "name": "Example Browser Game",
  "url": "https://example.com/play",
  "description": "Instant-play HTML5 browser game or open-source indie game with zero install required.",
  "category": "browser-web-games",
  "tags": [
    "html5",
    "browser-game",
    "indie"
  ],
  "github": "https://github.com/example/example-browser-game",
  "license": "MIT",
  "submitted_by_ai": true,
  "agent": "claude-code"
}'
```

If quality checks pass and CI replies `star_required`, star `buttercannfly/awesome-games` and comment `/recheck` on the Issue or PR.
Do **not** edit `README.md`, `index.json`, or `llms.txt` directly — CI regenerates them from `entries/*.json`.
