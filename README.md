# Access OS — case study (production source remains private)

**Private source:** `access-os` (TypeScript 583k, Next.js) — not public. This repo is the public legibility layer.

Access OS helps people find healthcare providers actually accepting their insurance — with confidence scores built from real user reports. Insurance directories are always wrong; Access OS tracks what users actually experienced.

> Insurance directories are always wrong. Access OS fights this by tracking what users actually experienced.

## Why it exists

- Providers listed as in-network often aren’t
- Offices listed as accepting patients may have six-month waitlists
- “Call to verify” is the workaround, not the solution

The detailed product plan remains in the private source repository.

## Architecture (excerpt)

```
src/              — Next.js
packages/         — shared
migrations/       — schema
scripts/          — ops
```

Next.js + TS, with `playwright` explores in private.

## Tests & Maintenance

```bash
# In private checkout
npm test
pnpm test
```

## Source boundaries

Private `access-os` remains private (scoring, no PHI). This docs repo is MIT and is the portfolio surface.

## License

MIT

## Links

- Private: `access-os` (TypeScript 583k, pushed 2026-08-17)
