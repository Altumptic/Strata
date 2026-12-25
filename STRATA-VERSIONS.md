# Strata (Altumptic PSB): Versions and releases / Версії та релізи

**Strata version:** 1.2 · **Status:** final, adopted 25 December 2026, in force from 1 January 2027 (Strata 1.1 remains in force until 31 December 2026), approved by the owner (§13 of `STRATA.md`)  
**Статус:** остаточна, прийнята 25 грудня 2026, набуває чинності з 1 січня 2027 (Strata 1.1 чинна до 31 грудня 2026), затверджена власником (§13 у `STRATA.md`)  
**Applies to / Застосування:** every release of every product that carries a PSB class (A to E).  
**Extends / Розширює:** PSB §3 Release authenticity, PSB §4.2 Safe degradation, PSB §5.2 Desktop and mobile, PSB §7 SDLC, PSB §8 Disclosure, PSB §11 Release Definition of Done, PSB §13 Ownership.  
**Section numbers / Номери розділів:** `PSB §N` is a section of `STRATA.md`; a plain `§N` is a section of this document. / `PSB §N` це розділ `STRATA.md`; проста `§N` це розділ цього документа.

**Wording / Формулювання.** *must* means a release cannot carry a PSB label without it. *should* means expected; a deviation is a written exception under PSB §12 with an expiry date.  
*must / мусить* означає: без цього реліз не може нести PSB-мітку. *should / має* означає очікувано; відхилення оформлюється письмово за PSB §12 з датою завершення.

---

## 0. Principle / Принцип

**EN:** A version number is a claim (P3). It tells the reader what changed, how far to trust the build, and how long it will be looked after. Every rule below exists so that the claim can be checked, and so that nothing is promised that the release does not deliver (P6).  
**UK:** Номер версії це твердження (P3). Він каже читачеві, що змінилося, наскільки довіряти збірці і як довго її підтримуватимуть. Кожне правило нижче існує, щоб це твердження можна було перевірити і щоб не обіцяти того, чого реліз не дає (P6).

---

## 1. Version numbers / Номери версій

### 1.1 Format / Формат

**EN:** Products use Semantic Versioning 2.0.0: `MAJOR.MINOR.PATCH`, with an optional pre-release part. Git tags are `vMAJOR.MINOR.PATCH` and `vMAJOR.MINOR.PATCH-<stage>.<N>`. Stages are `alpha`, `beta` and `rc`, in that order, and `N` starts at 1. Examples: `v3.4.0`, `v4.10.0-beta.6`, `v0.10.0-rc.1`.  
**UK:** Продукти використовують Semantic Versioning 2.0.0: `MAJOR.MINOR.PATCH` з необов'язковою частиною pre-release. Git-теги мають вигляд `vMAJOR.MINOR.PATCH` та `vMAJOR.MINOR.PATCH-<стадія>.<N>`. Стадії: `alpha`, `beta`, `rc` у цьому порядку, `N` починається з 1.

### 1.2 What raises which number / Що піднімає яке число

| Number | Raised when (EN) | Піднімається, коли (UK) |
|---|---|---|
| **MAJOR** | A public interface, command, file or protocol changes incompatibly; a stored format has no automatic migration; a feature is removed; a security guarantee users relied on gets weaker or needs user action (for example re-encryption with a new primitive). | Публічний інтерфейс, команда, файл чи протокол змінюється несумісно; для формату даних немає автоматичної міграції; функцію прибрано; гарантія безпеки, на яку покладалися, слабшає або вимагає дії користувача (наприклад, перешифрування новим примітивом). |
| **MINOR** | New backward-compatible features; a new crypto or storage format with automatic migration; a new platform; a deprecation notice. | Нові сумісні функції; новий формат криптографії чи сховища з автоматичною міграцією; нова платформа; повідомлення про депрекацію. |
| **PATCH** | Bug fixes and security fixes with no new features. | Виправлення помилок і вразливостей без нових функцій. |

**EN:** A security fix is a PATCH unless it cannot be made without a breaking change. Then it is a MAJOR, and the advisory explains why. A security fix never waits for the next MINOR to ship.  
**UK:** Виправлення вразливості це PATCH, якщо його не можна зробити без несумісної зміни. Тоді це MAJOR, і advisory пояснює чому. Виправлення вразливості ніколи не чекає наступного MINOR.

### 1.3 Early versions (0.y.z) / Ранні версії

**EN:** While MAJOR is 0 the product is *Early*: a MINOR may break things. Breaking and security-relevant changes are still listed in the changelog, and formats still carry their own version numbers (§8). A product moves to `1.0.0` only when it passes the Stable gate (§3).  
**UK:** Поки MAJOR дорівнює 0, продукт має статус *Early*: MINOR може щось ламати. Несумісні й важливі для безпеки зміни все одно перелічені в changelog, а формати мають власні номери версій (§8). Продукт переходить на `1.0.0` лише після проходження Stable-гейту (§3).

### 1.4 One truth, shown everywhere / Одна правда в усіх місцях

**EN:** The git tag is the single source of truth. The release title, artifact file names, package metadata, `--version` output, the About screen, the README and the product page must all show the same number. CI fails the release when any of them differs. `--version` also prints the commit hash. The version string is taken from the tag at build time, not from a file in a commit, so the stable build and the last RC can come from the same commit.  
**UK:** Єдине джерело правди це git-тег. Назва релізу, імена файлів, метадані пакета, вивід `--version`, екран About, README та сторінка продукту мусять показувати те саме число. CI зупиняє реліз, якщо хоч одне місце відрізняється. `--version` також друкує хеш коміту. Рядок версії береться з тега під час збірки, а не з файлу в коміті, тож стабільна збірка й останній RC можуть походити з того самого коміту.

### 1.5 Components and formats / Компоненти й формати

**EN:** A product with several parts (app, engine, CLI) has one product version. Component versions are shown in `--version` or About. Data formats (vault, database, config, wire protocol) have their own numbers, independent of the product version, and a format number is never reused for a different layout.  
**UK:** Продукт із кількох частин (застосунок, рушій, CLI) має одну версію продукту. Версії компонентів показують у `--version` або About. Формати даних (vault, база, конфіг, протокол) мають власні номери, незалежні від версії продукту, і номер формату ніколи не використовують повторно для іншої структури.

---

## 2. Channels and statuses / Канали й статуси

| Channel / Канал | Tag | Meant for / Для кого | Promise / Обіцянка | Offered to / Пропонується |
|---|---|---|---|---|
| **Dev** (optional) | none (not a release) | contributors | none; may break, no support | nobody by an update check |
| **Beta** | `-beta.N` | testers | feature-complete enough to try; known bugs allowed and listed | beta users; never stable users |
| **RC** | `-rc.N` | final testers | only fixes; becomes the stable release unchanged unless a problem is found | beta and RC users |
| **Stable** | `X.Y.Z` | everyone | passes the Stable gate (§3), fully supported (§6) | everyone |
| **Early** | `0.y.z` | early adopters | usable, but anything may change; only the latest version is supported | per its own channel |

**EN:** Pre-releases are published as "Pre-release", never as "Latest". A beta tester is offered the next beta and, when it passes their version, the stable release. A stable user is never offered a pre-release by an automatic update.  
**UK:** Pre-release публікуються як "Pre-release", ніколи як "Latest". Бета-тестер отримує наступну бету, а коли стабільний реліз перевищить його версію, то й стабільний. Користувачеві стабільної версії автоматичне оновлення ніколи не пропонує pre-release.

### 2.1 Status words must match the channel / Слова статусу мусять відповідати каналу

**EN:** The status word on a README or product page (*Early*, *Beta*, *Stable*) must match the channel of the latest release. A product whose latest release is a pre-release cannot be shown as *Stable*. A product that has not passed the Stable gate cannot be shown as *Stable* even if its number is `1.x`.  
**UK:** Слово статусу в README чи на сторінці продукту (*Early*, *Beta*, *Stable*) мусить збігатися з каналом останнього релізу. Продукт, чий останній реліз є pre-release, не можна показувати як *Stable*. Продукт, що не пройшов Stable-гейт, не можна показувати як *Stable*, навіть якщо номер `1.x`.

### 2.2 Platforms may differ / Платформи можуть відрізнятися

**EN:** Platforms can be at different maturity in the same release. Say so per platform (for example "Windows ready, Android beta"). One platform's status never describes another's.  
**UK:** Платформи в одному релізі можуть бути на різному рівні зрілості. Це пишуть для кожної платформи окремо (наприклад, "Windows ready, Android beta"). Статус однієї платформи не описує іншу.

### 2.3 Hosted services / Хостингові сервіси

**EN:** A hosted service without numbered releases (a SaaS, a console) has no version number, but it is not exempt. It publishes a dated status that names what works, what works partly and what does not yet. The word *Live* is used only for what actually runs; a function that does not work is listed as *not yet*, or as *partly working*. Changes are recorded in a dated changelog.  
**UK:** Хостинговий сервіс без нумерованих релізів (SaaS, консоль) не має номера версії, але не звільняється від правил. Він публікує датований статус: що працює, що працює частково, чого ще немає. Слово *Live* вживають лише для того, що справді працює; функція, яка не працює, значиться як *not yet* або *partly working*. Зміни фіксують у датованому changelog.

---

## 3. The Stable gate / Гейт стабільності

A release is *Stable* only if every item is true on the day it is published.  
Реліз є *Stable*, лише якщо кожен пункт істинний у день публікації.

- [ ] PSB class assigned and labels match reality (§3.3 of `STRATA.md`)
- [ ] All PSB §3.1 artifacts exist, the signature verifies and the verify guide works on a clean machine
- [ ] Threat model published for classes A, B and E; known limits and `AUDIT:` status published next to the features
- [ ] Stored formats are frozen for this MAJOR, and migration is tested from the previous two MINOR versions and the last stable of the previous MAJOR
- [ ] Negative tests exist for fail-closed behaviour, authorization and parsing of untrusted input
- [ ] No open issue rated Critical or High in the issue tracker or in advisories
- [ ] At least one RC has been public for the minimum soak time (§4.2) and received no new features
- [ ] Rollback or downgrade behaviour is tested and documented (§8.4)
- [ ] The support window for this release is published (§6.1)

**EN:** An audit is not required for Stable. The `AUDIT:NONE` label stays and must be honest. Stable means "we stand behind it", not "an outsider has checked it".  
**UK:** Аудит для Stable не потрібен. Мітка `AUDIT:NONE` лишається і мусить бути чесною. Stable означає "ми відповідаємо за це", а не "хтось зовні це перевірив".

---

## 4. How a release happens / Як випускається версія

### 4.1 Stages / Стадії

| # | Stage | What happens (EN) | Що відбувається (UK) | Exit criterion |
|---|---|---|---|---|
| 1 | **Scope** | Milestone with the planned changes; security-relevant changes marked. | Milestone із запланованими змінами; зміни, важливі для безпеки, позначені. | Scope agreed by the product lead |
| 2 | **Freeze** | Feature freeze; only fixes and docs. | Заморожування функцій; лише виправлення й документація. | No open feature work in the milestone |
| 3 | **Pre-release** | CI builds a beta or RC from a signed tag; artifacts and verify guide published as "Pre-release". | CI збирає бету чи RC з підписаного тега; артефакти й verify guide публікуються як "Pre-release". | PSB §3.1 artifacts verify |
| 4 | **Soak** | Public testing time (§4.2); only fixes. A fix restarts the RC counter (`rc.2`). | Публічне тестування (§4.2); лише виправлення. Виправлення збільшує лічильник RC (`rc.2`). | Soak time passed, no open blocker |
| 5 | **Gate** | Stable gate (§3) and the Definition of Done (PSB §11) are ticked by the release engineer and the product lead. | Гейт стабільності (§3) і Definition of Done (PSB §11) відмічають release engineer і product lead. | All boxes ticked |
| 6 | **Publish** | CI builds the stable release from the same commit as the last RC, signs, attests, attaches SBOM and runs the verify commands. Only then is it marked "Latest". | CI збирає стабільний реліз із того самого коміту, що й останній RC, підписує, створює attestation, додає SBOM і виконує команди перевірки. Лише потім реліз позначається "Latest". | Verification passes in CI |
| 7 | **Announce** | Release notes (§5), README and product page updated, labels set only after verification, register entry for security-relevant releases. | Нотатки релізу (§5), README і сторінка продукту оновлені, мітки ставляться лише після перевірки, запис у реєстрі для релізів, важливих для безпеки. | Public pages match the release |
| 8 | **Watch** | For 72 hours the team watches reports and update failures; the PSB §8 acknowledgement target applies. | 72 години команда стежить за повідомленнями й збоями оновлення; діє ціль підтвердження з PSB §8. | No withdrawal needed |

### 4.2 Soak time / Час випробування

| Release | Minimum public RC time (EN) | Мінімум публічного RC (UK) |
|---|---|---|
| MAJOR | 14 days | 14 днів |
| MINOR | 7 days | 7 днів |
| PATCH | 24 hours | 24 години |
| Security or critical outage / data-loss hotfix | no minimum (may skip pre-release / RC); the release notes say why it shipped without soak, what was tested instead, and all release artefacts (`REL-1` to `REL-3`) still verify | без мінімуму (може вийти без pre-release / RC); нотатки прямо кажуть, чому вийшло без випробування, що перевірено замість цього, а всі артефакти релізу (`REL-1`–`REL-3`) перевіряються |

### 4.3 Rules of the pipeline / Правила конвеєра

- **EN:** Releases are built and published by CI only, never uploaded by hand from a laptop. The tag is signed. Builds are hermetic or reproducible where feasible (classes A and B).  
  **UK:** Релізи збирає й публікує лише CI, ніколи не вивантажуються вручну з ноутбука. Тег підписаний. Збірки герметичні або відтворювані де можливо (класи A і B).
- **EN:** Tags and published release artifacts are immutable (§10.1).  
  **UK:** Теги й опубліковані артефакти релізу незмінні (§10.1).
- **EN:** Publishing uses short-lived credentials (OIDC). Release-signing keys are not stored in the repository.  
  **UK:** Публікація використовує короткоживучі облікові дані (OIDC). Ключі підпису релізів не зберігаються в репозиторії.
- **EN:** A label (`SIGNED`, `ATTESTED`, `SBOM`) is added to the README or site only after CI verified the artifact behind it. A failed verification removes the label.  
  **UK:** Мітка (`SIGNED`, `ATTESTED`, `SBOM`) додається до README чи сайту лише після того, як CI перевірив артефакт за нею. Невдала перевірка прибирає мітку.
- **EN:** Unreleased work on the main branch is not described as shipped. Pages describe the latest published release and may mention work in progress only as such.  
  **UK:** Незавершену роботу в main не описують як випущену. Сторінки описують останній опублікований реліз, а роботу в процесі згадують лише як таку.

### 4.4 Cadence / Ритм

**EN:** PSB sets no calendar. Each product states how it releases (when ready, or on a cycle) in its README. What PSB requires is that every release is dated and numbered, and that a gap in releases is not hidden behind a version bump.  
**UK:** PSB не задає календар. Кожен продукт пише в README, як він випускає релізи (коли готово чи за циклом). PSB вимагає, щоб кожен реліз мав дату й номер, і щоб пауза між релізами не ховалася за підняттям версії.

---

## 5. Release notes and changelog / Нотатки релізу й changelog

**EN:** Every release has dated notes in ISO 8601 (`2026-11-18`). Sections: **Added**, **Changed**, **Fixed**, **Removed**, **Security**, **Docs**, **Known issues**, and a **Verify this release** block with copy-paste commands (§9 of `STRATA.md`).  
**UK:** Кожен реліз має нотатки з датою в ISO 8601 (`2026-11-18`). Розділи: **Added**, **Changed**, **Fixed**, **Removed**, **Security**, **Docs**, **Known issues** та блок **Verify this release** з командами для копіювання (§9 у `STRATA.md`).

**EN:** A **Security** line names: what was wrong, who is affected (versions, platforms, setup), the identifier (GHSA, and CVE if assigned), severity, the fixed version, whether exploitation is known, and credit to the reporter if they agree. "Security improvements" with no detail is not accepted.  
**UK:** Рядок у **Security** називає: що було не так, кого це стосується (версії, платформи, конфігурація), ідентифікатор (GHSA, і CVE якщо присвоєно), серйозність, виправлену версію, чи відомо про експлуатацію, і подяку авторові звіту, якщо він згоден. "Покращення безпеки" без подробиць не приймаються.

**EN:** No silent security fixes in classes A, B, C and E. If an embargo delays the details, the release notes say "security fix, details follow" and the advisory is published when the embargo ends (§6.4).  
**UK:** У класах A, B, C та E не буває тихих виправлень безпеки. Якщо ембарго відкладає подробиці, нотатки пишуть "security fix, details follow", а advisory публікується після завершення ембарго (§6.4).

**EN:** Known issues are listed, including the ones that affect security or data. Notes say what the release does not do yet; they never promise a feature for a later version.  
**UK:** Відомі проблеми перелічені, зокрема ті, що стосуються безпеки чи даних. Нотатки кажуть, чого реліз ще не робить; вони ніколи не обіцяють функцію для наступної версії.

---

## 6. Support and security releases / Підтримка й релізи безпеки

### 6.1 Supported versions / Підтримувані версії

| Line / Лінія | Gets (EN) | Отримує (UK) | For how long / Як довго |
|---|---|---|---|
| Latest stable MINOR | all fixes and features | усі виправлення й функції | until the next MINOR ships |
| Previous MINOR of the same MAJOR | security and data-loss fixes | виправлення безпеки й втрати даних | 90 days after the next MINOR |
| Previous MAJOR | security fixes | виправлення безпеки | 6 months after the new MAJOR (class A: 12 months) |
| Beta and RC | fixes land in the next pre-release | виправлення потрапляють у наступний pre-release | until the next pre-release; no backports |
| Early (0.y.z) | the latest version only | лише остання версія | while it is the latest |
| Anything older | nothing | нічого | end of life (§9) |

**EN:** Class A has the longer window because users hold keys or funds and may not be able to migrate quickly.  
**UK:** Клас A має довше вікно, бо користувачі тримають ключі чи кошти й не завжди можуть швидко мігрувати.

**EN:** The table is published in `SECURITY.md` of each repository ("Supported versions") and on the product page, with real dates, not only rules.  
**UK:** Таблиця публікується в `SECURITY.md` кожного репозиторію ("Supported versions") і на сторінці продукту з реальними датами, а не лише правилами.

### 6.2 Severity targets / Цілі за серйозністю

| Severity | Mitigation notice | Fixed release |
|---|---|---|
| Critical | within 72 hours | within 7 days |
| High | within 7 days | within 30 days |
| Medium | with the next release | within 90 days |
| Low | when convenient | when convenient |

**EN:** These are internal targets, with the same status as the 72-hour acknowledgement in PSB §8. They are not guarantees. A missed target is stated in the release notes with the reason. Severity follows the advisory (CVSS where assigned) and is re-rated when new facts appear, for example active exploitation.  
**UK:** Це внутрішні цілі зі статусом, як у 72-годинного підтвердження з PSB §8. Це не гарантії. Пропущена ціль зазначається в нотатках релізу з причиною. Серйозність відповідає advisory (CVSS, якщо присвоєно) і переоцінюється, коли з'являються нові факти, наприклад активна експлуатація.

### 6.3 Out-of-band security releases / Позачергові релізи безпеки

**EN:** A security release is a PATCH on every supported line that is affected. It ships with: an advisory (GitHub Security Advisory), a CVE for High and Critical issues in shipped products, a link to the fix, release notes under **Security**, and an in-product notice where the product has an update channel. The update channel may mark an older version as vulnerable.  
**UK:** Реліз безпеки це PATCH на кожній підтримуваній лінії, яку це стосується. Він виходить із: advisory (GitHub Security Advisory), CVE для High і Critical у випущених продуктах, посиланням на виправлення, нотатками у **Security** та повідомленням у продукті, де є канал оновлень. Канал оновлень може позначити старішу версію як вразливу.

**EN:** A Critical or High vulnerability in a dependency blocks the next release (PSB §7, item 2) and, when it affects a shipped release, becomes a security release on the severity targets above.  
**UK:** Вразливість Critical чи High у залежності блокує наступний реліз (PSB §7, пункт 2), а коли вона зачіпає випущений реліз, стає релізом безпеки за цілями вище.

### 6.4 Embargo / Ембарго

**EN:** Coordinated disclosure (PSB §8): the default embargo is up to 90 days from the report, shorter when the issue is being exploited, longer only by agreement with the reporter and recorded in the advisory.  
**UK:** Координоване розкриття (PSB §8): ембарго за замовчуванням до 90 днів від звіту, коротше, якщо вразливість експлуатується, довше лише за домовленістю зі автором звіту й із записом в advisory.

---

## 7. Updates / Оновлення

- **EN:** Automatic update only from a signed channel; signature and version are verified before anything is applied (PSB §5.2). A bad signature fails closed (P4): the update is refused, not skipped with a warning.  
  **UK:** Автоматичне оновлення лише з підписаного каналу; підпис і версія перевіряються до застосування (PSB §5.2). Поганий підпис працює за fail closed (P4): оновлення відхиляється, а не пропускається з попередженням.
- **EN:** An update check fetches a static, signed manifest and sends nothing about the user (P2). The check can be turned off.  
  **UK:** Перевірка оновлень завантажує статичний підписаний маніфест і нічого не повідомляє про користувача (P2). Перевірку можна вимкнути.
- **EN:** Channels are separate (§2). Stable users are not moved to a pre-release.  
  **UK:** Канали відокремлені (§2). Користувачів стабільної версії не переводять на pre-release.
- **EN:** Rollback protection: an update to an older version, or to a version marked as vulnerable or withdrawn, needs an explicit user action.  
  **UK:** Захист від відкату: оновлення на старішу версію або на версію, позначену як вразлива чи відкликана, потребує явної дії користувача.
- **EN:** The update-signing key has a written rotation plan, with an overlap period in which both the old and the new key are accepted, and the fingerprints are published on the security page.  
  **UK:** Ключ підпису оновлень має письмовий план ротації з перехідним періодом, коли приймаються і старий, і новий ключ, а відбитки опубліковані на сторінці безпеки.

---

## 8. Compatibility and formats / Сумісність і формати

### 8.1 Versioned formats / Версіоновані формати

**EN:** Every stored or exchanged format (vault, database, config, export, API, wire protocol) carries a format version inside the data (PSB §4.2). The reader refuses an unknown newer format instead of guessing.  
**UK:** Кожен збережений чи переданий формат (vault, база, конфіг, експорт, API, протокол) містить номер версії формату всередині даних (PSB §4.2). Читач відмовляється від невідомого новішого формату, а не вгадує.

### 8.2 Migration / Міграція

**EN:** A migration is automatic, makes a backup first, can be repeated safely, and is tested from the oldest supported version. If a migration cannot be automatic, the change is a MAJOR (§1.2) and the release notes give the steps.  
**UK:** Міграція автоматична, спершу робить резервну копію, безпечна для повторного запуску і протестована з найстарішої підтримуваної версії. Якщо міграція не може бути автоматичною, зміна є MAJOR (§1.2), а нотатки релізу дають кроки.

### 8.3 Cryptographic agility / Криптографічна гнучкість

**EN:** A new primitive arrives as a new format version with in-place migration. An old primitive is removed only in a MAJOR, after a deprecation notice of at least one MINOR cycle. A primitive that is broken may be removed faster, with an advisory that says so (PSB §2.1).  
**UK:** Новий примітив приходить як нова версія формату з міграцією на місці. Старий примітив прибирають лише в MAJOR, після повідомлення про депрекацію щонайменше на один цикл MINOR. Зламаний примітив можна прибрати швидше з advisory, яке про це каже (PSB §2.1).

### 8.4 Downgrade / Пониження версії

**EN:** After a migration, going back to an older version may not be possible. Each release says whether downgrade is supported. If it is not, the notes say so before the user updates, and the migration backup is kept until the user removes it.  
**UK:** Після міграції повернення до старішої версії може бути неможливим. Кожен реліз каже, чи підтримується пониження. Якщо ні, нотатки кажуть про це до оновлення, а резервна копія міграції зберігається, доки користувач її не видалить.

### 8.5 APIs / API

**EN:** APIs are versioned. A breaking security change comes with a migration window of at least 90 days (PSB §5.3), shorter only when the old behaviour is itself the vulnerability.  
**UK:** API версіоновані. Несумісна зміна безпеки приходить із вікном міграції щонайменше 90 днів (PSB §5.3), коротшим лише коли стара поведінка сама є вразливістю.

---

## 9. Deprecation and end of life / Депрекація й кінець підтримки

**EN:** A feature is deprecated in the release notes and with an in-product warning for at least one MINOR cycle or 90 days, whichever is longer, before removal in a MAJOR. When a MAJOR is released, the end-of-life date of the previous MAJOR is published the same day (§6.1).  
**UK:** Функцію оголошують застарілою в нотатках релізу й попередженням у продукті щонайменше на один цикл MINOR або 90 днів, залежно від того, що довше, до видалення в MAJOR. Коли виходить MAJOR, дата кінця підтримки попереднього MAJOR публікується того ж дня (§6.1).

**EN:** After end of life there are no fixes. Old releases stay downloadable, are marked **End of life: do not use for new installs**, and their checksums and signatures stay valid. The disclosure contact stays active. A product that is dropped is archived with a note that says so; it is not left to look maintained.  
**UK:** Після кінця підтримки виправлень немає. Старі релізи лишаються доступними для завантаження, позначені **End of life: do not use for new installs**, а їхні контрольні суми й підписи лишаються чинними. Контакт для розкриття вразливостей лишається активним. Покинутий продукт архівується з приміткою про це; його не залишають виглядати підтримуваним.

---

## 10. Withdrawn releases and incidents / Відкликані релізи й інциденти

### 10.1 Immutability / Незмінність

**EN:** A published tag and its artifacts never change: no force-push of tags, no replaced files, no re-uploaded checksums. A mistake is fixed by a new PATCH release.  
**UK:** Опублікований тег і його артефакти ніколи не змінюються: жодного force-push тегів, жодних замінених файлів, жодних повторно завантажених контрольних сум. Помилка виправляється новим PATCH-релізом.

### 10.2 Withdrawal / Відкликання

**EN:** A release that must not be used is **withdrawn**, never deleted. Withdrawing means: a notice at the top of the release notes with the reason, the date and the replacement; the release is no longer "Latest"; the update channel stops offering it; package registries are told (`npm deprecate`, `cargo yank` and equivalents); the product page and README change their status; and a security advisory is published when security is involved.  
**UK:** Реліз, яким не можна користуватися, **відкликають**, але не видаляють. Відкликання означає: примітка на початку нотаток релізу з причиною, датою та заміною; реліз більше не "Latest"; канал оновлень перестає його пропонувати; реєстри пакетів отримують повідомлення (`npm deprecate`, `cargo yank` та аналоги); сторінка продукту й README змінюють статус; і публікується security advisory, якщо йдеться про безпеку.

| Reason / Причина | Treated as / Вважається |
|---|---|
| Signature, checksum or attestation does not verify | security incident |
| Build or signing key is compromised | security incident (§10.3) |
| Data loss, broken migration, or a feature that fails closed in the wrong direction | withdrawal with advisory if data or security is affected |
| Wrong artifact, missing platform build, wrong version shown | withdrawal; replacement as a PATCH |
| Licence or legal problem | withdrawal; replacement or removal of the affected part |

### 10.3 Compromised signing key or build / Скомпрометований ключ чи збірка

**EN:** The team (1) revokes the key and says so publicly, (2) removes labels that depend on it, (3) publishes a new key with a fingerprint on the security page and in the repository, (4) re-signs the last good stable release with the new key, marked clearly as re-signed, (5) publishes a statement within 24 hours and a post-mortem within 30 days: what happened, which versions, what users should do, what changed. Affected releases are withdrawn (§10.2).  
**UK:** Команда (1) відкликає ключ і публічно про це повідомляє, (2) прибирає мітки, що від нього залежать, (3) публікує новий ключ з відбитком на сторінці безпеки й у репозиторії, (4) повторно підписує останній справний стабільний реліз новим ключем з чіткою позначкою про повторний підпис, (5) протягом 24 годин публікує заяву, а протягом 30 днів post-mortem: що сталося, які версії, що робити користувачам, що змінилося. Уражені релізи відкликаються (§10.2).

---

## 11. Version labels / Мітки версій

These extend the brand labels in §3.3 of `STRATA.md`.  
Вони розширюють бренд-мітки з §3.3 у `STRATA.md`.

| Label | EN meaning | UK значення |
|---|---|---|
| `EARLY` | Version 0.y.z; anything may change | Версія 0.y.z; будь-що може змінитися |
| `BETA` | Latest release is a beta pre-release | Останній реліз це бета pre-release |
| `RC` | Latest release is a release candidate | Останній реліз це release candidate |
| `STABLE` | Latest release passed the Stable gate (§3) | Останній реліз пройшов Stable-гейт (§3) |
| `SUPPORTED-UNTIL:YYYY-MM-DD` | End of the support window of this line (§6.1) | Кінець вікна підтримки цієї лінії (§6.1) |
| `EOL` | End of life reached; no fixes (§9) | Кінець підтримки; виправлень немає (§9) |
| `WITHDRAWN` | This release must not be used (§10) | Цим релізом не можна користуватися (§10) |

**EN:** Exactly one of `EARLY`, `BETA`, `RC`, `STABLE` is shown for a product, and it must match the channel of the latest release (§2.1). Where possible, CI compares the labels in the README with the release assets: `SIGNED` needs a verifying signature, `ATTESTED` an attestation, `SBOM` an SBOM file. A mismatch fails the check.  
**UK:** Для продукту показують рівно одну з міток `EARLY`, `BETA`, `RC`, `STABLE`, і вона мусить збігатися з каналом останнього релізу (§2.1). Де можливо, CI порівнює мітки в README з файлами релізу: `SIGNED` потребує підпису, що перевіряється, `ATTESTED` атестації, `SBOM` файлу SBOM. Невідповідність зупиняє перевірку.

---

## 12. What a product page and README show / Що показують сторінка продукту й README

**EN:** The latest published version, its date, its channel, a link to the release, the platforms that release covers, what it does not do yet, the supported-versions table, the labels, and the verify guide. Nothing newer than what is published; nothing that depends on a feature that does not work; no number made up to look mature.  
**UK:** Останню опубліковану версію, її дату, канал, посилання на реліз, платформи, які цей реліз охоплює, чого він ще не робить, таблицю підтримуваних версій, мітки та verify guide. Нічого новішого за опубліковане; нічого, що спирається на функцію, яка не працює; жодного номера, вигаданого, щоб виглядати зрілим.

**EN:** Counts and figures on a page (databases supported, networks, files parsed) come from the release or the code at that version and are re-checked when the version changes. A figure that cannot be checked is not published.  
**UK:** Лічильники й цифри на сторінці (підтримувані бази даних, мережі, формати файлів) беруться з релізу чи коду цієї версії та перевіряються знову, коли версія змінюється. Цифра, яку не можна перевірити, не публікується.

---

## 13. Versions of Strata (PSB) itself / Версії самого Strata (PSB)

| Number | Raised when (EN) | Піднімається, коли (UK) |
|---|---|---|
| **MAJOR** (2.0) | A requirement is removed or tightened so that existing releases cannot meet it without rework | Вимогу прибрано або посилено так, що наявні релізи не можуть її виконати без переробки |
| **MINOR** (1.1, 1.2) | A new requirement, label, addendum or section | Нова вимога, мітка, додаток чи розділ |
| **PATCH** (1.1.1) | Wording, examples, typos; no change of meaning | Формулювання, приклади, друкарські помилки; сенс не змінюється |

**EN:** Each release says which PSB version it targets (for example `PSB-B 1.1`). A product moves to a new PSB version at its next MINOR or MAJOR release. A tightening gets a grace period of at least 90 days or until the product's next MINOR, whichever is later (§13 of `STRATA.md`). Changes to the standard are listed with dates in a changelog of the standard, and the reason for each is recorded.  
**UK:** Кожен реліз каже, на яку версію PSB він орієнтується (наприклад, `PSB-B 1.1`). Продукт переходить на нову версію PSB при наступному MINOR чи MAJOR. Посилення має пільговий період щонайменше 90 днів або до наступного MINOR продукту, залежно від того, що пізніше (§13 у `STRATA.md`). Зміни стандарту перелічені з датами в changelog стандарту, а причина кожної записана.

---

## Appendix A: Release notes template / Додаток A: шаблон нотаток релізу

```markdown
## vX.Y.Z (YYYY-MM-DD)  ·  Channel: Stable | Beta | RC  ·  PSB-<class> 1.1

> One sentence: what this release is for.

### Security
- <GHSA-xxxx / CVE-xxxx>: what was wrong; who is affected (versions, platforms);
  severity; fixed in this release; exploitation known: yes / no / unknown; credit.

### Added
### Changed
### Fixed
### Removed
### Docs

### Known issues
- <issue>: what it affects; workaround.

### Compatibility
- Formats: <name> vN (migrated automatically from vN-1; backup written; downgrade: supported / not supported).
- Support window: this line is supported until YYYY-MM-DD (see SECURITY.md).

### Verify this release
    sha256sum -c SHA256SUMS --ignore-missing
    <signature, attestation and SBOM verification commands for this product>
```

## Appendix B: `SECURITY.md` supported versions / Додаток B: підтримувані версії

```markdown
| Version line | Status              | Supported until |
|--------------|---------------------|-----------------|
| 4.x (stable) | Full support        | until 4.(x+1)   |
| 4.(x-1)      | Security fixes      | YYYY-MM-DD      |
| 3.x          | Security fixes      | YYYY-MM-DD      |
| 4.y-beta.N   | Next pre-release    | no backports    |
| < 3          | End of life         | -               |
```

## Appendix C: Withdrawal notice / Додаток C: повідомлення про відкликання

```markdown
> **WITHDRAWN on YYYY-MM-DD.** Do not use this release.
> Reason: <what is wrong, who is affected>.
> Replacement: vX.Y.(Z+1). What to do: <steps>. Advisory: <link, if any>.
```

## Appendix D: Additions to the Release Definition of Done (PSB §11) / Додаток D: доповнення до чекліста релізу

- [ ] Version number identical in tag, title, file names, package metadata, `--version`, About, README and product page
- [ ] Channel and status word match; the labels were verified by CI
- [ ] Stable gate (§3) ticked, or the release is clearly a pre-release
- [ ] RC soak time reached for this kind of release (§4.2)
- [ ] Migration tested from the oldest supported version; downgrade behaviour written down
- [ ] Release notes list every security fix with an identifier; Known issues are honest
- [ ] Supported-versions table and end-of-life dates are current
- [ ] Update channel offers the release only to the right users; rollback needs an explicit action
- [ ] Nothing in the README or product page describes unreleased work as shipped

---

*End of Strata 1.1: Versions and releases. / Кінець чернетки PSB 1.1: Версії та релізи.*
