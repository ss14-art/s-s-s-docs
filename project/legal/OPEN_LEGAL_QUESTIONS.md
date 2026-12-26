# Open Legal & Policy Questions for Owner / Legal Counsel (`OPEN_LEGAL_QUESTIONS.md`)

> Updated: `2026-12-26` | Status: **Blocks Public Launch (`PUBLIC_LAUNCH_BLOCKED`)** until resolved and reflected in `modules/sss-moderation/legal/*.md`.

The items below require explicit decisions from the platform owner (and, where indicated, qualified Republic of Moldova legal counsel). Engineering will **not** invent answers or remove `[PENDING OWNER DECISION]` markers without signed-off owner text.

## 1. Mandatory Pre-Launch Legal Decisions

1. **Legal Operator Identity & Establishment (`OD-04`, `contact.md`, `terms.md`, `privacy.md`):**
   - Will Space Station Social be operated by an individual (natural person) or a registered legal entity (e.g. Moldovan SRL or NGO, or entity associated with `stopco.ru`)?
   - Confirm exact legal name, postal/registered address (as required under Law No. 284/2004 and Law No. 195/2024 Art. 13), and official public email addresses for general support, personal data rights requests, copyright/illegal-content takedowns, and security disclosures (`SECURITY.md`).
2. **Minimum User Age vs. Civil Capacity (`OD-05`, `terms.md`, `privacy.md`):**
   - Moldova Law No. 195/2024 Art. 8 sets **`14` years** specifically for a child's own consent to personal data processing in information society services, while noting this does **not** alter general civil contract capacity rules under Moldovan civil law.
   - Technical default in SSS is `SSS_MIN_AGE=16` (configurable `14–21`). Owner + counsel should confirm whether public launch uses **`16+`**, **`18+`**, or **`14+` with parental consent handling**.
3. **Final Retention Schedule (`OD-04`, `privacy.md`, `/app/yii sss-mod/retention`):**
   - Current engineering proposals implemented in `Policy::retentionProposals()`:
     - Technical/proxy logs: `14` days
     - Moderation audit logs (`sss_mod_audit_log`): `180` days
     - Encrypted backups: `30` days rolling rotation
     - Reported single-message DM evidence (`evidence_excerpt`): `30` days UTC (or proposed `90` days post-closure; protected when `legal_hold = 1`)
     - Policy acceptance & DSR records: confirm statutory limitation retention period under Moldovan law.
4. **DPO Requirement & Cross-Border Hosting / Transfers (`OD-04`, `OD-07`):**
   - Confirm where the future VPS and offsite encrypted backup storage will be physically located (Republic of Moldova, EU/EEA, or third country) so Law No. 195/2024 Chapter V international transfer disclosures in `privacy.md` accurately name the hosting region and safeguards.
   - Confirm with counsel whether SSS's scale/activity triggers mandatory Data Protection Officer (DPO) designation under Law No. 195/2024 Art. 37.
5. **Cross-Border EU GDPR / DSA Applicability:**
   - Because SSS is an open English/Russian public network for international SS13/SS14 players, confirm with counsel whether EU/EEA users are considered "targeted" under GDPR Art. 3(2) (requiring an EU representative if thresholds are met) or whether DSA Art. 11–13 obligations apply if serving EU recipients.
6. **NSFW / Mature Creative Content Policy (`OD-05`, `rules.md`):**
   - Draft `CR-04` currently prohibits explicit sexual/NSFW content platform-wide at launch (no verified `18+` gating system is built in `1.0`). Confirm whether to keep a strict SFW-only `1.0` policy or require an `18+` gating ADR before allowing mature art/writing in a future release.
7. **AGPL-3.0-only §13 Public Corresponding Source URL (`OD-01`, `licenses.md`):**
   - Code is licensed under `GNU AGPL-3.0-only` (`LICENSE`), and brand artwork under `CC-BY-SA-4.0`. Before any public user interacts with SSS over a network, confirm the public Git repository URL or downloadable source archive URL that replaces `[PENDING OWNER DECISION: OD-01]` in `modules/sss-moderation/legal/licenses.md`.
8. **Official Language Publication Requirement in Moldova:**
   - Per owner direction (`2026-12-26`), all 8 legal Markdown documents are authored in **English**. Confirm with Moldovan legal counsel whether Romanian (`ro`) translations should also be published alongside English under Moldovan consumer/information-society language rules prior to public launch.
