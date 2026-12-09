# SomaNetworkCore — Repository Extraction Plan (DEC-L32)

**Document ID:** DEC-L32-EXTRACTION · **Version:** 1.0 · **Date:** 2026-12-09
**Status:** Owner-approved (2026-12-09) · **Decider:** Platform Owner
**Related:** DEC-L29…DEC-L31, SFT-37 (normative), ADR-SFT-009, docs/34 v1.5+

---

## 1. Decision

The platform is organized as **one repository per product**:

* `somanetworkCore` — the kernel (this repository);
* `SomaFoodTracking` — the food module (existing repository);
* `SomaLogistics` / `SomaPOS` / `SomaMarket` — one repository each, created at
  the module's kickoff.

The extraction is **phased**: the kernel is developed in the SomaFoodTracking
monorepo until the cut (single test suite, atomic cross-cutting changes), and
moves here in the two phases below. The trigger for Phase 2 is the start of the
second module (SomaLogistics — announced as imminent).

## 2. Phase 1 — snapshot + contract (this repository, now)

* Kernel code snapshot: `apps/networkcore/`, `apps/core/{access,modules,
  provisioning}.py`, kernel models (`Tenant`, `TenantModule`, `RoleProfile*`,
  `AuditLog`, `TenantFeature`) and the matrix conformance test.
* Normative docs: SFT-37, ADR-SFT-009, this plan.
* The monorepo remains the **system of record** until Phase 2; the snapshot is
  the ownership and design home.

## 3. Phase 2 — `soma-kernel` package (trigger: SomaLogistics kickoff)

* Kernel becomes an installable, versioned package (`soma-kernel`) with
  migrations for kernel tables only.
* SomaFoodTracking drops its in-tree kernel copy and pip-depends on
  `soma-kernel` (same release train until 1.0).
* The conformance suite (docs §6 ↔ `access.MATRIX`) runs in THIS repository
  and gates every kernel release.
* Module repositories consume `soma-kernel` + their own code; they never import
  each other (DEC-L29). Shared vertical services (Odoo bridge, SRI lookup,
  mailer) either move into `soma-kernel`-adjacent shared packages or are
  re-exposed as kernel services — decided per-module at kickoff.

## Module repositories (DEC-L32, 2026-12-09)

| Product | Repository | State |
|---|---|---|
| SomaNetworkCore (kernel) | `https://github.com/somatechlat/somanetworkCore.git` | this repo |
| SomaFoodTracking (food) | `https://github.com/somatechlat/somaFoodTracking.git` | live — Phase 1 monorepo |
| SomaLogistics | `https://github.com/somatechlat/somaLogistics.git` | created — Phase 2 trigger |
| SomaPos | `https://github.com/somatechlat/SomaPos.git` | created (spec + RFP: `docs/24`) |

## 4. Cut line (normative)

The kernel contract is exactly the surface in the README: permission
vocabulary + matrix + `can()`, module manifests, kernel models, provisioning.
Anything vertical (farms, crops, traceability, logistics…) belongs to a module.
R-3 holds across repositories: kernel code performs no tenant-record writes.

## 5. Consequences

* Positive: per-product versioning and release, clear ownership, module teams
  can start without stepping on the kernel.
* Negative (mitigated): cross-repo changes need versioned contract bumps — the
  conformance suite and the manifest catalog are the guardrails; the monorepo
  phase keeps today's velocity until the second module is real.
* History note: commits are authored under the owner's identity only — never
  AI-attributed.
