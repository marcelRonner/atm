---
applyTo: "docs/**"
---

> **⚠️ Before completing ANY task that creates new files or folders in `docs/`, execute the Self-Maintenance Checklist below.**

## Must-Rules (non-negotiable)
- ❓ **Ask, don't assume.** If something is unclear, ask the user before proceeding.
- 📖 **Domain language only.** Every term you use must match the domain model exactly (class names, attribute names, relationship names). If a new term is needed, propose adding it to the domain model first.
- 📏 **Follow all conventions.** Every artifact convention defined in this file must be respected — formatting, file naming, diagram syntax, cross-linking, and the Self-Maintenance Checklist.

---

# Cross-Cutting Documentation Rules

- All documentation is written in **English**
- Use domain model class names **consistently** across all artifacts (e.g. if the domain model calls it `Account`, every business process, user story, etc. must use `Account` — not "bank account" or "accounts")
- Class names are always in **singular** (e.g. `Transaction`, not `Transactions`)
- One subfolder per artifact type (e.g. `domain_model/`, `business_process/`)
- File names use **camelCase** (e.g. `domainModel.md`, `businessProcess.md`)
- Always link related artifacts using **relative paths** — the domain model is the central reference
- Use **Mermaid** for diagrams embedded in Markdown, **PlantUML** (`.puml`) as separate files for class diagrams
- Always validate diagram syntax before finalizing
- Information lives in **one place only** — a diagram IS the description, never duplicate it in tables
- Markdown and PlantUML files describing the same model must be kept in sync

## ⛔ Self-Maintenance Checklist (MANDATORY)

After creating **any** new artifact folder or diagram type inside `docs/`, you **MUST** complete **ALL** of the following before considering the task done. Do **NOT** present the result to the user until every box is checked:

1. ☐ **`.github/copilot-instructions.md`** — Add a new `applyTo` section with conventions for the new artifact type
2. ☐ **`mkdocs.yml`** — Add the new page to the `nav` section. If you are not sure where it goes, ask back before proceeding.
3. ☐ **`.github/workflows/deploy-docs.yml`** — If the artifact includes a `.puml` file, add its generation command to the workflow
4. ☐ **`docs/index.md`** — Add a link to the new artifact in the Artifacts list
5. ☐ **`change_log/changeLog.md`** — Add or update the version entry for every artifact created or changed


