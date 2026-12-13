# Project memory

## Product intent & audience

- "MY BUSINESS" app — a Mongolian-language business management tool for small businesses.
- Modules: income tracking, expenses, warehouse/inventory, reporting.
- Currently local-only: data persists in the browser (likely localStorage), no backend yet.

## Brand personality & voice

- Practical, business-oriented utility; Mongolian UI language.

## Visual design & UX direction

- Module-based navigation (income, expenses, warehouse, reports) inferred from structure; no specific styling decisions confirmed yet.

## Decisions, constraints & rationale

- StackBlitz + Vite (React) environment, project title "Vitejs - Vite (duplicated)".
- Existing type error in record definition breaks the build; must fix before/alongside feature work.
- Supabase suggested as backend for cross-device sync; user has not yet confirmed this direction.

## Open questions & assumptions

- Does the user want Supabase persistence, or keep browser-local storage for now?
- No specific feature/change requested yet — awaiting direction (fix build, connect DB, or extend modules).
- User-facing language: Mongolian; no explicit global instructions in `.bolt/prompt`.