# Changelog

All notable changes to the IntDEx framework are documented in this file.
## Changes 

[INTDEX FRAMEWORK.md Commit History](https://github.com/IntDEx-AI-native-Delivery-Framework/intdex-framework/commits/main/INTDEX%20FRAMEWORK.md)


## [Unreleased] - 2026-12-28 (IntDEx AI radar report #15)

### Proposed from IntDEx AI radar report #15 — IntDEx Evidence and Evolution Weekly Monitoring

- **INTDEX FRAMEWORK SUPPLEMENTARY MATERIAL.md** — The Cyber Resilience Act has different application dates for reporting and principal obligations. Using only the later date in a product classification could leave reporting duties unaddressed.
  - Why: S7 item 9 already assigns an owner to the delivered solution’s legal classification. Recording the reporting start date there makes the distinction actionable without adding another classification or security scan.
  - Findings: F-006
  - Radar evidence: "The Commission states that the CRA applies to products with digital elements, that its principal obligations apply from 11 December 2027, and that reporting obligations apply from 11 September 2026. It also states that the CRA complements NIS2."
- **INTDEX FRAMEWORK SUPPLEMENTARY MATERIAL.md** — Greek public bodies intending to use an AI system must register the project before operation. An internal release approval does not establish that the public body filed the declaration.
  - Why: The existing release review is the place to inspect filing evidence. The conditional wording preserves the distinction between deployment and operational use and does not imply that registration requires a regulator’s approval.
  - Findings: F-013
  - Radar evidence: "The source states that Law 5321/2026 established the Registry within the Special Secretariat for Artificial Intelligence and Data Governance, and that public bodies intending to use an AI system must submit a declaration registering the AI project before it enters operation."
- **INTDEX FRAMEWORK SUPPLEMENTARY MATERIAL.md** — The reported tool-call evaluation found a reduction in attack success alongside a smaller decline in benign-task utility. Testing prohibited calls alone would miss the latter effect.
  - Why: Paired measurements show whether the control improves blocking and at what cost to legitimate work. The guidance applies only where this kind of check is used and does not turn one benchmark result into an acceptance threshold.
  - Findings: F-019
  - Radar evidence: "It reports a reduction in AgentDojo attack success from 48.7% to 0.9%, with an approximately 2.6 percentage-point reduction in benign-task utility."
- **INTDEX FRAMEWORK SUPPLEMENTARY MATERIAL.md** — Resumable, multi-session agents can combine persistent work with tool permissions that allow execution when no policy is supplied. A checkpoint demonstrated in a fresh session does not show what happens after recovery.
  - Why: The two test cases make the existing approval boundary observable both when configuration is absent and when execution resumes. They do not prescribe a vendor setting or require human approval for calls already authorised to run autonomously.
  - Findings: F-023
  - Radar evidence: "Secondary reports state that Mistral opened Managed Agents and the Agents SDK in public preview, supporting long-running agents that can resume after failures and operate across multiple sessions. One report states that the SDK’s default permission mode may execute tool calls without approval unless an explicit permission policy is supplied."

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
