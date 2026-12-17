See [../../AGENTS.md](../../AGENTS.md) for the shared repo rules and
[../../doc/ARCHITECTURE.md](../../doc/ARCHITECTURE.md) for how the parts fit.

Local notes for `app/public/`:

- Copied into the build unchanged and served from the site root.
- `assets/config/live.json` is the remote config phones fetch. Treat it as
  production data: the served copy on trumble.kalibrio.com is the truth, and
  CI never publishes the one in git.
- `funnel/`, `landing/`, `level/` are standalone pages served from the site.
- Large art lives in `assets/`. Check the slim pack report before adding
  heavy files (`npm run build:slim`).
- Docs: [../../doc/RULES.md](../../doc/RULES.md) (every live.json switch),
  [../../doc/LIVEOPS.md](../../doc/LIVEOPS.md), [../../doc/BUILD.md](../../doc/BUILD.md).
