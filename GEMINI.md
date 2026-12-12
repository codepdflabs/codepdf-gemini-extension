# CodePDF Extension Playbook for Gemini CLI

You have access to the **CodePDF MCP server** (`codepdf`), exposing **3 focused tools** (`create_template`, `edit_template`, `share_template`) and **3 resources** (`codepdf://templates/catalog`, `codepdf://libraries/matrix`, `ui://widget/codepdf-preview.html`) across **23 PDF libraries in 8 runtimes**.

## 1. Creating a New PDF Template (`create_template`)

1. Inspect the current project codebase first (language TS vs. JS, ESM vs. CommonJS, manifests, framework, **where PDF generation runs** — `browser`/`'use client'` vs `node-server`/Next.js Route Handler vs `serverless-edge`/Workers/Lambda — existing PDF helpers/libraries, domain models/types, brand styling, and test directory) and pass `techStack` (including `framework` & `environment`) + `projectContext` (or explicit `library`) so CodePDF selects a compatible PDF library (e.g. `pdf-lib` for Next.js client-side/Edge, `@react-pdf/renderer` for Next.js Route Handlers with `serverExternalPackages`) and returns library caveats.
2. Determine the document use case (`documentType` or gallery `templateSlug`) and separate **static** content from **dynamic** `{{var}}` fields and repeating tables aligned with the project's data models.
3. Call `create_template` in **ONE call** with `layoutMode: "flow"` (or `"auto"`), `codeStructure: "file"` (default — one self-contained code file kept in the **same folder as `.pdftemplate`**) or `"folder"` (one dedicated per-template folder `<folder>/<slug>/`), `folder` (default `"templates"`), and rich blocks (`companyName`, `title`, `subtitle`, `accentColor`, `pills`, `qrValue`, `kpis`, `fields`, `table`/`tables`, `sections`, `footerText`; escape literal braces as `\{{var}}`).
4. Save BOTH files: decode `pdftemplateFile.contentBase64` to `pdftemplateFile.suggestedPath` and write `code` to `codeFile.suggestedPath` (local stdio saves both automatically). Keep any PDF tests in the **separate folder** `projectLayout.testsFolder` (e.g. `tests/pdf/`, never inside the template folder).

## 2. Editing an Existing PDF Template (`edit_template`)

- **Path A (`.pdftemplate` exists):** Check for an existing `*.pdftemplate` file (or `@codepdf-template:` comment in the code file) first and pass it (`templatePath` in stdio, `existingPdftemplate` base64 over HTTP) with `projectContext` and incremental changes (or `inspectOnly: true` first to inspect component IDs). Save both updated files back and keep PDF tests in `projectLayout.testsFolder`.
- **Path B (No `.pdftemplate`, existing PDF code exists):** Read the existing PDF code file, extract its layout, static vs. dynamic values, tables, and styling, merge the edits, and call `edit_template` with `sourceMode: "from_existing_code"`, `sourceCodePath`, and `projectContext` to bootstrap a canonical `.pdftemplate` + updated code in the same folder (or dedicated template folder).

## 3. Opt-In Preview & Share (`share_template`)

- Never upload automatically. After presenting `installCommand`, the `jsonSchema`/fields summary, and saved paths, ask:
  - *"Do you want to see a preview of the generated PDF?"* → **only if yes**, call `share_template` with `mode: "preview"` and share `previewUrl` + separate `password` (never embedded in the URL).
  - *"Would you like to share this template with others?"* → **only if yes**, call `share_template` with `mode: "share"`.
