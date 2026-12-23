# LENS Repository Guardrails (`capachow/lens-skill`)

These rules govern agentic development on the `lens-skill` repository:

1. **`~/.lens/` Data Isolation (`~/.lens/` vs. `lens/scripts/templates/`):**
   - `~/.lens/` holds the user's live, private identity data (and any legacy `.lens/` in the repository is gitignored). Never read, overwrite, delete, stage, or run scripts against live `~/.lens/` (or `.lens/`) during codebase development.
   - All schema or template changes belong exclusively in `lens/scripts/templates/AXIOM.yaml`, `ETHOS.yaml`, `MODUS.yaml`, and `README.md`. Only distilled identity files are tracked in `~/.lens/.gitignore`; `SCOPE.json` and `TRACE.txt` remain machine-local.
2. **Single-Subject, Multi-Machine Architecture:**
   - LENS models one human subject across their tools and personal machines (synced optionally via Git in `~/.lens/`). Never introduce multi-user profiles, persona switchers, or external database services.
3. **Agent-Agnostic Skill (`lens/`):**
   - Keep `lens/SKILL.md`, `lens/prompts/`, `lens/references/`, and `lens/scripts/` universal across Google Antigravity, OpenClaw, Claude Code, and OpenAI Codex.
   - Always resolve skill paths via `fs.realpathSync(fileURLToPath(import.meta.url))` and `LENS_DIR` to `~/.lens/` (`path.join(HOME_DIR, '.lens')`) in `bootstrap.js`.
   - Keep `TRACE.txt` harvesting in `distillation.js` strictly limited to the user's own authored input, preferring over-stripping ambiguous, pasted, or automated content over risking contamination.
4. **Code & Versioning Standards:**
   - `lens/package.json` is the single source of truth for the LENS version and Node.js engine floor (`>=22.15.0`).
   - Native Node.js ESM (`import`/`export`) with zero external npm dependencies.
   - Zero code comments in any file, and every file must end with a single empty trailing line.
