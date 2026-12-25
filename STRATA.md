# Strata 1.2: Altumptic Product Security Baseline (PSB)

> **EN:** **Version 1.2 · final · adopted 25 December 2026 · in force from 1 January 2027.** One unified, self-contained standard for both security and organisational structure: **45 numbered, checkable rules** across 10 domains. **Strata 1.1** ([`STRATA-1.1.md`](STRATA-1.1.md)) remains in force until **31 December 2026**. Web version: https://altumptic.com/docs/strata-1-2.
>
> **UK:** **Версія 1.2 · остаточна · прийнята 25 грудня 2026 · набуває чинності з 1 січня 2027.** Єдиний цілісний стандарт безпеки та максимальної організованості структури: **45 нумерованих правил із перевірками** у 10 розділах. **Strata 1.1** ([`STRATA-1.1.md`](STRATA-1.1.md)) залишається чинною до **31 грудня 2026**. Вебверсія: https://altumptic.com/docs/strata-1-2.

**Companion document / Супутній документ:** [`STRATA-VERSIONS.md`](STRATA-VERSIONS.md) (detailed release templates, support tables and withdrawal procedures).  
**Wording / Формулювання:** `MUST`, `SHOULD` and `MAY` are used as in RFC 2119 and RFC 8174.  
**Applies to / Застосування:** all software and services under the Altumptic / LVS mark — open-source tools, hosted SaaS, CLIs, desktop/mobile binaries, websites and audits (https://altumptic.com/audits, ALT-118).

---

## 0. Six non-negotiable principles / Шість принципів

| # | EN | UK |
|---|---|---|
| **P1** | **Open by default** — Cryptography, protocols and critical paths are open or reproducible. Obscurity is not a control. | **Відкрито за замовчуванням** — Криптографія, протоколи й критичні шляхи відкриті або відтворювані. |
| **P2** | **Least data** — Collect nothing the product can work without. Telemetry is opt-in or absent; keys and secrets never leave for analytics. | **Мінімум даних** — Без телеметрії за замовчуванням; ключі й секрети ніколи не йдуть для аналітики. |
| **P3** | **Prove, don't claim** — Every strong claim needs a verifiable artefact: signature, attestation, SBOM, test or public design note. | **Доводь, а не заявляй** — Сильне твердження потребує артефакту: підпису, атестації, SBOM, тесту чи нотатки. |
| **P4** | **Fail closed** — If a security control cannot run (Tor down, bad signature, missing secret), the action stops instead of going around it. | **Fail closed** — Якщо захист не працює, дія зупиняється, а не йде в обхід. |
| **P5** | **Authorised scope only** — No product or feature encourages unauthorised access. Research follows the disclosure policy and clear scope. | **Лише дозволений обсяг** — Жодної допомоги несанкціонованому доступу; дослідження за політикою розкриття. |
| **P6** | **Name the limits** — Known limits and “not audited yet” sit next to the features, not buried after launch. | **Називай межі** — Відомі обмеження й «не аудитовано» стоять поруч із функціями. |

## 1. Product classes / Класи продуктів

| Class | Meaning (EN) | Altumptic examples |
|---|---|---|
| **A** | Custody / keys — wallets and anything holding user keys | Noro |
| **B** | Security ops / infrastructure — SOC consoles, monitoring, edge | Glinko |
| **C** | Local-first tooling — reversing, analysers, offline tools with no account | Terrako |
| **D** | Content / docs / websites — static sites, docs, standards | altumptic.com |
| **E** | Accounted SaaS — hosted dashboards, multi-tenant services | Skytropic |

---

## 2. Unified structure and organisation / Єдина структура та організація (`ORG`)

Every product, repository, document and release belongs to one clear structure anchored in the parent website (`altumptic.com`) and the parent GitHub organisation (`github.com/Altumptic`).

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **ORG-1** `[NEW]` | MUST | All | Every product belongs to one parent organisation (`github.com/Altumptic`), is indexed on the parent website (`altumptic.com`) with a permanent `ALT-NN` identifier, uses one canonical name everywhere, and lists official channels only on the parent site. | Open the product page on `altumptic.com`, verify its `ALT-NN` entry in `/research` or `/sitemap`, and confirm its repository sits under `github.com/Altumptic`. |
| **ORG-2** `[NEW]` | MUST | A, B, C and E | Every open product repository uses the same standard file layout (`README.md`, `SECURITY.md`, `CHANGELOG.md`, licence, verify guide, and `docs/PSB.md` or `docs/compliance/`) so every claim and proof lives in a predictable place. | Open the repository root and confirm each file exists and links to the current release. |
| **ORG-3** `[NEW]` | MUST | All | One source of truth: the git tag drives version numbers everywhere; data, config and API formats carry explicit version numbers and migrate automatically with a backup first; pages, READMEs and release notes never contradict one another. | Compare the latest git tag, release page, `--version`/About output, README and `altumptic.com` product page. |
| **ORG-4** `[NEW]` | MUST | All | Unified operations: one release Definition of Done, one vulnerability entry point (`security@altumptic.com` + `/.well-known/security.txt`), one written exception rule with hard expiry dates (`DOC-4`), and one continuity map anchored in the parent website and parent GitHub organisation. | Verify `SECURITY.md` points to `altumptic.com/security`, `/.well-known/security.txt` is valid, and `altumptic.com/security#continuity` is current. |

## 3. Releases / Релізи (`REL`)

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **REL-1** | MUST | A, B, C and E | Every program and archive we publish is on a list of checksums, and that list is signed. | Next to the downloaded file run `sha256sum -c SHA256SUMS --ignore-missing`, then the signature command on the product's verify page. Noro's list has the version in its name. The public key or signer identity is at a fixed address. |
| **REL-2** | MUST | A, B, C, and E for downloads | Every download carries a record of which code and which build produced it, wherever the platform allows it. | Run `gh attestation verify <file> --repo <owner/repo> --format json` and read `sourceRepositoryDigest`: it is the commit the file was built from. |
| **REL-3** | MUST | A, B, C, and E for downloads | Every release includes a list of the software inside it (an SBOM). | Open the CycloneDX or SPDX file attached to the release, or scan it with `grype sbom:<file>`. |
| **REL-4** | MUST | A, B, C and E | Versions follow Semantic Versioning, a version has one number everywhere, and a beta is never offered to people on a stable version. | Compare the tag, file names, `--version` or About screen, README and product page. The build fails if they differ, every release has a date, and on GitHub a beta is marked Pre-release and never Latest. |
| **REL-5** | MUST | A, B, C and E | “Stable” means the files verify, data formats are frozen and migration-tested, no Critical or High issue is open, and a release candidate was public first (at least 14 days major, 7 minor, 24 hours patch). **Urgent release exception:** an urgent security fix or a critical data-loss/outage fix may ship without a pre-release or soak window if the release notes explicitly state why it skipped pre-release, list what was tested instead, and all release artefacts (`REL-1` to `REL-3`) still verify. | Compare the dates of the last release candidate and the stable release (14 d major / 7 d minor / 24 h patch). If shipped without a pre-release, check that the release notes carry the urgent reason, substitute tests, and verified checksums/signature/attestation/SBOM. |
| **REL-6** | MUST | A, B, C, and E for downloads | Releases are built and signed by an automatic build that anyone can read, from a signed tag, never uploaded by hand. | Open the workflow run behind the release. In a clone, run `git -c gpg.ssh.allowedSignersFile=<key file> tag -v <tag>`. For Noro the key file is `keys/allowed_signers` in the repository. |
| **REL-7** | MUST | A, B, C and E | A published release is never changed or deleted; a bad one is withdrawn with a notice, the reason and its replacement. | Compare the changelog with the release page: every published version is still there. A number that was skipped is explained in the changelog. |
| **REL-8** `[NEW]` | MUST | A, B, C, and E for downloads | The platform locks each new release, so nobody can swap its files or move its tag, including us. | The release page on GitHub says Immutable, and `gh release verify <tag> --repo <owner/repo>` passes (GitHub CLI 2.81 or later). |
| **REL-9** `[NEW]` | MUST | A, B, C, and E for downloads | The release build runs apart from outside code: no shared cache, no code from strangers' pull requests, and no more rights than each job needs. | Read the jobs that build a release: none restores a cache, `pull_request_target` never runs outside code, and only the signing and publishing jobs have write rights or `id-token: write`. |

## 4. Accounts and dependencies / Акаунти й залежності (`SUP`, `DEP`)

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **SUP-1** | MUST | A, B and C | Release builds sign in with keys that expire when the job ends, not with stored ones, wherever the platform allows it. | The workflow uses `id-token: write` (OIDC, trusted publishing). Any stored key that remains, such as a Windows or Android signing key, is named in the product's assessment with the reason. |
| **SUP-2** | SHOULD | All | A second person reviews security changes; while there is only one maintainer, the product says so. | The product's assessment says how many people review changes, and each change in an open repository is a pull request with its checks visible. |
| **SUP-3** `[NEW]` | MUST | All | Every account that can ship code, publish a page or change our domain signs in with a passkey or a hardware key, and so does the mailbox that can reset them. | Open [altumptic.com/security#accounts](https://altumptic.com/security#accounts): a dated table names each kind of account, how it signs in and what fallback is left on. An outsider cannot test this directly, so the table says it is the owner's word. |
| **DEP-1** | MUST | All | Dependencies are pinned to exact versions and checked for known flaws in every build, and a Critical flaw stops the release. | Open the lock file and the audit step in the build. Outside build actions are pinned to a full commit, and accepted advisories are listed with an end date. Closed products and this website quote these settings in their assessment. |
| **DEP-2** `[NEW]` | MUST | All | New versions of dependencies wait seven days before we use them, unless they fix a security flaw, and install scripts stay off unless we listed them, wherever the package manager can do that. | Look for `min-release-age=7` in `.npmrc` (npm 11.10 or later) or a 7-day `cooldown` in `dependabot.yml`, and for `allowScripts` in `package.json` (npm 11.16 or later) or `npm ci --ignore-scripts` in the build. |

## 5. Cryptography / Криптографія (`CRY`)

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **CRY-1** | MUST | All | Only algorithms on the Strata list are used, except where an outside system such as a blockchain demands another, and the product names each of those. Connections use TLS 1.3, or 1.2 at the very least. | Compare the product's cryptography table with the list below. For a site, run `openssl s_client -tls1_1 -cipher 'DEFAULT@SECLEVEL=0' -connect altumptic.com:443`: it must end with the alert “protocol version”. |
| **CRY-2** `[NEW]` | MUST | D and E | Our websites and hosted services use a key exchange designed to resist quantum computers too, with every browser that supports it. | Open `altumptic.com/cdn-cgi/trace` in a current browser and look for `kex=X25519MLKEM768`. This shows the connection from you to Cloudflare, our host. |
| **CRY-3** `[NEW]` | MUST | A, B, C and E | Each product lists where it depends on RSA or elliptic curves, and what has to happen before each one is replaced. | The cryptography table in the product's security notes has a post-quantum column with no empty rows. Where someone else must move first, such as a blockchain, it says who. |

| Purpose | Allowed | Not allowed |
|---|---|---|
| Key exchange | X25519MLKEM768 (preferred), X25519; P-256 only with a reason | RSA key transport, static Diffie-Hellman |
| Signatures | Ed25519; ML-DSA; SLH-DSA; ECDSA P-256, or RSA of 2048 bits or more, only with a reason | RSA under 2048 bits, DSA |
| Encryption | AES-256-GCM, ChaCha20-Poly1305 | AES-ECB, CBC without HMAC, RC4, 3DES |
| Hash | SHA-256, SHA-512, BLAKE2/3 | MD5 and SHA-1 for security |
| Passwords and keys | Argon2id (preferred), scrypt, HKDF-SHA256 | Weak PBKDF2 as the only password protection |
| Transport | TLS 1.3 (1.2 at minimum, modern suites) | SSL, TLS 1.0 and 1.1 |

## 6. Hardened surfaces, architecture and backups / Поверхні, архітектура й резервні копії (`ARC`)

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **ARC-1** | MUST | D and E | Web interfaces enforce strict CSP (no `eval`, no unverified remote scripts), HSTS, clickjacking protection (`X-Frame-Options: DENY` / `frame-ancestors 'none'`), and hardened cookies (`Secure; HttpOnly; SameSite`) where cookies exist. | Run `curl -sI https://altumptic.com/` (or the service URL) and inspect security headers. |
| **ARC-2** | MUST | B and E | Network APIs use short-lived or scoped tokens, rate limiting on authentication and public endpoints, and versioned routes with at least a 90-day migration window for breaking security changes (shorter only when the old behaviour is itself the vulnerability). | Test an unauthenticated call (must return 401/403), inspect rate-limit behaviour and API version docs. |
| **ARC-3** | MUST | A, B, C and E | Trust boundaries are documented; signing/crypto paths are separated from network paths; sensitive data is encrypted at rest; migrations write a backup first and state whether downgrade is supported. | Open the product's trust-boundary note and migration/backup tests named in its assessment. |

## 7. Your data and how the product behaves / Дані та поведінка продукту (`DAT`, `DES`)

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **DAT-1** | MUST | All | The product keeps only what it needs, sends no usage data unless you agree, never sends keys or secrets for analytics, and lets you erase what it stores. | The docs list what is stored, which permissions are asked and every server contacted. Watch the network on a fresh install, and use the erase option. |
| **DES-1** | MUST | All | If a protection cannot run, the action it protects stops instead of going ahead without it. | Run the tests the assessment names, for example: Tor is down, an update has a bad signature, a password or key is missing. |
| **DES-2** | MUST | A | Your keys are made on your device and leave it only when you back them up yourself, never through a log or a crash report. | Read the key section of the wallet's security notes and run the tests it names. |
| **DES-3** | MUST | E | One customer can never read or change another customer's data. | Create two accounts of your own and try to open one's data from the other. The [disclosure policy](https://altumptic.com/security) allows this test. |
| **DES-4** | MUST | All | No product or feature encourages getting into systems without permission. | The docs state what the product is for and what it will not do. Research follows the scope and disclosure rules on the [security page](https://altumptic.com/security). |
| **DES-5** | MUST | A, B, C and E | An update is installed only after its signature has been checked, and a stable release is never a debug build. | Run the update tests the assessment names: an unsigned file and a file signed by someone else are both refused. A product with no automatic update says so. |
| **DES-6** | MUST | A, B, C and E | Files, addresses and network answers from outside are treated as hostile, and tests prove that broken ones are refused. | Open the tests named in the assessment and run them. |

## 8. AI features / Функції ШІ (`AI`)

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **AI-1** `[NEW]` | MUST | A, B, C and E, where a product has AI | An AI feature is off until you turn it on, and changes your files or systems only after you say yes. | On a fresh install the feature is off and the settings say what it sends and to whom. A named test hides an instruction in a file and shows that nothing changes. |
| **AI-2** `[NEW]` | MUST | B, C and E, where a product has an MCP server | An MCP server lists every tool it offers. One that is reachable over a network accepts only keys made for it, each with the fewest rights it needs. | Compare the tool list in the docs with the server's own `tools/list` answer. A hosted server must answer 401 to a request with no key or with a made-up one; never send it a real key from another service. |

## 9. When something is wrong / Коли щось іде не так (`VUL`)

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **VUL-1** | MUST | All | Anyone can report a flaw in private, and we acknowledge receipt within 72 hours (target; up to 3 business days on weekends and public holidays, and within 24 hours when active exploitation is reported). | Open [security.txt](https://altumptic.com/.well-known/security.txt) and [altumptic.com/security#promise-title](https://altumptic.com/security#promise-title): it has a contact, a PGP key, a policy link and an Expires date that has not passed. |
| **VUL-2** | SHOULD | All | A Critical flaw gets a notice within 72 hours and a fix within 7 days; a High one within 7 and 30 days; a Medium one a fix within 90 days. | Compare the report, notice and fix dates in the advisory. These are targets, and a missed one is stated in the release notes. |
| **VUL-3** | MUST | All | No security fix is silent: the notes give the flaw's identifier, who is affected and the version that fixes it, on a line of its own. | Read the security lines in the release notes and match them to the published advisories. |
| **VUL-4** | MUST | A, B, C and E | Each product says which versions still get fixes, with real end dates. | Open the table in `SECURITY.md` and on the product page: at least 90 days for the previous minor version, 6 months for the previous major, 12 months for class A. Betas, and early versions numbered 0.y.z, get fixes only in the newest release. |
| **VUL-5** `[NEW]` | MUST | All | If attackers already use a flaw in our product, we publish a warning and what to do about it within 24 hours of learning it, details within 72 hours and a full account within 14 days of the fix. | The warning is on the product page and in the repository's advisories. It carries four dates to compare: when we learned, when we warned, when it was fixed and when the full account appeared. The first is our word. |

## 10. Continuity / Безперервність (`CON`)

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **CON-1** `[NEW]` | MUST | All | A public page anchored in the parent website and parent GitHub organisation says whether someone can take over if the maintainer is gone, what they could reach, and what you should do meanwhile. | Open [altumptic.com/security#continuity](https://altumptic.com/security#continuity): it says there is a successor, or plainly that there is none yet, links the parent GitHub organisation (`github.com/Altumptic`), and was reviewed within the last year. |
| **CON-2** `[NEW]` | MUST | A, B, C and E | An open product can be built and used without the lab, and a hosted one lets you take your data with you. | Follow the build steps on a clean computer. For a hosted service, press Export and open the file. |

## 11. Claims, exceptions and evidence / Заяви, винятки та докази (`DOC`)

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **DOC-1** | MUST | All | The cryptography, the protocols and the critical parts are open to read or can be rebuilt, and a closed service says which parts are closed. Secrecy never counts as protection. | Open the public repository and its licence. For a closed service, the product page lists the closed parts and the design notes say how data is protected. |
| **DOC-2** | MUST | All | Known limits, including “not audited yet”, stand next to the features from the first release. | The product page has a known-limits list and an AUDIT label; classes A, B and E also link a threat model. |
| **DOC-3** | MUST | A, B, C and E | A label appears only after its proof has passed, links to the file, test or command behind it, and is removed when the proof fails. | Click any label on the README or product page and run what it points to. |
| **DOC-4** | MUST | A, B, C and E | A claim to Strata names the version, class, date and reviewer (e.g. “Built to Strata 1.2, class B, self-assessed on 2027-01-01”). A missed `SHOULD` requires a written exception with an expiry date. A temporary exception to a `MUST` is allowed only in writing in the product's assessment with four items — rule ID, reason, compensating control, and hard expiry date (maximum 90 days, no silent renewal) — and is **never** allowed for core non-negotiables (`DES-1`, `DES-2`, `DES-4`, `VUL-3`, `DOC-5`). An expired exception automatically withdraws the claim. | Open the assessment behind the claim: “audited” needs a linked independent report, and every exception shows its four fields and an expiry date that has not passed. |
| **DOC-5** | MUST | All | Our pages never describe unreleased work as finished, name the exact algorithms, and never say “military-grade”, “unhackable” or “100% anonymous”. | Search the site and the README for those words and for “AI-secured”: they appear only where we list them as forbidden. Compare the feature list with the latest release notes. |

---

## 12. Open gaps before 1 January 2027 / Відкриті прогалини до 1 січня 2027

Status as of **25 December 2026** (three items from the draft — `VUL-1`, `SUP-3` and `CON-1` — are now closed on [altumptic.com/security](https://altumptic.com/security)):

- No release of Noro, Glinko or Terrako is locked as Immutable on GitHub yet (`REL-8`). Glinko's release build still restores a shared cache, and in Noro the compile jobs still share write rights with release publishing (`REL-9`).
- Release tags of Glinko and Terrako are not signed (`REL-6`).
- Past releases before 1.2 (Glinko 3.10.0, Noro 4.10.0–4.10.2) shipped without full RC soak windows (`REL-5`); future non-urgent releases from 1 January 2027 follow `REL-5`.
- Noro, Glinko and Terrako do not enforce a 7-day dependency cooldown yet (`DEP-2`).
- No product has published its post-quantum RSA/ECC inventory column yet (`CRY-3`).
- Skytropic has no assessment yet, and its CLI package (`skytropic.space/cli/skytropic.tgz`) must be fixed to ship a versioned filename and signed `SHA256SUMS` before claiming Strata 1.2 (`REL-1`, `REL-4`, `ORG-2`).

## 13. What it builds on / На що спирається

Strata borrows from standards everyone already checks against. Meeting it is not a certification against any of them.

| Part | Source |
|---|---|
| Releases and builds | NIST SSDF (SP 800-218) 1.1; SLSA 1.2; the 2026 Minimum Elements for an SBOM; GitHub immutable releases |
| Accounts and dependencies | OpenSSF OSPS Baseline v2026.08.28; NIST SP 800-63B-4 on phishing-resistant sign-in; npm and Dependabot settings for release age |
| Cryptography | FIPS 203, 204 and 205; NIST IR 8547, final since 27 October 2026; RFC 10024 (X25519MLKEM768 in TLS 1.3) |
| Web, API and architecture | OWASP ASVS; NIST SSDF PW.9; strict CSP/HSTS/cookie hardening |
| AI features | OWASP Top 10 for LLM Applications 2026 and for Agentic Applications 2026; the MCP specification of 28 July 2026 and its security best practices |
| Flaws and continuity | ISO/IEC 29147 and 30111; RFC 9116; EU Cyber Resilience Act Article 14 reporting clocks; OpenSSF Best Practices `access_continuity` |

## 14. Brand labels / Бренд-мітки

`PSB-A`–`PSB-E`, `SIGNED`, `ATTESTED`, `SBOM`, `NO-TELEMETRY`, `OPT-IN-TELEMETRY`, `TOR-CAPABLE`, `TOR-DEFAULT`, `FAIL-CLOSED`, `LOCAL-FIRST`, `AUDIT:NONE` / `AUDIT:PLANNED` / `AUDIT:YYYY`, `DISCLOSURE:OK`, plus version labels `EARLY`, `BETA`, `RC`, `STABLE`, `SUPPORTED-UNTIL:YYYY-MM-DD`, `EOL`, `WITHDRAWN` (see [`STRATA-VERSIONS.md`](STRATA-VERSIONS.md) §11).

## 15. Versions of Strata / Версії Strata

| Version | Date | Status & changes |
|---|---|---|
| **1.0** | 11 November 2026 | First public version: principles P1–P6, classes A–E, release artefacts, cryptography, labels (ALT-65). |
| **1.1** | 10 December 2026 | Named Strata (ALT-119); added `STRATA-VERSIONS.md`, crosswalk, claim rules (ALT-122). In force until **31 December 2026** ([`STRATA-1.1.md`](STRATA-1.1.md)). |
| **1.2** | Adopted 25 December 2026 · **in force 1 January 2027** | Unified, self-contained **45-rule structure** across 10 domains: single-parent organisation (`ORG-1`–`ORG-4`), immutable & isolated builds (`REL-8`, `REL-9`), urgent release exception without pre-release (`REL-5`), passkeys (`SUP-3`), 7-day dependency wait (`DEP-2`), post-quantum key exchange & inventory (`CRY-2`, `CRY-3`), web/API/architecture (`ARC-1`–`ARC-3`), AI guardrails (`AI-1`, `AI-2`), 72 h ack & 24 h active-exploitation warning (`VUL-1`, `VUL-5`), continuity (`CON-1`, `CON-2`), and dated 90-day `MUST` exceptions (`DOC-4`). |

*End of Strata 1.2. / Кінець Strata 1.2.*
