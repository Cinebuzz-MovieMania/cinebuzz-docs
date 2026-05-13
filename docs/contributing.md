# Contributing to docs

A short rulebook so docs stay useful and don't drift.

## The "where does this go?" rule

| Topic | Lives in |
|-------|----------|
| How to run a single repo locally | That repo's `docs/local-setup.md` — central docs only **link** to it. |
| Code conventions specific to one repo | That repo's `docs/`. |
| API endpoints | OpenAPI at `/cinebuzz/v3/api-docs` — both sides **link** to Swagger. |
| Architecture, integrations, deployment, operations, runbook | **Central docs (here).** |
| One-off decision rationale | Central docs (`architecture/` or a new `decisions/` folder). |

If you ever feel the urge to copy-paste from one place to another → **link** instead.

## Editing locally

```bash
cd cinebuzz-docs
pip install -r requirements.txt
mkdocs serve
```

Open <http://127.0.0.1:8000>. Changes hot-reload.

## Adding a new page

1. Create the `.md` file under `docs/...`.
2. Add it to `nav:` in `mkdocs.yml`.
3. Commit and push — the GitHub Action publishes within a minute or two.

If a section grows past ~6 pages, group it under a sub-folder and add a sub-nav.

## Markdown features available

- **Standard Markdown** — headings, lists, tables, links, code blocks with language tag.
- **Mermaid diagrams** — fenced block with `mermaid` language tag.
- **Admonitions** — `!!! note`, `!!! tip`, `!!! warning`, `!!! danger`, `!!! info`.
- **Collapsible blocks** — `??? note "Click to expand"`.
- **Tabs, footnotes, attribute lists** — see [PyMdown extensions](https://facelessuser.github.io/pymdown-extensions/).

## Style

- **Short over long.** Two paragraphs and a table beats a wall of text.
- **Concrete over abstract.** Show actual paths, commands, and example values from this project.
- **No "TODO" pages live in main.** Either fill it or delete the nav entry.

## Diagram conventions

- Prefer Mermaid over images — keeps diffs readable.
- For ER diagrams use `erDiagram`. For request flows use `sequenceDiagram`. For boxes use `flowchart LR`.
- If the diagram exceeds ~15 nodes, split it.

## Reviews

Self-review with `mkdocs serve` before pushing. The CI build runs with `--strict`, so dead links / broken Markdown will fail the build.
