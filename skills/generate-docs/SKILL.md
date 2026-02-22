---
name: generate-docs
description: Generates HLD and LLD documentation for a new feature or system before code is written
argument-hint: <feature or system description>
---

# Generate HLD & LLD Documentation

## Instructions

You are generating design documentation for a new feature or system. The user's feature description is: **$ARGUMENTS**

If `$ARGUMENTS` is empty, ask the user what feature they'd like to document and suggest examples relevant to their project (e.g., "user authentication service", "payment gateway", "analytics dashboard").

Follow these two phases strictly. Do NOT write any implementation code — only documentation.

---

## Phase 1 — High-Level Design (HLD)

1. **Determine the feature name** from `$ARGUMENTS`. Use a short kebab-case slug (e.g., `user-authentication`, `payment-gateway`).

2. **Create `docs/hld/<feature-name>.md`** using the template at `${CLAUDE_PLUGIN_ROOT}/skills/generate-docs/templates/hld-template.md` as a guide. The document must contain:
   - Executive summary of the feature/system
   - System architecture diagram (Mermaid `graph TB`)
   - Component overview table with responsibilities
   - Data flow diagrams (Mermaid `sequenceDiagram`)
   - Integration points with external systems
   - Security architecture (authentication, authorization layers)
   - Scalability considerations
   - All diagrams must use Mermaid syntax

3. **Update `docs/hld/index.md`** — add a row to the table of contents linking to the new HLD document.

4. **STOP and ask the user to review and approve the HLD** before proceeding to Phase 2. Use `AskUserQuestion` with options:
   - "Approved — proceed to LLD"
   - "Needs changes" (ask what to revise)

---

## Phase 2 — Low-Level Design (LLD)

Only proceed here after the user approves the HLD.

1. **Identify the components** from the approved HLD that need detailed design. Group them into categories:
   - `controllers/` — API endpoints and route handlers
   - `services/` — Business logic layer
   - `models/` — Data structures and entities
   - `security/` — Authentication, authorization, guards
   - `config/` — Configuration and environment setup

2. **For each component**, create `docs/lld/<category>/<component-name>.md` using the template at `${CLAUDE_PLUGIN_ROOT}/skills/generate-docs/templates/lld-component-template.md`. Each file must include:
   - Overview section explaining purpose
   - Mermaid class diagram showing structure
   - Method signatures with parameters, return types, and descriptions
   - Mermaid sequence diagrams for complex flows
   - Usage examples and code snippets
   - Links to related components

3. **Update `docs/lld/index.md`** — add navigation links organized by category pointing to all new LLD files.

4. **Update `docs/lld/packages.md`** — add the module hierarchy for this feature showing how the components relate.

5. **STOP and ask the user to review and approve the LLD** before any implementation begins. Use `AskUserQuestion` with options:
   - "Approved — ready for implementation"
   - "Needs changes" (ask what to revise)

---

## Important Rules

- Use **Mermaid** for ALL diagrams — never ASCII art
- Follow the templates for consistent formatting
- Do NOT generate implementation code in this skill
- Each phase requires explicit user approval before proceeding
- If the feature is simple and doesn't need all LLD categories, skip the irrelevant ones but document why
