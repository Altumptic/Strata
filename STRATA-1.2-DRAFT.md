# Strata 1.2 — Public Draft / Публічна чернетка

> **EN:** **Version 1.2 · public draft · 25 December 2026.** **Version 1.1 ([`STRATA.md`](STRATA.md) and [`STRATA-VERSIONS.md`](STRATA-VERSIONS.md)) stays in force.** No product claims 1.2 yet. Web version: https://altumptic.com/docs/strata-1-2.
>
> **UK:** **Версія 1.2 · публічна чернетка · 25 грудня 2026.** **Версія 1.1 ([`STRATA.md`](STRATA.md) та [`STRATA-VERSIONS.md`](STRATA-VERSIONS.md)) залишається чинною.** Жоден продукт ще не заявляє відповідність 1.2. Вебверсія: https://altumptic.com/docs/strata-1-2.

---

## 1. What this is

Strata is the security standard the lab holds its products to. **Version 1.1 is in force.** This is the public draft of 1.2, dated 25 December 2026: read it, use it, tell us what is wrong with it.

It turns the standard into 38 numbered rules. Each one says how to check it: a command, a file or a link. Where you can only take our word, it says that too. Eleven rules are new; the rest come from 1.1. Its detailed requirements for web pages, storage, backups and APIs are not in this draft yet, and they stay in force with 1.1.

No product claims 1.2. Noro, Glinko and Terrako are assessed again at their next minor or major release after it is final, and until then their claims name the version they were checked against. Skytropic has no assessment yet.

> The letters A to E are kinds of product, explained on the [standards page](https://altumptic.com/standards): A holds keys, B watches servers, C works on your computer, D is a website, E is a hosted service. `MUST` and `SHOULD` are used as in RFC 2119 and RFC 8174.

---

## 2. What is new, and why

- **A signature is not enough:** The release build runs apart from outside code, and a published release is locked so that nobody can swap a file, including us. In May 2026 a worm published infected npm packages that carried valid build records, because outside code had reached the release job through a shared cache.
- **New code waits a week:** New versions of other people's code wait seven days before we use them, and their install scripts stay off unless we listed them. The npm worms of 2025 and 2026 spread through fresh versions. Security fixes do not wait.
- **Passkeys on every key account:** Every account that can ship code, publish a page or change our domain signs in with a passkey or a hardware key, and so does the mailbox that can reset them. The 2025 npm worm published as the developers whose access it had stolen.
- **Ready for quantum computers:** Our sites use a key exchange designed to resist them, and every product lists where it still depends on RSA or elliptic curves. NIST finished its transition report in October 2026: its standards will deprecate the old public-key algorithms after 2030 and disallow them after 2035. Traffic recorded today could be opened later, so key exchange comes first.
- **AI asks first:** An AI feature is off until you turn it on and changes nothing without your yes. OWASP's 2026 list puts prompt injection first and excessive agency third. We assume an assistant can be fooled, so the limit sits in the program, not in the model.
- **24 hours when a flaw is under attack:** If attackers already use a flaw in our product, we publish a warning within 24 hours of learning it. These are the clocks the EU Cyber Resilience Act has set since 11 September 2026 for manufacturers reporting to the authorities. We use the same clocks towards users; this is not a claim that the law applies to us.
- **What if we are gone:** A public page says what happens if the only maintainer is gone, and every product must be usable, or leave you with your data, without us. One person runs the lab. It is fairer to say so and plan for it.

> An urgent security fix may still skip the waiting time of a release candidate if its notes say why. Version 1.1 has the same exception; our summary of it on the standards page had left it out.

---

## 3. Releases

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **REL-1** | MUST | A, B, C and E | Every program and archive we publish is on a list of checksums, and that list is signed. | Next to the downloaded file run `sha256sum -c SHA256SUMS --ignore-missing`, then the signature command on the product's verify page. Noro's list has the version in its name. The public key or signer identity is at a fixed address. |
| **REL-2** | MUST | A, B, C, and E for downloads | Every download carries a record of which code and which build produced it, wherever the platform allows it. | Run `gh attestation verify <file> --repo <owner/repo> --format json` and read `sourceRepositoryDigest`: it is the commit the file was built from. |
| **REL-3** | MUST | A, B, C, and E for downloads | Every release includes a list of the software inside it (an SBOM). | Open the CycloneDX or SPDX file attached to the release, or scan it with `grype sbom:<file>`. |
| **REL-4** | MUST | A, B, C and E | Versions follow Semantic Versioning, a version has one number everywhere, and a beta is never offered to people on a stable version. | Compare the tag, file names, `--version` or About screen, README and product page. The build fails if they differ, every release has a date, and on GitHub a beta is marked Pre-release and never Latest. |
| **REL-5** | MUST | A, B, C and E | “Stable” means the files verify, the data formats are frozen and moving from older ones is tested, no Critical or High issue is open, and a release candidate was public first. | Compare the dates of the last release candidate and the stable release: at least 14 days for a major version, 7 for a minor one, 24 hours for a patch. An urgent security fix may go out sooner if its notes say why. |
| **REL-6** | MUST | A, B, C, and E for downloads | Releases are built and signed by an automatic build that anyone can read, from a signed tag, never uploaded by hand. | Open the workflow run behind the release. In a clone, run `git -c gpg.ssh.allowedSignersFile=<key file> tag -v <tag>`. For Noro the key file is `keys/allowed_signers` in the repository. |
| **REL-7** | MUST | A, B, C and E | A published release is never changed or deleted; a bad one is withdrawn with a notice, the reason and its replacement. | Compare the changelog with the release page: every published version is still there. A number that was skipped is explained in the changelog. |
| **REL-8** `[NEW]` | MUST | A, B, C, and E for downloads | The platform locks each new release, so nobody can swap its files or move its tag, including us. | The release page on GitHub says Immutable, and `gh release verify <tag> --repo <owner/repo>` passes (GitHub CLI 2.81 or later). |
| **REL-9** `[NEW]` | MUST | A, B, C, and E for downloads | The release build runs apart from outside code: no shared cache, no code from strangers' pull requests, and no more rights than each job needs. | Read the jobs that build a release: none restores a cache, `pull_request_target` never runs outside code, and only the signing and publishing jobs have write rights or `id-token: write`. |

---

## 4. Accounts and dependencies

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **SUP-1** | MUST | A, B and C | Release builds sign in with keys that expire when the job ends, not with stored ones, wherever the platform allows it. | The workflow uses `id-token: write` (OIDC, trusted publishing). Any stored key that remains, such as a Windows or Android signing key, is named in the product's assessment with the reason. |
| **SUP-2** | SHOULD | All | A second person reviews security changes; while there is only one maintainer, the product says so. | The product's assessment says how many people review changes, and each change in an open repository is a pull request with its checks visible. |
| **SUP-3** `[NEW]` | MUST | All | Every account that can ship code, publish a page or change our domain signs in with a passkey or a hardware key, and so does the mailbox that can reset them. | A dated table on the security page names each kind of account, how it signs in and what fallback is left on. An outsider cannot test this one, so the table says it is our word. |
| **DEP-1** | MUST | All | Dependencies are pinned to exact versions and checked for known flaws in every build, and a Critical flaw stops the release. | Open the lock file and the audit step in the build. Outside build actions are pinned to a full commit, and accepted advisories are listed with an end date. Closed products and this website quote these settings in their assessment. |
| **DEP-2** `[NEW]` | MUST | All | New versions of dependencies wait seven days before we use them, unless they fix a security flaw, and install scripts stay off unless we listed them, wherever the package manager can do that. | Look for `min-release-age=7` in `.npmrc` (npm 11.10 or later) or a 7-day `cooldown` in `dependabot.yml`, and for `allowScripts` in `package.json` (npm 11.16 or later) or `npm ci --ignore-scripts` in the build. |

---

## 5. Cryptography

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

---

## 6. Your data and how the product behaves

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **DAT-1** | MUST | All | The product keeps only what it needs, sends no usage data unless you agree, never sends keys or secrets for analytics, and lets you erase what it stores. | The docs list what is stored, which permissions are asked and every server contacted. Watch the network on a fresh install, and use the erase option. |
| **DES-1** | MUST | All | If a protection cannot run, the action it protects stops instead of going ahead without it. | Run the tests the assessment names, for example: Tor is down, an update has a bad signature, a password or key is missing. |
| **DES-2** | MUST | A | Your keys are made on your device and leave it only when you back them up yourself, never through a log or a crash report. | Read the key section of the wallet's security notes and run the tests it names. |
| **DES-3** | MUST | E | One customer can never read or change another customer's data. | Create two accounts of your own and try to open one's data from the other. The [disclosure policy](https://altumptic.com/security) allows this test. |
| **DES-4** | MUST | All | No product or feature encourages getting into systems without permission. | The docs state what the product is for and what it will not do. Research follows the scope and disclosure rules on the [security page](https://altumptic.com/security). |
| **DES-5** | MUST | A, B, C and E | An update is installed only after its signature has been checked, and a stable release is never a debug build. | Run the update tests the assessment names: an unsigned file and a file signed by someone else are both refused. A product with no automatic update says so. |
| **DES-6** | MUST | A, B, C and E | Files, addresses and network answers from outside are treated as hostile, and tests prove that broken ones are refused. | Open the tests named in the assessment and run them. |

---

## 7. AI features

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **AI-1** `[NEW]` | MUST | A, B, C and E, where a product has AI | An AI feature is off until you turn it on, and changes your files or systems only after you say yes. | On a fresh install the feature is off and the settings say what it sends and to whom. A named test hides an instruction in a file and shows that nothing changes. |
| **AI-2** `[NEW]` | MUST | B, C and E, where a product has an MCP server | An MCP server lists every tool it offers. One that is reachable over a network accepts only keys made for it, each with the fewest rights it needs. | Compare the tool list in the docs with the server's own `tools/list` answer. A hosted server must answer 401 to a request with no key or with a made-up one; never send it a real key from another service. |

---

## 8. When something is wrong

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **VUL-1** | MUST | All | Anyone can report a flaw in private, and we confirm that we have it within 72 hours. | Open [security.txt](https://altumptic.com/.well-known/security.txt): it has a contact, a PGP key, a policy link and an Expires date that has not passed. |
| **VUL-2** | SHOULD | All | A Critical flaw gets a notice within 72 hours and a fix within 7 days; a High one within 7 and 30 days; a Medium one a fix within 90 days. | Compare the report, notice and fix dates in the advisory. These are targets, and a missed one is stated in the release notes. |
| **VUL-3** | MUST | All | No security fix is silent: the notes give the flaw's identifier, who is affected and the version that fixes it, on a line of its own. | Read the security lines in the release notes and match them to the published advisories. |
| **VUL-4** | MUST | A, B, C and E | Each product says which versions still get fixes, with real end dates. | Open the table in `SECURITY.md` and on the product page: at least 90 days for the previous minor version, 6 months for the previous major, 12 months for class A. Betas, and early versions numbered 0.y.z, get fixes only in the newest release. |
| **VUL-5** `[NEW]` | MUST | All | If attackers already use a flaw in our product, we publish a warning and what to do about it within 24 hours of learning it, details within 72 hours and a full account within 14 days of the fix. | The warning is on the product page and in the repository's advisories. It carries four dates to compare: when we learned, when we warned, when it was fixed and when the full account appeared. The first is our word. |

---

## 9. If the lab is gone

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **CON-1** `[NEW]` | MUST | All | A public page says whether someone can take over if the maintainer is gone, what they could reach, and what you should do meanwhile. | Open the continuity page linked from the security page: it says there is a successor, or plainly that there is none yet, and it was reviewed within the last year. |
| **CON-2** `[NEW]` | MUST | A, B, C and E | An open product can be built and used without the lab, and a hosted one lets you take your data with you. | Follow the build steps on a clean computer. For a hosted service, press Export and open the file. |

---

## 10. What we may say about ourselves

| ID | Level | Classes | Requirement | How to check |
|---|---|---|---|---|
| **DOC-1** | MUST | All | The cryptography, the protocols and the critical parts are open to read or can be rebuilt, and a closed service says which parts are closed. Secrecy never counts as protection. | Open the public repository and its licence. For a closed service, the product page lists the closed parts and the design notes say how data is protected. |
| **DOC-2** | MUST | All | Known limits, including “not audited yet”, stand next to the features from the first release. | The product page has a known-limits list and an AUDIT label; classes A, B and E also link a threat model. |
| **DOC-3** | MUST | A, B, C and E | A label appears only after its proof has passed, links to the file, test or command behind it, and is removed when the proof fails. | Click any label on the README or product page and run what it points to. |
| **DOC-4** | MUST | A, B, C and E | A claim to Strata names the version, the class, the date and who checked it. A missed MUST means no claim; a missed SHOULD is listed as an exception with an end date. | Open the assessment behind the claim: “audited” needs a linked independent report, and each exception has a reason, a substitute protection and a date. |
| **DOC-5** | MUST | All | Our pages never describe unreleased work as finished, name the exact algorithms, and never say “military-grade”, “unhackable” or “100% anonymous”. | Search the site and the README for those words and for “AI-secured”: they appear only where we list them as forbidden. Compare the feature list with the latest release notes. |

---

## 11. What stands between us and 1.2

A draft is the right time to say where we would fail it ourselves. What we know of, as of 25 December 2026:

- No release of Noro, Glinko or Terrako is locked on GitHub yet (`REL-8`). Glinko's release build still restores a shared cache, and in Noro the jobs that compile the files can also write to the release (`REL-9`).
- The release tags of Glinko and Terrako are not signed (`REL-6`).
- Glinko 3.10.0 became stable five hours after its only release candidate, and Noro 4.10.0 had ten betas but no candidate. Noro 4.10.1 and 4.10.2 had none either (`REL-5`).
- Noro, Glinko and Terrako do not make new versions of other people's code wait seven days yet (`DEP-2`).
- No product has the list of what depends on RSA or elliptic curves (`CRY-3`).
- The disclosure policy promises a first answer within 3 business days, not 72 hours (`VUL-1`).
- The table of accounts (`SUP-3`) and the continuity page (`CON-1`) are not written.
- Skytropic has no assessment, and its command-line package is served from one address, with no version in the file name and no signed checksum (`REL-1`, `REL-4`).

---

## 12. What it builds on

Strata borrows from standards everyone already checks against. Meeting it is not a certification against any of them.

| Part | Source |
|---|---|
| Releases and builds | NIST SSDF (SP 800-218) 1.1; SLSA 1.2; the 2026 Minimum Elements for an SBOM; GitHub immutable releases |
| Accounts and dependencies | OpenSSF OSPS Baseline v2026.08.28; NIST SP 800-63B-4 on phishing-resistant sign-in; npm and Dependabot settings for release age |
| Cryptography | FIPS 203, 204 and 205; NIST IR 8547, final since 27 October 2026; RFC 10024 (X25519MLKEM768 in TLS 1.3) |
| AI features | OWASP Top 10 for LLM Applications 2026 and for Agentic Applications 2026; the MCP specification of 28 July 2026 and its security best practices |
| Flaws | ISO/IEC 29147 and 30111; RFC 9116; the reporting clocks of the EU Cyber Resilience Act, Article 14 |
| Continuity | OpenSSF Best Practices, silver criterion `access_continuity` |

Reference links:

- [NIST IR 8547: transition to post-quantum cryptography](https://csrc.nist.gov/pubs/ir/8547/final)
- [SLSA: what it can and cannot do about Mini Shai-Hulud](https://slsa.dev/blog/2026/05/mini-shai-hulud-what-slsa-can-and-cannot-do)
- [CISA alert on the npm worm, 23 September 2025](https://www.cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem)
- [OWASP Top 10 for LLM Applications 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/)
- [Model Context Protocol specification, 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28)
- [European Commission: reporting under the Cyber Resilience Act](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting)
- [OpenSSF OSPS Baseline](https://baseline.openssf.org/)

---

## 13. Tell us what is wrong

A rule nobody can check, a check that does not work on your computer, something important that is missing: open an issue in this repository or write to `contact@altumptic.com` with the rule's number. We answer every message, and a rule changed because of you says so, with your name if you want it.

You may use these rules for your own project. Say “based on Strata” and link here; “Built to Strata” is for products that publish an assessment.

- [Strata 1.1, in force](https://altumptic.com/standards)
- [Strata 1.2 public draft on altumptic.com](https://altumptic.com/docs/strata-1-2)
- [How we audit](https://altumptic.com/docs/audit-method)
- [Verify any Altumptic release](https://altumptic.com/docs/verify)
