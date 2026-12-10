# Strata 1.1: Altumptic Product Security Baseline (PSB)

**Name / Назва:** Strata (since 10 December 2026). The standard is called Strata, after the brand's mark; the short form is Strata (PSB). Labels (PSB-A to PSB-E, SIGNED, ATTESTED, ...) do not change.  
**UK:** Стандарт називається Strata, за знаком бренду; коротко Strata (PSB). Мітки (PSB-A…PSB-E, SIGNED, ATTESTED, …) не змінюються.  
**Applies to audits too / Також для аудитів:** independent audits and audits on request follow this standard (altumptic.com/audits, ALT-118). / Незалежні аудити й аудити на запит виконуються за цим стандартом.

**Version / Версія:** 1.1 · **Status / Статус:** final, in force from 10 December 2026 / остаточна, чинна з 10 грудня 2026  
**Documents / Документи:** this file (the core, §0 to §16) and `STRATA-VERSIONS.md` (versions and releases, §14). Public summary: https://altumptic.com/standards (ALT-65).  
**Wording / Формулювання:** MUST, SHOULD and MAY as in RFC 2119 and RFC 8174 (§15). / MUST, SHOULD і MAY у значенні RFC 2119 та RFC 8174 (§15).  
**Applies to / Застосування:** all software under the Altumptic / thefear mark — open-source products, SaaS, CLIs, desktop/mobile binaries, edge platforms, libraries.  
**Purpose / Мета:** one consistent bar of trust, evidence, and security language for every release.

---

## 0. Non-negotiable principles / Принципи (не торгуються)

| # | EN | UK |
|---|----|----|
| P1 | **Open by default** — Cryptography, protocols, and critical paths are open or reproducible. Obscurity is not a control. | **Open by default** — Криптографія, протоколи й критичні шляхи відкриті або відтворювані. «Security through obscurity» не є контролем. |
| P2 | **Least data** — Collect nothing the product can work without. Telemetry is opt-in or absent; user keys/secrets never leave for “analytics”. | **Least data** — Не збираємо те, без чого продукт працює. Телеметрія — opt-in або відсутня; ключі/секрети користувача ніколи не їдуть «для аналітики». |
| P3 | **Prove, don’t claim** — Strong claims (“signed”, “via Tor”, “agentless”) need a verifiable artifact: signature, attestation, SBOM, test, or public design note. | **Prove, don’t claim** — Сильні твердження потребують артефакту: підпис, attestation, SBOM, тест, публічний design note. |
| P4 | **Fail closed** — If a security control cannot run (Tor down, bad signature, missing secret), the operation does **not** bypass it. | **Fail closed** — Якщо контроль не може виконатися — операція **не** йде «в обхід». |
| P5 | **Authorized scope only** — No product/feature encourages unauthorized access. Research tooling follows disclosure policy and clear scope. | **Authorized scope only** — Жоден продукт не заохочує несанкціонований доступ. Research — з політикою disclosure і чітким scope. |
| P6 | **Name the limits** — Known limits and “not audited yet” are published next to features, not buried after launch. | **Name the limits** — Відомі обмеження й «ще не аудитовано» публікуються поруч із фічами. |

---

## 1. Product classes / Класифікація продуктів

| Class / Клас | Examples / Приклади | Level / Рівень |
|---|---|---|
| **A — Custody / keys** | Wallets, KMS-like clients, anything holding user keys | PSB-Full + Key Custody addendum |
| **B — Security ops / infra** | SIEM/SOC, agentless monitoring, WAF/edge, Zero Trust | PSB-Full |
| **C — Local-first tooling** | RE, analyzers, offline tools with no account | PSB-Core + Supply chain |
| **D — Content / marketing / docs** | Sites, docs, status pages | PSB-Lite |
| **E — Accounted SaaS** | Paid dashboards, multi-tenant | PSB-Full + Tenant Isolation addendum |

**UK:** Кожен продукт отримує клас при старті; від нього залежить мінімальний набір контролів.  
**EN:** Every product is assigned a class at kickoff; that class sets the minimum control set.

---

## 2. Cryptography & data protection / Криптографія й захист даних

### 2.1 Allowed algorithms / Дозволений набір (2026+)

| Purpose / Призначення | Allowed / Дозволено | Forbidden / Заборонено |
|---|---|---|
| Symmetric | **AES-256-GCM** or **ChaCha20-Poly1305** | AES-ECB, AES-CBC without HMAC, RC4, 3DES |
| Hash | **SHA-256 / SHA-512**, **BLAKE2/3** where appropriate | MD5, SHA-1 for security |
| KDF | **Argon2id** (preferred) or **scrypt**; HKDF-SHA256 for derivation | Weak PBKDF2 as sole password protection |
| Signatures / asymmetric | **Ed25519**, **X25519**; ECDSA P-256 only with justification | RSA &lt; 2048, DSA |
| Post-quantum (roadmap) | NIST PQC (ML-KEM / ML-DSA) as extra layer or migration plan | Vague “pseudo-PQC” |
| TLS | **TLS 1.3** (min 1.2 with modern suites) | SSL, TLS 1.0/1.1 |

**Brand rule / Правило бренду:** public design notes name concrete primitives — never “military-grade encryption”.  
У публічних design notes називаємо конкретні примітиви, не «військове шифрування».

### 2.2 Keys & secrets / Ключі й секрети

- **EN:** User keys stay on-device or in controlled HSM/KMS; never in logs, crash dumps, analytics, or cleartext support tickets.  
  **UK:** Ключі користувача — на пристрої / у HSM/KMS; ніколи в логах, dumps, analytics, support у відкритому вигляді.
- **EN:** Service secrets in a secret store / scoped env; rotation documented.  
  **UK:** Секрети сервісу — secret store / env з мінімальним scope; ротація задокументована.
- **EN:** Class A: sensitive buffers zeroed after use where the stack allows.  
  **UK:** Клас A: чутливі буфери зануляються після використання.
- **EN:** Backup/export encrypted; recovery path documented and tested.  
  **UK:** Backup/export шифрований; recovery path описаний і протестований.

### 2.3 Data at rest / in transit / Дані в спокої / у русі

| EN | UK |
|----|----|
| **At rest:** encrypt by default for vaults, PII DBs, SaaS volumes. | **At rest:** шифрування за замовчуванням для vaults, БД з PII, томів SaaS. |
| **In transit:** TLS everywhere; Class A may require **Tor (or equivalent) with fail-closed**. | **In transit:** TLS всюди; для класу A — опція/дефолт **Tor або fail-closed tunnel**. |
| **Kill-switch:** if “protected channel only” is on, clearnet is **blocked**, not a fallback. | **Kill-switch:** plaintext/clearnet **блокується**, не «fallback». |

---

## 3. Release authenticity / Автентичність релізів

### 3.1 Required artifacts per release (classes A–C, E)

| Artifact / Артефакт | Requirement / Вимога |
|---|---|
| **Checksums** | `SHA256SUMS` for all binaries/archives |
| **Signed checksums** | Detached sig: **minisign** and/or **Sigstore/cosign** and/or **GPG** (Ed25519). Public key at a stable URL |
| **Provenance** | GitHub **Attestations** / SLSA where the platform allows (`gh attestation verify`) |
| **SBOM** | CycloneDX or SPDX attached to the release |
| **Release notes** | Security-relevant changes called out explicitly |

### 3.2 Platform code signing / Підписи коду платформи

| Platform | Minimum / Мінімум |
|---|---|
| Windows | Authenticode when shipping .exe/.msi; else “unsigned + verify via SHA256+sig” stated clearly |
| Android | APK/AAB signed; fingerprint in docs |
| Linux AppImage/bin | SHA256 + minisign/cosign |
| Containers | cosign-signed image; digest pinned in deploy docs |
| npm/crates/pip | 2FA publish; provenance; no force-publish without review |

### 3.3 Brand labels / Бренд-мітки

Use consistently in README, product pages, and releases:

| Label | EN meaning | UK значення |
|---|---|---|
| `PSB-A` / `PSB-B` / … | Product class from this doc | Клас продукту з цього документа |
| `SIGNED` | Verifiable signature + published key | Перевірюваний підпис + опублікований ключ |
| `ATTESTED` | Build attestation / provenance present | Є build attestation / provenance |
| `SBOM` | SBOM attached to release | SBOM додано до релізу |
| `NO-TELEMETRY` | No outbound analytics by default | Немає outbound analytics за замовчуванням |
| `OPT-IN-TELEMETRY` | Telemetry only after explicit consent | Телеметрія лише після явної згоди |
| `TOR-CAPABLE` / `TOR-DEFAULT` | Tor support; default-on called out separately | Підтримка Tor; default on — окремо |
| `FAIL-CLOSED` | Kill-switch / no clearnet fallback | Kill-switch / без clearnet fallback |
| `LOCAL-FIRST` | Core function does not upload data to us | Core-функція не завантажує дані на наші сервери |
| `AUDIT:NONE` / `AUDIT:PLANNED` / `AUDIT:YYYY` | Independent audit status (honest) | Стан незалежного аудиту (чесно) |
| `DISCLOSURE:OK` | Accepts reports under Altumptic policy | Приймаємо reports за політикою Altumptic |

**Version labels / Мітки версій:** `EARLY`, `BETA`, `RC`, `STABLE`, `SUPPORTED-UNTIL:YYYY-MM-DD`, `EOL`, `WITHDRAWN` are defined in §14 and `STRATA-VERSIONS.md` §11.  
**UK:** Мітки версій описані в §14 та `STRATA-VERSIONS.md` §11.

**Forbidden marketing / Заборонено без мітки:** “military-grade”, “unhackable”, “100% anonymous”, “AI-secured” without substance.

---

## 4. Architecture & reliability / Архітектура й надійність

### 4.1 Trust boundaries

- **EN:** Every product has a trust-boundary diagram (at least in a design note): trusted vs untrusted, where keys live, where the network starts.  
  **UK:** Діаграма trust boundaries: що trusted/untrusted, де ключі, де мережа.
- **EN:** Network layer and crypto/vault layer are separated (signing path ≠ network path).  
  **UK:** Мережевий шар і vault/crypto шар розділені.
- **EN:** Agentless/ops: least privilege on targets; nothing persistent on the host without explicit need.  
  **UK:** Agentless/ops: мінімум прав; нічого постійного на хості без явної потреби.

### 4.2 Safe degradation / Безпечна деградація

| EN | UK |
|----|----|
| Fail closed (P4) | Fail closed (P4) |
| Idempotent deploys; stable verify URLs and signing keys | Оновлення не ламають verify-path |
| Versioned crypto/DB formats; migration tool if needed | Версіоновані формати; tool міграції |
| Honest public status on incidents | Публічний статус при інцидентах |
| Reproducible / hermetic CI where feasible (A–B) | Reproducible builds де можливо (A–B) |

### 4.3 Multi-tenant SaaS (class E)

- **EN:** Tenant isolation at authZ, not only UI. No shared secrets across tenants in logs/storage. Admin impersonation audited and time-boxed. Per-tenant or envelope encryption with clear ownership.  
- **UK:** Ізоляція tenant на authZ. Немає shared secrets у логах. Impersonation — аудитований, time-boxed. Per-tenant / envelope encryption з чітким ownership.

### 4.4 Edge / WAF / CDN

- **EN:** Open cryptography; no proprietary traffic-crypto black box. Default-deny management plane; MFA/WebAuthn for admins. Access logs with retention; no full secrets in cleartext.  
- **UK:** Відкрита криптографія; default-deny management; MFA/WebAuthn; логи з retention без секретів у cleartext.

---

## 5. Hardened surfaces / Hardened-поверхня

### 5.1 Web / SaaS UI

- CSP with default-deny spirit (hashes/nonces over unsafe-inline).  
- Trusted Types where the stack allows.  
- HSTS, `X-Frame-Options: DENY` / `frame-ancestors 'none'`, COOP/COEP per threat model.  
- Cookies: `Secure; HttpOnly; SameSite` as appropriate.  
- No `eval` / remote code from CDN without SRI.

### 5.2 Desktop / mobile

- Minimal OS permissions; each explained in docs.  
- Auto-update only from a signed channel; verify before apply.  
- Debug/backdoor builds never on stable channels.

### 5.3 API

- Short-lived tokens / mTLS / scoped keys.  
- Rate limits + basic anomaly controls on auth endpoints.  
- Versioned APIs; breaking security changes with a migration window.

---

## 6. Privacy / Приватність

| EN | UK |
|----|----|
| Data inventory: what, why, TTL | Інвентар даних: що, навіщо, TTL |
| No silent PII/KYC — only if the product requires it, said on day one | Немає тихого PII/KYC — лише якщо продукт вимагає, сказано одразу |
| Export/delete path for accounted products | Шлях export/delete для акаунтних продуктів |
| Subprocessor list; no default analytics SDKs in classes A/C | Список субпроцесорів; без analytics SDK за замовчуванням у A/C |
| Jurisdiction stated for EU-facing SaaS | Для EU SaaS — де лежать дані |

---

## 7. Secure development lifecycle / SDLC (мінімум)

1. **Threat model** (1–2 pages) before public launch of class A/B/E.  
2. **Dependency policy:** pin versions; audit in CI; critical CVEs block release.  
3. **CI secrets:** OIDC / short-lived; no long-lived tokens in the repo.  
4. **Review:** security-sensitive diffs need a second pair of eyes (or recorded founder sign-off).  
5. **Tests:** negative tests for fail-closed, authZ, untrusted input parsing.  
6. **Release checklist:** §3 artifacts + labels + security.txt / disclosure contacts.

---

## 8. Vulnerability disclosure / Розкриття вразливостей

- Policy: **https://altumptic.com/security** + `/.well-known/security.txt`.  
- Contact: designated security email; PGP key kept current if published.  
- Internal targets: ack within **72h**, severity triage, public fix/mitigation timeline for critical issues in shipped products.  
- Safe harbor for good-faith research within policy.  
- Coordinate via GitHub Security Advisories for OSS.

---

## 9. Public evidence pack / Публічні докази

| Doc | EN | UK |
|-----|----|----|
| Security design notes | Trust model, crypto, network, known limits | Trust model, crypto, мережа, відомі межі |
| Verify guide | Copy-paste verify commands | Команди перевірки підпису/attestation/SBOM |
| Threat / non-goals | What the product does **not** protect | Чого продукт **не** захищає |
| Changelog security | Dedicated lines in releases | Окремі рядки в релізах |

Language: plain English (and Ukrainian when needed) — no corporate fog.  
Мова: plain English (і за потреби українська) — без corporate fog.

---

## 10. Strata and the general standards / Strata і загальні стандарти

**EN:** Strata is the lab's own bar, built from practices the industry already uses. Each part follows or borrows from the standards below. Meeting Strata is **not** a certification against any of them, and it does not replace ISO/IEC 27001 or SOC 2.
**UK:** Strata це власна планка лабораторії, зібрана з практик, які галузь уже використовує. Кожна частина спирається на стандарти нижче. Відповідність Strata **не** є сертифікацією за жодним із них і не замінює ISO/IEC 27001 чи SOC 2.

| Part of Strata / Частина Strata | General standards / Загальні стандарти |
|---|---|
| Release artefacts (§3): checksums, signatures, provenance, SBOM | NIST SP 800-218 (SSDF) PS.2 and PS.3; SLSA v1.0 build track; SBOM in CycloneDX (ECMA-424) or SPDX (ISO/IEC 5962) |
| Secure defaults, least data, fail closed (§0, §5, §6) | NIST SSDF PW.9; OWASP ASVS for web interfaces and APIs |
| Dependencies and supply chain (§3, §7) | NIST SSDF PW.4; SLSA; OpenSSF Scorecard checks |
| Cryptography (§2) | NIST SP 800-57 (key management) and SP 800-131A (algorithm transitions) |
| Vulnerability disclosure and handling (§8) | ISO/IEC 29147 and ISO/IEC 30111; RFC 9116 (security.txt); NIST SSDF RV.1 to RV.3; CVSS for severity |
| Versions, releases and support (§14, `STRATA-VERSIONS.md`) | Semantic Versioning 2.0.0; NIST SSDF PS.3; EU Cyber Resilience Act (Regulation (EU) 2024/2847): in force from 10 December 2024, reporting duties from 11 September 2026, most obligations from 11 December 2027 |
| Governance and exceptions (§12, §13) | Practices in the spirit of ISO/IEC 27001; not a management-system certification |

**EN:** Where a law applies to a product (for example the CRA for a product placed on the EU market commercially), the law prevails over any Strata rule that is weaker, such as a shorter support window.
**UK:** Якщо до продукту застосовується закон (наприклад, CRA для продукту, який комерційно виводять на ринок ЄС), закон має перевагу над будь-яким слабшим правилом Strata, наприклад коротшим вікном підтримки.

External certifications are a separate track; `AUDIT:…` labels stay honest.

---

## 11. Release Definition of Done / Чекліст релізу

- [ ] PSB class assigned; labels updated on README/site  
- [ ] Crypto per §2; no deprecated primitives on new paths  
- [ ] SHA256SUMS + signature + (where possible) attestation + SBOM  
- [ ] Verify guide works on a clean machine  
- [ ] Fail-closed behavior covered by test or written protocol  
- [ ] No new telemetry without opt-in  
- [ ] Limits / audit status updated  
- [ ] security.txt / disclosure contacts valid  
- [ ] Product page / docs do not lie about version or capabilities  
- [ ] Version identical in tag, title, file names, package metadata, `--version`, About, README and product page; channel and status word match; Stable gate ticked, or the release is clearly a pre-release (§14)  
- [ ] Supported-versions table and end-of-life dates current; release notes list every security fix with an identifier (§14)  

---

## 12. Exceptions / Винятки

**EN:** Temporary deviations only in writing (issue/ADR): what, why, until when, compensating control. An exception without an expiry date is a brand violation.  
**UK:** Тимчасові відхилення — лише письмово: що, чому, до якої дати, компенсаційний контроль. Виняток без дати згоряння = порушення бренду.

---

## 13. Ownership / Власність

| Role | Responsibility |
|---|---|
| **PSB Owner** | Founder / Head of Lab — standard changes |
| **Product lead** | Class, labels, checklist on each release |
| **Release engineer** | Signatures, SBOM, attestations in CI |

Strata changes are versioned (1.1, 1.2…). Tightening that breaks existing majors gets a grace period. The numbering rules and the grace period are in `STRATA-VERSIONS.md` §13; every version is listed in §16.

---

## 14. Versions and releases / Версії та релізи (Strata 1.1)

**EN:** A version number is a claim (P3). Full rules, templates and checklists: **`STRATA-VERSIONS.md`**.  
**UK:** Номер версії це твердження (P3). Повні правила, шаблони й чеклісти: **`STRATA-VERSIONS.md`**.

| Topic / Тема | Rule in short / Правило коротко | Details |
|---|---|---|
| Numbers / Номери | SemVer 2.0.0; tags `vX.Y.Z`, `-alpha.N`, `-beta.N`, `-rc.N`; one truth, shown everywhere / SemVer 2.0.0; одна правда в усіх місцях | VERSIONING §1 |
| Channels / Канали | Dev, Beta, RC, Stable, Early; stable users never get a pre-release / стабільні користувачі ніколи не отримують pre-release | §2 |
| Stable gate / Гейт | Stable means artifacts verify, formats frozen, no open Critical or High, an RC soaked / Stable: артефакти перевіряються, формати заморожені, немає відкритих Critical чи High, RC пройшов випробування | §3 |
| Process / Процес | Scope, freeze, pre-release, soak, gate, publish by CI, announce, watch 72 h / Scope, freeze, pre-release, soak, gate, публікація CI, анонс, нагляд 72 год | §4 |
| Notes / Нотатки | Dated; every security fix named with an identifier; no silent fixes / з датою; кожне виправлення безпеки з ідентифікатором; без тихих виправлень | §5 |
| Support / Підтримка | Latest MINOR full; previous MINOR 90 days; previous MAJOR 6 months (class A 12); severity targets / останній MINOR повна; попередній MINOR 90 днів; попередній MAJOR 6 місяців (клас A 12); цілі за серйозністю | §6 |
| Updates / Оновлення | Signed channel, fail closed, no telemetry, rollback needs an explicit action / підписаний канал, fail closed, без телеметрії, відкат лише за явною дією | §7 |
| Formats / Формати | Versioned, auto-migrated with backup, downgrade stated / версіоновані, автоміграція з резервною копією, пониження оголошено | §8 |
| End of life / Кінець підтримки | Deprecate for a cycle or 90 days; EOL published; old releases stay, marked / застарівання на цикл або 90 днів; EOL оголошено; старі релізи лишаються з позначкою | §9 |
| Withdrawal / Відкликання | Never delete or replace; withdraw with notice, advisory, replacement; key compromise procedure / не видаляти й не підміняти; відкликати з приміткою, advisory і заміною; процедура компрометації ключа | §10 |
| Labels / Мітки | `EARLY` `BETA` `RC` `STABLE` `SUPPORTED-UNTIL` `EOL` `WITHDRAWN`, checked by CI / перевіряються CI | §11 |
| Pages / Сторінки | Show only what is published; unreleased work is not described as shipped / лише опубліковане; незавершена робота не описується як випущена | §12 |
| PSB versions / Версії PSB | MAJOR, MINOR, PATCH of the standard; grace period for tightening / MAJOR, MINOR, PATCH стандарту; пільговий період для посилень | §13 |

---

## Addenda (stubs) / Додатки (заготовки)

### A — Key Custody (class A)
Vault format versioning · memory zeroization · Tor/kill-switch defaults · no account/KYC by default · signing path isolated from network.

### E — Tenant Isolation (class E)
AuthZ tests per tenant · encryption ownership · admin audit trail · subprocessors · data residency.

---

---

## 15. Claiming Strata / Як заявляти відповідність Strata

| Rule / Правило | EN | UK |
|---|---|---|
| The words | MUST, SHOULD and MAY are used as in RFC 2119 and RFC 8174. A MUST not met means the product may not wear the label; a SHOULD not met is a written exception (§12) with an end date. | MUST, SHOULD і MAY вживаються як у RFC 2119 та RFC 8174. Невиконаний MUST означає, що продукт не може нести мітку; невиконаний SHOULD це письмовий виняток (§12) з датою завершення. |
| The claim | “Built to Strata 1.1, class B, self-assessed on 2026-12-10”, linked to the product's own assessment. Version, class and date are always given. | «Built to Strata 1.1, class B, self-assessed on 2026-12-10» з посиланням на власну оцінку продукту. Версія, клас і дата вказуються завжди. |
| Self-assessed or audited | A claim is self-assessed unless an independent party checked it. Only then may it say “audited against Strata 1.1 by …”, with the report linked and `AUDIT:YYYY` set. | Заява вважається самооцінкою, якщо її не перевірила незалежна сторона. Лише тоді можна писати «audited against Strata 1.1 by …» з посиланням на звіт і міткою `AUDIT:YYYY`. |
| Every label is checkable | Each label links to the file, test or command that proves it. A label whose proof fails is removed, not explained. | Кожна мітка веде до файлу, тесту чи команди, що її доводять. Мітка, чий доказ не підтвердився, знімається, а не пояснюється. |
| Older versions | A product moves to a new Strata version at its next MINOR or MAJOR release; until then its claim names the version it was assessed against. | Продукт переходить на нову версію Strata з наступним MINOR чи MAJOR; доти заява називає версію, за якою його оцінено. |
| Audits | Independent audits and audits on request use this standard and say which version and class they checked (https://altumptic.com/audits, ALT-118). | Незалежні аудити й аудити на запит виконуються за цим стандартом і вказують, яку версію й клас перевіряли. |

---

## 16. Versions of Strata / Версії Strata

| Version | Date | Changes / Зміни |
|---|---|---|
| 1.0 | 11 November 2026 | First public version: principles P1 to P6, classes A to E, release artefacts, cryptography, labels (ALT-65). / Перша публічна версія. |
| 1.1 | 10 December 2026 | Named Strata (ALT-119). Versions and releases (§14, `STRATA-VERSIONS.md`). Crosswalk to general standards (§10). Rules for claiming Strata (§15). Final, approved by the owner (ALT-122). / Назва Strata, версії й релізи, відповідність загальним стандартам, правила заявлення; остаточна. |

*End of Strata 1.1. / Кінець Strata 1.1.*
