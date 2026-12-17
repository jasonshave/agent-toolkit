# Agent toolkit development guide

- This repository is the source of truth for the toolkit. Edit the checked-in sources, not installed copies, marketplace caches or files under a user's home directory.
- Use Git and Node.js 20+. The package declares no npm dependencies. See [README.md](README.md) for installation, update and authoring conventions.
- Shared host guidance lives in `authoring/host-runtime.md`, native Claude worker roles in `plugins/jason-toolkit/agents/`, and skill behavior in each `SKILL.md`. Regenerate bundled copies with `node scripts/build.mjs` after changing their sources; don't hand-edit generated copies.
- Run `npm run check` (build, validation and Node tests). See [validation](docs/validation.md) for Bash and live reviewer checks. Exercise installer changes against a disposable home or project, not existing user installations.
