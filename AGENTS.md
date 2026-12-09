# AGENTS.md

Content is authored as Julia/Literate sources under `docs/`, executed into Jupyter notebooks, then built as a Jupyter Book site deployed to GitHub Pages.

## Persistent Julia sessions

- Run Julia scripts via `repld` skill (`repld julia`). Do not call `julia` directly.
- Prerequisite: [`repld`](https://github.com/Beforerr/repld) CLI on PATH (daemon auto-starts). If missing, ask the user before installing: `curl -fsSL https://raw.githubusercontent.com/Beforerr/repld/main/install.sh | bash` (installs to `~/.local/bin`; skill: `npx skills add https://github.com/Beforerr/repld`). If declined, fall back to direct `julia`.
- Interpreter flags like `--project=@.` configure only a *new* repld session. Keep them on the first `repld julia` call; use `--fresh` after changing flags or env vars.

## Source conventions

- `Startup` is a local package (in `Startup/`).
- Headless plotting: set `GKSwstype=100`.
- Content under `docs/` is authored as Markdown or Literate.jl scripts:
  - Markdown in `#=== ... ===#` blocks, code in between.
  - Markdown as `#` comment lines; `#---` starts a new chunk and preserves the current chunk type.
  - Inside code, comments must start with `##`; Literate treats a single leading `#` as markdown. Both forms are valid Julia and can be executed directly.
- Temporary testing code should be put under the tmp/ folder (git-ignored).
- To install project dependencies

```sh
repld julia --project=@. -e 'using Pkg; Pkg.instantiate(); Pkg.precompile()'
```
- Do not hand-edit `Manifest.toml`. It should be updated by the following command.

```sh
repld julia --project=@. -e 'using Pkg; Pkg.update()'
```
