# cinebuzz-docs

Source for the **Cinebuzz documentation site** (architecture, deployment, operations).

Published at <https://cinebuzz-moviemania.github.io/cinebuzz-docs/> on every push to `main`.

## Edit locally

```bash
pip install -r requirements.txt
mkdocs serve
```

Open <http://127.0.0.1:8000>.

## Add a new page

1. Create the `.md` file under `docs/...`.
2. Add it to the `nav:` tree in `mkdocs.yml`.
3. Commit and push — the GitHub Action rebuilds and republishes.

## Where things live

- **Cross-cutting docs** (architecture, deployment, operations) → here.
- **Repo-specific docs** (local setup, components, conventions) → that repo's `docs/` folder.

See `docs/contributing.md` for the full rule.
