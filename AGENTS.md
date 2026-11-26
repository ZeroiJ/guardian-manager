# Guardian Manager — Agent Rules

Applies to agents working in this folder (OpenCode loads `AGENTS.md` from the workspace dir down; nested files load as areas are read).

- `DIM/` at the repo root is the original DIM (Destiny Item Manager) project — read-only. Never modify, delete, or commit anything there.
- Read `docs/DEVELOPER_GUIDE.md` and the relevant `docs/*.md` before changing code.
- Commands: `npm run dev` (vite), `npm run build` (vite build only — never `tsc && vite build`, it hangs), `npm run lint` (eslint, `--max-warnings 0`).
- Conventions (see `.cursorrules`): React 18 + Vite 5 + TS + Tailwind 3.4, Zustand in `src/store/`, void theme (color only for loot), `@` alias → `src/`.
- Plans live in `docs/plans/`; record decisions there when asked.
