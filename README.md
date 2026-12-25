# Strata — the Altumptic Product Security Baseline (PSB)

The unified security and structure standard every Altumptic product ships against and every Altumptic audit follows. Named after the brand's mark: layers you can check, one under another.

**Strata 1.2 is the main standard:** adopted **25 December 2026**, **in force from 1 January 2027** (45 numbered, checkable rules in one unified structure). **Strata 1.1** (`STRATA-1.1.md`) remains in force during the transition until **31 December 2026**.

*Renamed from `Altumptic-Product-Security-Baseline-PSB` to `Strata` on 25 December 2026.*

## Documents

| Document | Status | What it holds |
|---|---|---|
| [`STRATA.md`](STRATA.md) | **1.2 · final (in force 1 Jan 2027)** | The unified, self-contained specification: principles P1 to P6, classes A to E, **45 numbered checkable rules** across 10 domains (`ORG`, `REL`, `SUP`, `DEP`, `CRY`, `ARC`, `DAT`, `DES`, `AI`, `VUL`, `CON`, `DOC`), urgent hotfix exceptions, dated `MUST` exceptions, open gaps, crosswalk, and version history |
| [`STRATA-VERSIONS.md`](STRATA-VERSIONS.md) | **1.2 · final (in force 1 Jan 2027)** | Detailed versioning and release procedures: SemVer, channels, Stable gate, urgent hotfix exception, support windows, withdrawals, and release note templates |
| [`STRATA-1.1.md`](STRATA-1.1.md) | **1.1 · archived (in force until 31 Dec 2026)** | The previous version of Strata, kept for reference and active product claims made before 1 January 2027 |

Core documents are written in English and Ukrainian (with Strata 1.2 rule checks in plain English). Changes to Strata are versioned and owned by the founder.

## Public pages

- Standards overview (ALT-65): https://altumptic.com/standards
- Strata 1.2 full web specification: https://altumptic.com/docs/strata-1-2
- Key accounts & continuity: https://altumptic.com/security#accounts and https://altumptic.com/security#continuity
- Security audits (ALT-118): https://altumptic.com/audits
- Vulnerability disclosure policy (ALT-03): https://altumptic.com/security

## Claiming and reusing Strata

- **How a product claims it:** “Built to Strata 1.2, class B, self-assessed on 2027-01-01”, linked to the product's own assessment (`DOC-4`). Labels such as `PSB-A` to `PSB-E`, `SIGNED`, `ATTESTED` and `SBOM` keep their names.
- **Reusing the rules:** you may use Strata for your own project. Say “based on Strata” and link to https://altumptic.com/standards or this repository; “Built to Strata” is for products that publish an assessment.
- **What it is not:** a certification. Strata follows NIST SSDF, SLSA, ISO/IEC 29147 and 30111, Semantic Versioning, OWASP Top 10 for LLM/Agentic Applications, NIST IR 8547 and the EU Cyber Resilience Act where they apply, but meeting Strata does not certify compliance with any of them.

## Feedback and security contact

- Feedback on Strata (include the rule number, e.g. `ORG-2` or `REL-5`): open a GitHub issue in this repository or write to `contact@altumptic.com`.
- Vulnerability reports: `security@altumptic.com` (PGP key, scope and acknowledgement policy at https://altumptic.com/security).
