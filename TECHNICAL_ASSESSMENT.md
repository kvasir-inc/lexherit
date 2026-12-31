# LexHerit — Technical Assessment

**IT Architect Feasibility Score: 7.8/10** (vs ExitPass 6.5/10)

## Why More Feasible Than ExitPass

The core is a **deterministic rules engine**:
- Choice-of-law detection (Art. 22, Regulation 650/2012)
- Per-jurisdiction formality logic
- Template assembly

**Testable, auditable, no money movement, no marketplace liquidity problem.** Subscription revenue from month ~5.

## Critical Design Constraint (Verified)

> **Regulation 650/2012 applies in 25 member states (not DK/IE), but Art. 27 keeps will formalities under national law — no member state recognizes a fully digital will.**

The platform must generate *formality-correct drafts* + route to notarial/holograph execution. This is a constraint, not a blocker — and notaries double as the moat.

## Recommended Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | Next.js | Multilingual (top 6 languages at MVP) |
| Backend | NestJS | API, rules engine |
| Rules engine | Deterministic (code-as-rules) | Choice-of-law, formality logic — CI-tested like code |
| Jurisdiction packs | Versioned content | Legal templates as code, CI-validated |
| Database | PostgreSQL + JSONB | Multi-tenant core |
| Vault | Object-lock + HSM envelope encryption | Document storage |
| Credentials tier | Optional zero-knowledge | Digital legacy (client-side encryption) |
| Archiving | eIDAS 2.0 qualified electronic archiving | 30-year retention |
| Signatures | QTSP for QES | Where electronic form is accepted |
| Hosting | EU regions only | GDPR compliance |

## Architecture Principles

### Jurisdiction Packs as Code
- Legal templates versioned in-repo
- CI-tested (formality validation, citation checks)
- Standing citation watch before every release
- Edition-agnostic discipline (like AccessProof C5 pattern)

### Vault Security
- Object-lock (WORM) for document integrity
- HSM envelope encryption
- Optional zero-knowledge tier for credentials
- EU hosting only
- Breach would be existential → security posture from day one

### Notary Routing
- Integration with notary chambers (CNUE)
- National wills registries (German Zentrales Testamentsregister, French FCDDV)
- Appointment coordination workflow
- eID/EUDI wallet integration

## Integration Requirements

| Integration | Purpose | Complexity |
|---|---|---|
| Notary chambers (CNUE) | Routing, appointments | Medium |
| National wills registries | Registration | Medium |
| eID/EUDI wallet | Identity verification | Medium |
| QTSP (e-signatures) | Qualified signatures | Low (API) |
| Death registries | Trigger monitoring | High (fragmented — needs fallback) |
| Bank/insurer APIs | B2B2C white-label | Medium |

## Security & Compliance

- **GDPR:** EU hosting, data minimization, DPIA required, DPO
- **eIDAS 2.0:** Qualified electronic archiving for 30-year retention
- **UPL boundary:** "Not legal advice" discipline; lawyer-reviewed templates; notary closes
- **Audit trail:** Immutable logging for all document actions
- **Zero-knowledge option:** Client-side encryption for sensitive credentials

## Development Timeline

| Phase | Duration | Deliverable |
|---|---|---|
| MVP | 6-8 months | DE/FR/NL corridors, top 6 languages, vault, notary routing |
| B2B API | Year 2 | White-label for banks/insurers |
| Expansion | Year 2-3 | Additional corridors, languages |

## Main Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Formality fragmentation | Refuse to generate outside covered jurisdictions; expand corridor-by-corridor |
| Legal content maintenance | Versioned packs as code; fractional notaries per corridor; CI citation watch |
| Vault as breach target | Object-lock, HSM, zero-knowledge option; security-first from day one |
| Death registry fragmentation | Fallback workflows; manual triggers; partner integrations where available |

## Shared Engine with ExitPass

Per tech assessment §2.3, LexHerit's engine is a **shared ExitPass component**:
- Multi-tenant EU SaaS skeleton
- Versioned jurisdiction-pack document engine
- Multilingual legal content ops
- Notary routing infrastructure
- Audit ledger patterns

**This is why the wargame consensus is "LexHerit first, ExitPass on proven engine"** — the technical architecture literally supports the sequencing.

## Feasibility Score Breakdown

| Factor | Score | Notes |
|---|---|---|
| Core logic | 9/10 | Deterministic rules engine, highly testable |
| Integrations | 7/10 | Notary/registries medium complexity |
| Security | 7/10 | Vault is breach target but solvable |
| Regulatory | 8/10 | No licence needed (behind notaries) |
| Time to MVP | 8/10 | 6-8 months vs 12-15 for ExitPass |
| **Overall** | **7.8/10** | Clearly more feasible than ExitPass (6.5/10) |