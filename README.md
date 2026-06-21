# data-architecture-notebook

A self-contained, single-page field guide to data-platform engineering — pipeline & system design, AWS Glue & Spark internals, Redshift/Snowflake, orchestration, database CI/CD, observability, MLOps, and the leadership/collaboration that surrounds shared-platform work. Personal study notes.

Everything is in **`index.html`** — inline CSS + JS, with [Mermaid](https://mermaid.js.org/) loaded from a CDN for diagrams. No build step, no dependencies.

## View locally

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy on GitHub Pages

1. Create a repository and push this folder's contents to the `main` branch.
2. Repo **Settings → Pages → Build and deployment → Source: "Deploy from a branch"**, then select **`main`** / **`/ (root)`**.
3. Wait for the build; the site publishes at `https://<user>.github.io/<repo>/`.

The included **`.nojekyll`** file tells GitHub Pages to skip Jekyll processing and serve the file as-is.

## Using it

- Use the **⌕ filter** box in the sidebar to jump to any topic; it filters cards live by keyword.
- The left rail is a full table of contents grouped by section (A–P).
- Diagrams are interactive — hover for zoom / pan / fullscreen controls (`ctrl+scroll` to zoom, drag to pan).
- Code blocks have a **copy** button on hover.

## Structure

`index.html` covers 87 prompts across 16 sections:

- **A–D, N** — role/motivation, experience deep-dives, leadership & mentorship, collaboration & conflict, scale/failure/growth (STAR-style, first person).
- **E–M** — pipeline & lake design, ETL/ELT & modeling, AWS Glue, Spark internals, Redshift→Snowflake migration, orchestration, database CI/CD & IaC, quality & observability, and open-ended platform/system design.
- **O–P** — MLOps & the AI/self-service bridge (feature stores, text-to-SQL, MCP, governance & lineage), then a closing section.
