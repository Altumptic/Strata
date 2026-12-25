# Strata — the Altumptic Product Security Baseline (PSB)

The standard every Altumptic product ships against and every Altumptic audit follows. Named after the brand's mark: layers you can check, one under another.

**Strata 1.1 is final and in force** (from 10 December 2026). **Strata 1.2 is open as a public draft** (25 December 2026) for comments; no product claims 1.2 yet.

*Renamed from `Altumptic-Product-Security-Baseline-PSB` to `Strata` on 25 December 2026.*

## Documents

| Document | Status | What it holds |
|---|---|---|
| [`STRATA.md`](STRATA.md) | **1.1 · final (in force)** | The core: principles P1 to P6, classes A to E, cryptography, release artefacts, labels, disclosure, the crosswalk to general standards (§10), how to claim Strata (§15) and the versions of Strata (§16) |
| [`STRATA-VERSIONS.md`](STRATA-VERSIONS.md) | **1.1 · final (in force)** | Versions and releases: numbering, channels, the Stable gate, the release process, support windows, withdrawals, templates |
| [`STRATA-1.2-DRAFT.md`](STRATA-1.2-DRAFT.md) | **1.2 · public draft** | 38 numbered rules with how to check each one, 11 of them new (immutable releases, isolated builds, 7-day dependency cooldown, passkeys, post-quantum key exchange, AI guardrails, 24-hour active-exploitation warnings, continuity), plus the list of where Altumptic's own products would fail it today |

`STRATA.md` and `STRATA-VERSIONS.md` are written in English and Ukrainian. Changes to Strata are versioned and owned by the founder (§13).

## Public pages

- Standards overview (ALT-65): https://altumptic.com/standards
- Strata 1.2 public draft: https://altumptic.com/docs/strata-1-2
- Security audits (ALT-118): https://altumptic.com/audits
- Vulnerability disclosure policy (ALT-03): https://altumptic.com/security

## Claiming and reusing Strata

- **How a product claims it:** “Built to Strata 1.1, class B, self-assessed on 2026-12-10”, linked to the product's own assessment (`STRATA.md` §15). Labels such as `PSB-A` to `PSB-E`, `SIGNED`, `ATTESTED` and `SBOM` keep their names.
- **Reusing the rules:** you may use Strata for your own project. Say “based on Strata” and link to https://altumptic.com/standards or this repository; “Built to Strata” is for products that publish an assessment.
- **What it is not:** a certification. Strata follows NIST SSDF, SLSA, ISO/IEC 29147 and 30111, Semantic Versioning, OWASP Top 10 for LLM/Agentic Applications, NIST IR 8547 and the EU Cyber Resilience Act where they apply, but meeting Strata does not certify compliance with any of them.

## Feedback and security contact

- Comments on Strata 1.2 (include the rule number, e.g. `REL-8`): open a GitHub issue in this repository or write to `contact@altumptic.com`.
- Vulnerability reports: `security@altumptic.com` (PGP key and scope at https://altumptic.com/security).
