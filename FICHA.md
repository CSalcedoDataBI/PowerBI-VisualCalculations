# Ficha — PowerBI-VisualCalculations

> Ficha of this repo. Its experto (`.claude/agents/experto.md`) reads it on every PR.
> Maintained with the maintainer's internal rules.
> The parent tool or the maintainer approves it in the `Aprobada:` line: the date first, then an optional
> parenthesis with who approved. Changing the ficha requires a new approval.

## Qué es

- **What it builds and for whom:** the free public gallery of Power BI visual calculations: each visual is a basic dashboard on the Contoso-Retail master, built only with native visuals and their visual calculations, that csalcedodatabi.com/recursos/galeria-calculos-visuales/ links to for download.
- **Role** (`repo-roles`): published output (not a tool).
- **Public/private twin:** the website repo that builds the gallery pages; this repo only hosts the published files.

## Norte

- **Current plan:** grow the gallery in small batches; every visual arrives as `<Folder>/` with `README.md` (Spanish and English), the loose `<slug>.dax`, `pbip/<Folder>.pbip` (Thank You page first), `preview.png`, `card.png`, `<Folder>.zip` and its cell in the root `README.md`.
- **What this repo is NOT:** not a place for Deneb, HTML Content, SVG measures or custom visuals (they have their own galleries); not a place for new model measures beyond a simple base one; not a tool with code to release; not a place for client data.

## Zonas protegidas

What is not touched without a plan step that names it:

- Folder names and file paths of published visuals (`<Folder>/<Folder>.zip`, `<Folder>/*.dax`, `card.png`, `preview.png`) — the website gallery links to them; a rename breaks a download or an image.
- The rule «visual calculations only»: no new model measures, no custom visuals, no SVG or HTML measures in a package.
- `README.md` gallery and each folder's `preview.png` / `card.png` — enforced by `tools/check-package.ps1`.
- Data in any package: Contoso-Retail only (SampleDataSets); no client data, local disk paths, secrets or `.pbi/cache.abf`.

## Capa y feedback

- **Node layer** (ADR 0023): none.
- **Feedback skill:** none (problems with the tools that build the visuals go through those tools' own feedback skills).

## Check y experto

- **Required CI check:** none (published-output repo, no ruleset). The experto runs the package check locally instead.
- **Test suite:** `pwsh -NoProfile -File tools/check-package.ps1 <Folder>` for every visual folder the PR adds or changes.
- **Runner:** GitHub (public repo); none in use.
- **Formato de tag:** none (published output, no releases).
- **Experto:** `.claude/agents/experto.md`
- **Directory plugin?:** no
- **Visible parts Cristóbal approves:** new visuals and changes to how one looks (he opens the PBIP in Power BI Desktop); a fix to a README, a zip or a check does not need his OK.

## Aprobación

Aprobada: 2026-12-09 (parent, by delegation)
