# GV-0008 — Central native Rust/Slint and `crates/`

| | |
|--|--|
| **Address** | `GV.CX.DV.01.080.010` |
| **Release** | `v26.12.07` |
| **Status** | Design locked — Powerline 2026-12-07. Recorded as [PI-023](../POWERLINE_INPUT.md#pi-023-central-rust-slint-crates) |
| **Owner** | Grounded Rules agent (GR) |
| **Blueprint** | [Docs/ARCHITECTURE.md](../ARCHITECTURE.md) |

Locks Central's live runtime and the product-monorepo `crates/` folder. Host names and catalog `audience` from [PI-021](../POWERLINE_INPUT.md#pi-021-shell-swap-metro-central-pepper) / [GV-0005](GV-0005-hybrid-architecture-lock.md) still stand.

This record does **not** register Voice (`VC`) or area `SP` in the Dewey tables (that is a separate PR), author a Rust reusable workflow, or create `crates/` on disk in this Grounded Rules repo. The Central voice crates will use APP `VC` (Voice) with area `SP` (Speech) when that registration lands.

---

## 1. Locked decisions

| Ref | Decision |
|-----|----------|
| **D1** | **Central is a native Rust app with a Slint UI.** Path `apps/central`, code `CT`. Not Tauri. Not WebKitGTK. Rust is an allowed app language for Central. |
| **D2** | **Top-level `crates/`** sits beside `apps/` and `packages/` in the product monorepo. It holds standalone Rust library and binary crates that are members of a Cargo workspace. Planned examples only: `crates/voice-core` (library) and `crates/voice-server` (binary). Those crates will use APP `VC` (Voice) with area `SP` (Speech); registration is a separate PR. |
| **D3** | **TypeScript remains the default** for Metro, installable packages, leftover shells, and Grounded Rules. Python only when the work needs Python. Do not add Rust inside a TypeScript package to reach native APIs; put that code in Central or in `crates/`. |
| **D4** | **Two runtimes still.** Central native Rust/Slint and Metro offline-first PWA. Do not collapse the two runtimes into one shell. |
| **D5** | **Central native UI is Slint.** That is not a second web component kit. Metro, web packages, and other SubTerra-owned web UI stay on `packages/open-ui` Material 3 tokens. |

---

## 2. Relationship to earlier records

| Record | What still stands | What this record changes |
|--------|-------------------|--------------------------|
| [PI-021](../POWERLINE_INPUT.md#pi-021-shell-swap-metro-central-pepper) | Central is the local hub (`CT`); Metro is the public PWA (`MT`); Pepper is `PR` | Central's runtime is native Rust/Slint, not Tauri |
| [GV-0005](GV-0005-hybrid-architecture-lock.md) D6 | Hold two runtimes; unify packages only | Central runtime is Rust/Slint, not Tauri |
| [GV-0004](GV-0004-enterprise-monorepo.md) C2, C3, C7 | Two runtimes; no Electron/Next; language lock | C2/C3/C7 rewritten 2026-12-07 to this stack |
| Constitution §14 | TypeScript default; Python when needed | Rust allowed for Central and `crates/` |

---

## 3. What this pass does not do

- Register Dewey `VC` (Voice) or area `SP` in APP_REGISTRY / AREA_CODES / the catalog (planned mapping named above; registration is a separate PR)
- Author a Rust reusable workflow (`ci-node.yml` / pnpm / Turbo still do not build Cargo)
- Create the product monorepo or the `crates/` tree on disk here
- Change catalog `audience` machine values
- Fold leftover Blocks / Mailbot / `subterra-shell`
