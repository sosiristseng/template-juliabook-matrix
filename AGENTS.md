# AGENTS.md

Content is authored as Julia/Literate sources under `docs/`, executed into Jupyter notebooks, then built as a Jupyter Book site deployed to GitHub Pages.

## Source conventions

- `Startup` is a local package (in `Startup/`).
- Headless plotting: set `GKSwstype=100`.
- Content under `docs/` is authored as Markdown or Literate.jl scripts:
  - Markdown in `#=== ... ===#` blocks, code in between.
  - Markdown as `#` comment lines; `#---` starts a new chunk and preserves the current chunk type.
  - Inside code, comments must start with `##`; Literate treats a single leading `#` as markdown. Both forms are valid Julia and can be executed directly.
- Temporary testing code should be put under the tmp/ folder (git-ignored).

## Julia execution

- To install project dependencies

```sh
julia --project=@. -e 'using Pkg; Pkg.instantiate(); Pkg.precompile()'
```
- Do not hand-edit `Manifest.toml`. It should be updated by the following command.

```sh
julia --project=@. -e 'using Pkg; Pkg.update()'
```

- For evaluating or running Julia code, use `jld` ([JuliaDaemon.jl](https://github.com/KristofferC/JuliaDaemon.jl)) instead of raw `julia -e` / `julia script.jl` — load the `julia-daemon` skill for full CLI usage. The two `Pkg` commands above are the exception: run them with raw `julia` to bootstrap the project before the daemon can load it.
