# Changelog

All notable changes to the IntDEx framework are documented in this file.
## Changes 

[INTDEX FRAMEWORK.md Commit History](https://github.com/IntDEx-AI-native-Delivery-Framework/intdex-framework/commits/main/INTDEX%20FRAMEWORK.md)


## [Unreleased] - 2026-12-28 (IntDEx AI radar report #16)

### Proposed from IntDEx AI radar report #16 — IntDEx Evidence and Evolution Weekly Monitoring (Visitor Triggered) — 2026-12-09

- **INTDEX FRAMEWORK SUPPLEMENTARY MATERIAL.md** — An EU AI Act ban on certain systems that generate non-consensual intimate content began applying on 2 December 2026. A prohibited use calls for a different decision from a use that can proceed with safeguards.
  - Why: Section S5.8 names the Act but gives no example of when to stop. The edit shows how to record a refusal at intent review rather than treating a ban as a risk a reviewer can accept.
  - Findings: F-001
  - Radar evidence: "The Commission states that the AI Act’s ninth prohibited practice, covering harmful AI-based generation of non-consensual sexually explicit or intimate content, became applicable on 2 December 2026.[1]"
  - Radar evidence: "Intent definition, constraint design, negative testing, human checkpoints, release controls and runtime monitoring may need to distinguish prohibited behaviour from merely undesirable behaviour."
- **INTDEX FRAMEWORK SUPPLEMENTARY MATERIAL.md** — Services and agents can now use short-lived credentials to act for an organisation without a signed-in user. Knowing which service acted is not the same as knowing who approved the action.
  - Why: Section S5.4 mentions system identities but does not explain how to trace an action taken without a user account. The edit separates the acting service from the human approver and gives teams a way to check when access ends.
  - Findings: G-01
  - Radar evidence: "Services and agents using the Copilot SDK can use short-lived GitHub App installation tokens to make requests for an organisation without relying on a signed-in user’s credentials.[3]"
  - Radar evidence: "Short-lived installation tokens may reduce reliance on personal credentials, but implementation review is needed to determine permissions, attribution, revocation, scope and whether consequential actions remain subject to independent controls."
- **INTDEX FRAMEWORK SUPPLEMENTARY MATERIAL.md** — Safety evaluations for delegated tasks now test whether an agent recognises harmful intent when acting on a user’s behalf. An output check alone does not establish what action the agent took.
  - Why: Section S3.4 tells testers what to look for in outputs. The example extends that check to a delegated action: the tester can compare the agent’s reply with an independent record of what ran.
  - Findings: F-01
  - Radar evidence: "The assessment covered delegated tasks and scenarios in which a model acts on a user’s behalf, including recognition of harmful intent in agentic settings.[1]"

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
