# Architecture Overview

## 1. Zero-Hardcoded Global Directory (`apps/web`)
- Static Next.js 16.5.0 export (`output: "export"`).
- All published benefit listings load dynamically from Supabase `workspace_live_programs` via `apps/web/src/lib/cloud-programs.ts`.
- Individual program pages (`/programs/detail?id=...`) render program metadata, official guidance links, and interactive Go WebAssembly checks without rebuilding or redeploying Next.js.

## 2. Local-First Go WebAssembly Engine (`packages/engine`)
- Evaluates eligibility using three-valued Kleene (`K3`) logic (`eligible`, `ineligible`, `needs_info`, `not_in_force`).
- Citizen answers stay strictly in the browser tab and are never sent to Kenri or Supabase.
- Criterion format: `kind: "require" | "exclude" | "verify"` and `when` expressions (compiled into `kenri.wasm` and validated via `rulepack-lint` + `rulepack-test --mutate`).

## 3. Multi-Role Contribution & Moderation Workspace (`/workspace`)
- **Roles:** `user` (Member), `contributor`, `moderator`, `reviewer`, `admin`, `master_admin` enforced by PostgreSQL Row-Level Security (`supabase/migrations/`).
- **4 Scheme Creation Methods:**
  1. Single Form + Interactive Eligibility Rules Builder (`workspace_save_spec`)
  2. Bulk CSV / JSON Upload (`workspace_bulk_submit`, up to 200 items per batch)
  3. Official URL / Text Metadata Extractor (supports global `.gov`, `.gov.in`, `.europa.eu`, `.gc.ca`, `.gov.au`, `.gov.sg`, `.gov.za`, `.gov.uk`, etc.)
  4. Browser-Memory BYOK AI Assistant (Gemini, OpenAI, or Anthropic — API key kept in React memory only, never persisted to disk or sent to Kenri)
