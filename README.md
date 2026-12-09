# SomaNetworkCore

**The platform kernel of the Soma network** — companies (tenants), module
subscription, the global Roles & Profiles catalog, provisioning and audit.
SomaNetworkCore holds ZERO vertical logic: it answers *"what company is this,
which modules does it use, who may do what?"* — never *how a crop grows*.

One login, routed by principal: SYS ADMIN operates **this** console
(`/core/`); tenant users land in their module console.

---

## Where things live (repository topology)

| Repository | Product | Role |
|---|---|---|
| **somanetworkCore** (this) | SomaNetworkCore | The kernel: companies, `Tenant × Module` assignment, Roles & Profiles + access matrix, provisioning wizard, platform audit |
| [SomaFoodTracking](https://github.com/somatechlat/somaFoodTracking) | SomaFoodTracking | Module — farm-to-fork (farms, crops, traceability, GS1, labs, cannabis, POS) |
| [SomaLogistics](https://github.com/somatechlat/somaLogistics.git) | SomaLogistics | Module — dispatch, cold chain, guía 06 |
| [SomaPos](https://github.com/somatechlat/SomaPos.git) | SomaPos | Module — farm-gate point of sale |
| SomaMarket *(at kickoff)* | SomaMarket | Module — buyer-facing listings |

A **module** is a named product subscribed per company (`Tenant × Module`).
Modules never import each other — they depend on the kernel contract only.

## The kernel contract (`soma-kernel`)

The extraction target is a versioned Python package exposing exactly:

* **Permission vocabulary + role × action matrix** (`access.ACTIONS`,
  `access.MATRIX`, `access.can()`) — deny-by-default, the single enforcement
  point every module calls at its view/command layer.
* **Module manifests** (`modules.MODULE_MANIFESTS`) — the catalog: legal module
  keys and the features that live inside each module. Code is the source of
  truth; unknown keys are refused.
* **Kernel models** — `Tenant`, `TenantModule`, `RoleProfile`,
  `RoleProfileAssignment`, `AuditLog`, `TenantFeature`.
* **Provisioning** — `provision_company()` (RUC-boundary invariant,
  idempotent re-provision, audited) and the company wizard.

Modules add their own tables/migrations and their own consoles, and gate every
mutation through `soma_kernel.access.can()`.

## Status

Phased extraction (owner decision **DEC-L32**, 2026-12-09): the kernel is
currently developed in the SomaFoodTracking monorepo (where the full test
suite lives) and lands here as a snapshot + contract first; the
`soma-kernel` package cut happens when the second module (SomaLogistics)
starts. See `docs/EXTRACTION-PLAN.md`.

Normative platform model: `docs/37_SOMANETWORKCORE_AND_MODULE_PLATFORM.md`.
Decision record: `docs/adr/ADR-SFT-009-network-core-module-platform.md`.

## License

Apache-2.0 (see `LICENSE`). No AI attribution in history: commits are authored
by the project owner's identity only.
