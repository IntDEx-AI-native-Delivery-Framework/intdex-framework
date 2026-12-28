# Changelog

All notable changes to the IntDEx framework are documented in this file.
## Changes 

[INTDEX FRAMEWORK.md Commit History](https://github.com/IntDEx-AI-native-Delivery-Framework/intdex-framework/commits/main/INTDEX%20FRAMEWORK.md)


## [Unreleased] - 2026-12-28 (IntDEx AI radar report #15)

### Proposed from IntDEx AI radar report #15 — IntDEx Evidence and Evolution Weekly Monitoring

- **INTDEX FRAMEWORK SUPPLEMENTARY MATERIAL.md** — Greece requires public bodies to register AI projects before use. An internal release approval does not establish that the public body filed its declaration.
  - Why: The release reviewer can check the filing itself rather than rely on the legal classification alone. The example is specific to Greek public bodies and does not make registration a condition for every release.
  - Findings: F-013
  - Radar evidence: "The source states that Law 5321/2026 established the Registry within the Special Secretariat for Artificial Intelligence and Data Governance, and that public bodies intending to use an AI system must submit a declaration registering the AI project before it enters operation."
- **INTDEX FRAMEWORK SUPPLEMENTARY MATERIAL.md** — Reporting duties under the Cyber Resilience Act start before its main duties. Security testing alone does not tell a team which findings it must report.
  - Why: The added check connects product security findings to a named person who can act on them. Separating the two dates helps teams avoid delaying reporting until the main duties apply.
  - Findings: F-006
  - Radar evidence: "The Commission states that the CRA applies to products with digital elements, that its principal obligations apply from 11 December 2027, and that reporting obligations apply from 11 September 2026."
- **INTDEX FRAMEWORK SUPPLEMENTARY MATERIAL.md** — Agents can resume work across sessions. A tool may run without approval if the team relies on its default settings.
  - Why: A check at startup does not show that a pending approval still blocks an action after restart. The test uses the tool log as evidence. It does not assume that any named product loses approvals.
  - Findings: F-023
  - Radar evidence: "Secondary reports state that Mistral opened Managed Agents and the Agents SDK in public preview, supporting long-running agents that can resume after failures and operate across multiple sessions."
  - Radar evidence: "One report states that the SDK’s default permission mode may execute tool calls without approval unless an explicit permission policy is supplied.[2][3]"

## [1.0.0] - 2026-11-27

### Initial public release

- Published the IntDEx AI-Native Delivery Experience Framework.
- Defined the seven framework characteristics.
- Defined the seven-phase AI-native delivery flow.
- Defined accountability and human oversight requirements.
- Defined evidence independence and enforcement classes.
- Defined operating practices and controls.
- Defined the minimum IntDEx adoption baseline.
- Defined the CORE, GOVERNED, REGULATED, SOVEREIGN, and HIGH-AUTONOMY conformance profiles.

## [0.0.5] - 2026-11-09

### Pre-publication research

- Updated the associated research preprint to version 5.

## [0.0.1] - 2026-09-04

### Early research development

- Initial associated research preprint version 1.

## [0.0.0] - 2026-08-17

### Initial concept

- Initial pre-publication concept paper submitted for review.
