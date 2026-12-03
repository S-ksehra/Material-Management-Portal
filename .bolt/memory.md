# Project memory

## Product intent & audience

- BOM (Bill of Materials) calculation application for manufacturing/production planning.
- Primary page: "Calculate BOM" (component: `CalculateScreen`).
- Users interact with raw materials data, tables, filters, dropdowns, and preview sections to compute or review BOM data.
- Stage-wise PDF printing is a key feature: users can print all stages or select specific stages (one, multiple, or all) before generating the PDF.
- On-screen stage preview added so users can view stage details without downloading/printing.

## Brand personality & voice

- Professional, utilitarian tool UI — functionality-first.
- No marketing language; labels and data presentation are the focus.

## Visual design & UX direction

- Stack: Vite + React + Tailwind CSS (utility-class styling inline).
- Layout: card-based sections with headings, filter inputs, data tables, dropdowns, preview areas, and modal dialogs.
- Compact, information-dense aesthetic strongly preferred — repeatedly requested reductions in whitespace, padding, font sizes, and row heights while preserving readability.
- Modal pattern used for stage viewer and stage selection panel.
- Responsive layout required across screen sizes.
- PDF stage layout is compact: small font sizes; 4-column header; Output Product cell gets wider share of space; Output UOM & Target Output cells deliberately compact; BOM/Reference uses full available width without empty filler cells; Daily/Shift-wise Production table rows reduced to a fixed equal height (all rows same height); stages continue on the same page when space allows. Theme colors preserved.

## Decisions, constraints & rationale

- PDF orientation changed from landscape to **Portrait A4** (latest decision, supersedes earlier landscape setting).
- Optimization scope: visual spacing/sizing only — existing functionality must remain unchanged; user prioritizes density without behavioral changes.
- Rationale: page and PDF had excessive whitespace; compacting improves information density.
- `exporters.ts` contains PDF/print logic; `printStageWise` refactored to extract a reusable stage data builder.
- Stage selection is keyed by stage name (not stage ID/index) — selecting a name selects all stages sharing that name.
- Existing "Print Stage wise" button preserved (prints all stages); "Stage Filter" button added alongside for selective printing/preview.
- Stage data per page includes: customer, BOM reference, output product, target output, planned materials table.
- Build verification done after each edit pass; JSX syntax errors from className merging were caught and fixed before.
- User communicates in Hinglish; mixes Hindi/English — respond in the user's language.

## Open questions & assumptions

- Assumes Tailwind utility classes are the primary styling mechanism throughout the app.
- Design system / shared component library presence unknown — spacing changes may be one-off per component.
- Color palette, typography stack, and spacing tokens not yet documented.
- Other screens/pages in the app are unexplored; may need similar compactness passes.
- Stage selection by name may be ambiguous with duplicate stage names — no disambiguation UI yet.
- Stage filtering for "other relevant sections" beyond Calculate BOM requested but not implemented; target sections unspecified.