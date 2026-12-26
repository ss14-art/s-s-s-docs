# Legal, Regulatory & Platform Policy Sources (`SOURCES.md`)

> Verified access date: `2026-12-26` | Primary jurisdiction orientation: **Republic of Moldova** | Authoritative legal text language in application: **English** (per owner decision `2026-12-26`; stored as auto-discovered Markdown files under `modules/sss-moderation/legal/*.md`).
>
> **Important disclaimer:** This register supports engineering compliance preparation and draft legal review. It is **not** formal legal advice and does not substitute for qualified Moldovan legal counsel prior to public launch.

## 1. Republic of Moldova Primary Legislation & Authorities

| Source | Official URL | Edition / Status Verified (`2026-12-26`) | Verified Provisions Applied to SSS |
| --- | --- | --- | --- |
| **Law No. 195 of 25.07.2024 on Personal Data Protection** (`Legea privind protecția datelor cu caracter personal nr. 195/2024`) | `https://legi.md/lp-195-2024/` (ELI `https://legi.md/eli/md/lp/2024/195/ron`, HTTP 200) | **In force since `23 August 2026`** (as amended by Law No. 160/2026; replaces Law No. 133/2011; aligned with EU GDPR 2016/679 and Council of Europe Convention 108+). | **Art. 5–7** (principles, lawful bases, conditions for separate/withdrawable consent), **Art. 8(1)–(3)** (`14`-year threshold specifically for child consent to information society services — does not modify general civil contract capacity), **Art. 12(3)** (`1`-month statutory response target for Art. 15–22 rights requests, extendable by up to `2` months with reasoned notice within month 1), **Art. 13–22** (transparency, access, rectification, erasure, restriction, portability, objection, no solely automated legal decisions), **Art. 25** (data protection by design and by default), **Art. 32–34** (`72`-hour breach notification to CNPDCP and high-risk data subject notification), **Art. 72(1)–(2)** (right to lodge a complaint with CNPDCP within 1 year), **Art. 74** (judicial remedy), **Art. 76** (compensation/liability). |
| **National Center for Personal Data Protection (CNPDCP)** | `https://datepersonale.md/buletin-informativ-nr-27/` (HTTP 200) | Bulletin No. 27 confirming Law No. 195/2024 and Law No. 160/2026 entry into force on `23 August 2026` alongside Convention 108+ ratification. | Supervisory authority details published in draft `/privacy`: `https://datepersonale.md/`, phone `+373 22 820 801`, email `centru@datepersonale.md`. |
| **Law No. 284/2004 on Information Society Services / Electronic Commerce** (`Legea privind serviciile societății informaționale nr. 284/2004`) | Moldovan official registry (`legis.md` / `legi.md`) | Active framework for hosting intermediary services. | Hosting intermediary safe-harbor principles (no general monitoring obligation, prompt notice-and-takedown upon actual knowledge of illegal content, clear operator identification). Implemented via `/copyright` notice intake (`sss_legal_notice`) and human review queue. |
| **Law No. 230 of 28.07.2022 on Copyright and Related Rights** (`Legea privind dreptul de autor și drepturile conexe nr. 230/2022`) | `https://www.agepi.gov.md/en/legislatie/copyright` (HTTP 200) | Published `9 September 2022`, in force since `9 October 2022`. | **Art. 5(2)** (automatic copyright protection without registration), **Art. 11** (exclusive right of making available to the public). Reflected in `/terms` UGC license scope (non-exclusive hosting license, user retains ownership) and `/copyright` notice/counter-notice workflow. |
| **Cross-border EU GDPR / DSA Assessment** | Regulation (EU) 2016/679; Regulation (EU) 2022/2065 | Conditional applicability if SSS targets EU/EEA users. | Because Law No. 195/2024 is aligned with EU GDPR, SSS's data minimization, privacy-by-default, export, erasure, and Art. 12–22 workflows align closely; explicit EU representative / DSA point-of-contact applicability if EU users are targeted remains an open legal question ([OPEN_LEGAL_QUESTIONS.md](OPEN_LEGAL_QUESTIONS.md)). |

## 2. Community Platform Governance References (Non-Binding Practice Comparison)

Original Community Rules (`CR-01`–`CR-08`) and Moderator Code of Conduct for Space Station Social were synthesized cleanly for SS13/SS14 communities (never copied verbatim) after reviewing:

| Reference | URL | Access Result (`2026-12-26`) | Patterns Adopted / Rejected |
| --- | --- | --- | --- |
| **Twitch Community Guidelines** | `https://safety.twitch.tv/s/article/Community-Guidelines` | HTTP 200 | **Adopted:** contextual distinction between clearly fictional/in-character gaming roleplay vs real-world harm/doxxing/harassment; proportional escalating sanctions. **Rejected:** live-streaming monetization/cheer/ad rules. |
| **Discord Community Guidelines** | `https://discord.com/guidelines` | HTTP 200 (Effective `September 29, 2025`, Updated `August 29, 2025`) | **Adopted:** strict zero-tolerance child safety escalation (`CR-03` -> mandatory `global_only`), anti-raid/brigading/ban-evasion taxonomy (`CR-06`), clear platform security / exploit rules (`CR-08`). **Rejected:** voice/Nitro/server-boost clauses. |
| **Reddit Rules & Moderator Code of Conduct** | `https://redditinc.com/policies/reddit-rules` & `https://redditinc.com/policies/moderator-code-of-conduct` | HTTP 200 | **Adopted:** clear separation between platform-wide rules and community-specific Space rules (`CR-01`, `moderator-code.md`), moderator conflict-of-interest recusal, anti-brigading across communities. **Rejected:** US arbitration clauses, ad/earn/AI-training clauses. |

## 3. Audit of Owner-Provided Reference URLs (`2026-12-26`)

Six reference URLs supplied by the owner were audited directly on `2026-12-26` with honest accessibility recording:

| Owner Reference URL | Fetch Status (`2026-12-26`) | Audit Findings & Disposition |
| --- | --- | --- |
| `https://telegra.ph/Politika-konfidencialnosti-08-01-83` | `HTTP 200` (dated `August 1, 2026`) | Generic Telegram-bot/website template containing unlawful/unsafe clauses for Moldova Law No. 195/2024: implied blanket consent by mere browsing, unilateral no-notice edits, payment-processor boilerplate, and missing Art. 12–22 rights / CNPDCP details. **Rejected.** |
| `https://telegra.ph/Polzovatelskoe-soglashenie-08-01-39` | `HTTP 200` (dated `August 1, 2026`) | Generic paid digital-goods template (`AS IS` blanket liability waivers, payment-provider clauses, non-social-network framing). **Rejected** (replaced with social-network Terms matching SSS's free community architecture). |
| `https://redditinc.com/ru-ru/policies/user-agreement` | `HTTP 200` (latest revision listed `December 15, 2026`) | Reviewed structural separation of account responsibility, UGC hosting license, moderation, and termination. Excluded US arbitration, monetization, advertising, and AI training clauses. |
| `https://www.reddit.com/ru-ru/policies/privacy-policy` | **`UNVERIFIED / ACCESS_BLOCKED`** (`HTTP 403`; `redditinc.com/ru-ru/policies/privacy-policy` `HTTP 404`; `www.reddit.com/policies/privacy-policy` empty JS shell `0` bytes text) | Recorded honestly as unverified; **not** relied upon or fabricated. |
| `https://vk.ru/privacy` | **`UNVERIFIED / UNREACHABLE`** (`TimeoutError` on direct and browser-header requests) | Recorded honestly as unreachable from this network; **not** relied upon or fabricated. |
| `https://vk.ru/terms` | **`UNVERIFIED / UNREACHABLE`** (redirected to `https://m.vk.ru/terms` serving unsupported-browser stub `"Ваш браузер устарел"`, then timed out on browser-header fetch) | Recorded honestly as unreachable; **not** relied upon or fabricated. |
