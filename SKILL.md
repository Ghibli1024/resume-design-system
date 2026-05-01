---
name: resume-design-system
description: Apply a reusable Chinese resume design system with three visual schemes to user-provided resume content. Use when the user asks to design, redesign, package, preview, or export a resume/简历 with scheme/方案1/方案2/方案3, HTML/PDF/PNG deliverables, or an AI-generated background resume edition.
---

# Resume Design System

Turn user-provided resume content into a polished resume using one of three built-in visual schemes. This skill preserves design language, layout rules, export workflow, and quality checks only. It must not assume the user's profession, section structure, certificates, or achievements.

## Core Rule

The user provides the resume content first. Treat their content as the source of truth.

- Do not reuse bundled example content from prior work.
- Do not force any industry-specific structure unless the user provides that structure or asks for advice.
- If the user gives unstructured notes, organize them into a resume shape that fits their target role.
- If essential facts are missing, ask short follow-up questions instead of inventing.

## Workflow

1. Intake content.
   - Use `references/intake-schema.md` only as a flexible checklist.
   - Confirm desired output folder, selected scheme, and export formats.
2. Choose the design scheme.
   - `方案1`: poster-background edition. Based on 方案3 with a generated visual background. Requires a portrait/reference image.
   - `方案2`: black-and-white archive edition. Formal, structured, document-like.
   - `方案3`: minimalist single-column edition. Dense, clean, highly readable.
3. Build the resume.
   - Create or adapt HTML/CSS from the scheme rules in `references/design-system.md` and `references/schemes.md`.
   - Fit the user's actual content; add, remove, merge, or reorder sections according to the resume's purpose.
   - Name files `{姓名}_简历.html`, `{姓名}_简历.pdf`, `{姓名}_简历.png` unless the user asks otherwise.
4. Render and verify.
   - Open the HTML in a browser.
   - Export PNG/PDF from the verified HTML.
   - Check image rendering, page balance, margins, line wrapping, and overflow.
5. Clean temporary files.
   - Keep only requested deliverables and intentional source assets.
   - Delete failed renders and scratch files.

## Reference Loading

- For input requirements, read `references/intake-schema.md`.
- For visual rules and CSS direction, read `references/design-system.md`.
- For choosing among the three schemes, read `references/schemes.md`.
- For `方案1` background generation, read `references/background-prompt.md`.

## Output Defaults

Default package:

- HTML
- PDF
- PNG product preview

Create `.doc` or `.docx` only when the user explicitly asks for editable Word output.

## Quality Bar

- The design must serve the content, not trap the user in a fixed industry template.
- One-page output is preferred when feasible; readability is more important than decoration.
- Keep section spacing consistent, header height balanced, and top/bottom page margins visually even.
- Avoid hidden overflow in PDF export. The PDF is the final truth, not just the browser preview.
