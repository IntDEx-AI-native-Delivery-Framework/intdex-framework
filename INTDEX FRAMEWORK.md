# IntDEx: AI-native Delivery Experience Framework

**Framework version:** 1.0.0  
**Status:** Public release  
**Official website:** [IntDEx.org](https://intdex.org)  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)  
**Last updated:** 2026/11/27  

**A framework for developing and managing digital solutions with AI as the primary delivery capability**

**About this framework.** IntDEx defines the principles, delivery flow, roles and controls for AI-native delivery. Its initial version is based on the research presented in AI-native Delivery Experience (IntDEx): An Engineering Framework for AI-Native Development and Management of Digital Solutions, by Spyros Ktenas, Mirto M. Gasparinatou and Panagiotis Vlamos. The research paper provides the development and evaluation of the framework, supporting evidence, citations and bibliography. This framework stands as the operating reference; it can evolve as teams apply and improve it. Companion playbooks and engine configurations illustrate implementation, but are not the framework itself. Applicable legal, regulatory, security and organisational requirements take precedence.

## 1. Purpose, scope and value

AI can now generate implementation faster than organisations can specify, review and verify it. This moves the bottleneck from coding to decisions about **what should be built, who may approve it, how its behaviour is validated and what evidence supports a release**. Generated code may be incomplete or insecure; an AI system can write a plausible specification, implementation and test that all share the same misunderstanding. A confident self-assessment does not resolve that problem.

IntDEx addresses these risks across the whole delivery lifecycle. It connects behavioural intent, AI-assisted creation, independent evidence, accountable human decisions, release traceability, monitoring, cost, security and sovereignty. It is an **assurance-oriented delivery framework**, not a technology stack, product, reference architecture or replacement for every existing method. Organisations can continue to use hybrid project management, Kanban, DevSecOps and MLOps/LLMOps tools; IntDEx specifies how their work and controls fit together when AI powers the delivery engine.

The framework's practical value is to make the delivery process **standardised, rebuildable, inspectable and challengeable**. Versioned artefacts explain what the engine was asked to do, what it actually produced, which constraints applied and which independent observations justify accepting it. Recorded human checkpoints make decision rights auditable rather than ceremonial. These mechanisms do not guarantee correctness, safety or legal compliance; they make failures and unsupported claims easier to identify and address.

### 1.1 Terms used in this document

| Term | Working meaning |
|---|---|
| **AI-native delivery** | The end-to-end project or product flow, from inception to retirement, in which AI is foundational: removing it would break the operating model rather than merely slow it down. |
| **AI delivery engine** | The team's tools, agents, models, pipelines, IDEs, endpoints, governance, controls and orchestration for specifying, designing, building, validating, delivering and maintaining the solution. |
| **Delivered digital solution** | The product or service the organisation provides. It is distinct from the engine that builds it; govern and version both separately. The solution may or may not use AI at runtime. |
| **Generative creation** | The AI-native build activity in which prompts, models, context and constraints produce or refine behavioural and implementation artefacts. |
| **Intent** | A versioned, domain-language statement of the desired behaviour, outcome and constraints against which delivery is judged. |
| **Behavioural bundle** | The linked prompt, model, constraint, context and validation versions needed to reproduce a delivered behaviour. |
| **Regulatory role-drift** | A change in the organisation's legal role, for example from deployer to provider under applicable AI regulation. |
| **HITL** | Human-in-the-loop oversight: a specified, attributed and recorded human decision, with a real stopping condition where required. |

### 1.2 Normative language

Within this framework:

- **MUST** identifies a requirement for the applicable adoption baseline or
  conformance profile.
- **SHOULD** identifies a recommended practice. An omission should be
  justified and recorded.
- **MAY** identifies an optional practice.
- Descriptive words such as “suggests”, “prefer” and “where feasible”
  indicate guidance rather than a requirement.

Where this framework conflicts with applicable law, regulation, contractual
obligation or binding organisational policy, the applicable external
requirement takes precedence.

### 1.3 Document interpretation

Sections 1–6 define the framework's concepts, operating requirements,
controls and conformance model. Section 7 is informative evidence and
rationale. Section 8 provides practical implementation guidance.

Examples and recommendations do not become mandatory requirements unless
they are explicitly identified as part of an applicable baseline or
conformance profile.

### 1.4 Framework requirements and implementation choices

IntDEx is technology-agnostic. Its delivery flow, accountability roles,
evidence rules, checkpoints, controls and conformance requirements are
framework-level provisions.

Specific models, providers, IDEs, programming languages, file layouts,
tools and enforcement technologies are implementation choices unless this
framework explicitly identifies them as requirements.

A prescribed control must not be reported as implemented or validated
without corresponding evidence that it is operating as claimed.

## 2. Framework principles

### 2.1 Seven defining characteristics

1. **Rapid, readiness-driven flow.** Delivery moves through short feedback loops where activities are entered, revisited, and run concurrently based on readiness—not a fixed sequence. Intent, architecture, prompts, validation and monitoring inform one another continuously in a non-linear way. A phase can send work to any other phase.
3. **Emergent.** New needs, limitations and risks become visible through interaction with a non-deterministic engine. Record discoveries and update the applicable intent, controls and validation rather than assuming a first specification is complete.
4. **Behaviour-driven.** Observable behaviour is the primary acceptance reference. Source code, dependencies, schemas, infrastructure and binaries still need deterministic inspection for security, operations, forensics and supply-chain assurance.
5. **Intent-centric.** Human-confirmed behavioural intent is the reference for prompts, implementation and validation. Confirm acceptance criteria before implementation, so the engine cannot define success after seeing its own output.
6. **Context- and constraint-dependent.** The same request may behave differently under different data, rules, jurisdictions and runtime context. Maintain project context and binding constraints separately and test the combinations that matter.
7. **Model-adaptive.** Models, providers and versions differ and change over time. Assess fitness, cost, latency, sovereignty and behaviour; version routing decisions and retest after changes.
8. **Human-accountable and evidentially independent.** Humans own consequential decisions. Evidence supporting a correctness claim must come from outside the model that produced the work being assessed.

These are not all new ideas individually. IntDEx combines them as operating requirements for AI-driven delivery, where generation changes both the speed of work and the way errors can spread.

### 2.2 Separate generation from control

The **generative capability** interprets intent, drafts artefacts, creates implementations and proposes actions. The **control capability** defines what it may read, change, execute, export and release. A written instruction is guidance, not a technical restriction. Put high-impact controls behind mechanisms the authoring model cannot unilaterally change: repository protection, policy evaluation, model gateways, sandbox permissions, identity and secrets infrastructure, and build/release admission.

Declare the enforcement class actually in use for each important control:

| Class | What it does |
|---|---|
| GUIDANCE | Relies on a person or model interpreting and following a rule. |
| DETECTIVE | Independently finds a violation but does not stop it. |
| WORK-BLOCKING | Deterministically prevents a workflow, build, merge or repository transition. |
| DEPLOYMENT-BLOCKING | Prevents promotion through a release pipeline. |
| RUNTIME-ENFORCED | Restricts execution of the engine or delivered solution. |
| HUMAN-DECISION | Requires an authenticated, attributable human decision. |

A control may use several classes. Do not describe guidance as enforcement. Record its owner, scope, trigger, method, evidence, failure response and exception route; periodically demonstrate that its blocking path still works. The engine may explain a control failure and propose a remedy, but must not redefine the rule, approve its own exception and execute the protected action in the same transaction.

### 2.3 Evidence is independent of the authoring model

An intent, prompt, implementation, test and result written by the same model can be internally consistent and still wrong. Record a correctness claim only with evidence from another source, choosing strength appropriate to the change:

1. **Executed evidence:** actual test output, exit code, build log, HTTP response or database state. Strongest for observed execution; it still depends on what the test covers.
2. **Human evidence:** criteria confirmed before implementation or a recorded review of underlying artefacts.
3. **Cross-model evidence:** assessment by a different model, preferably a different provider family. Advisory; disagreement requires examination, and agreement is not proof.
4. **Prior-artefact evidence:** comparison with a version or baseline that predates the change.

The producing model's claim that its own work passed is **UNVERIFIED**, not a test result. The same applies to its token or cost estimates until reconciled with provider telemetry. A team may record an explicit same-model feedback-loop exception for low-criticality work; it must not silently promote that feedback to independent evidence. A gate's successful output carries no assurance until the gate has demonstrated that it can also stop a deliberately failing case.

## 3. Seven-phase delivery flow

These phases are **do not define a mandatory sequence**. Teams revisit whichever phase a discovery, risk or validation result requires. Each phase has a governed output and a human decision point where required.

### Phase 1 — Intent definition

**Purpose:** establish desired behaviour, value, constraints and acceptance criteria in language business and delivery teams both understand. The Business Owner sets the outcome and confirms criteria **before** implementation; the Analyst structures and changes the intent. Critical intents may be human-authored and AI-reviewed. An intent is versioned, links to its prompts and validation, and is revalidated when it changes. Epics, features and user stories can remain where useful, but they are not a prerequisite for starting from intent.

**Output:** a human-confirmed, testable behavioural reference, not a detailed implementation specification. If acceptance criteria are missing or self-authored after implementation, treat that as a gap rather than a passing checkpoint.

### Phase 2 — Delivery-engine architecture

**Purpose:** design the engine's models, routing, retrieval, context supply, integration, safeguards and enforcement boundaries. The Architect owns technical fitness, security, privacy, compatibility and sovereignty decisions; the Delivery Manager accepts the operational approach. Identify processing locations, transfer basis and provider dependencies for each model, and distinguish what can actually block from what only advises.

**Output:** a governed engine architecture, documented capability boundary, model choices and controls that do not depend solely on the authoring model obeying instructions. Version the engine independently from the delivered solution.

### Phase 3 — Generative creation

**Purpose:** use prompts, models and constraints to produce and refine behaviour, code, configuration and documentation. Pair interaction between Developer and Analyst or Tester is the default recommendation; teams may tailor it to capacity and criticality. Compare candidate models when behavioural fit is uncertain. A changed intent means a **new prompt**; better execution of the same intent means a **new prompt version**.

**Output:** versioned prompts and working prototypes linked to intent. After implementation, record decisions the prompt did not specify—such as file names, tables, libraries, labels or configuration constants—as **Deterministic Data** to improve reproducibility. Human direction and review remain necessary; fast generation does not remove them.

### Phase 4 — Behaviour validation

**Purpose:** check the delivered behaviour against intent and constraints, including regressions, bias, hallucination, safety and security. Execute tests where possible, inspect the generated code and dependencies separately, and label each result by its evidence source. Testers decide whether evidence is adequate; end users and business roles can join acceptance validation. An authoring model's self-assessed pass stays UNVERIFIED.

**Output:** independently supported results, recorded gaps and revised intents or prompts where observation contradicts expectation. A complete traceability map is useful but not evidence of correctness.

### Phase 5 — Deployment and release

**Purpose:** promote only behaviour whose required artefacts, controls and review decisions are ready. Package prompts, model versions, constraints, context, validation metadata and deployment notes with the solution. Confirm the Business Owner's business go/no-go, human release authorisation and relevant security/privacy decisions; the Delivery Manager records the release action.

**Output:** a traceable behavioural bundle and a release decision. A rollback must restore a prior **behavioural bundle**, not just previous code, and the rollback procedure must have been exercised at least once. Prefer progressive exposure where feasible. The engine does not self-declare or self-deploy a release.

### Phase 6 — Continuous engine monitoring

**Purpose:** observe degradation, drift, hallucination, security, safety, sovereignty, data quality and cost in operation. Keep **engine telemetry separate from solution telemetry**. Define human ownership of alerts and escalation; when the solution itself supports consequential AI decisions at runtime, maintain an auditor-readable operational oversight record in the solution as well as build-time records in the engine.

**Output:** actionable observations and new work flowing back to any relevant phase. Monitoring is an input to delivery, not an afterthought following release.

### Phase 7 — Behaviour evolution

**Purpose:** update the solution and engine when stakeholder needs, models, contexts, constraints or observed behaviour change. Re-version intent, prompts, models and baselines as appropriate; update the linked validation and rebuild evidence. Human ownership of intent and control changes remains in force.

**Output:** an improved, documented behavioural profile with recorded change decisions and regression evidence. A changed engine configuration is treated as potentially behaviour-changing even where product code does not change.

## 4. Accountability and human oversight

### 4.1 Decision rights

| Role | Accountable for | Must not do |
|---|---|---|
| **Business Owner** | Business intent, value, success criteria confirmed before implementation, prioritisation and business release go/no-go. | Treat an engine-authored criterion as independent validation or waive an ethical constraint. |
| **Delivery Manager** | Scope, delivery flow, cost/risk escalation when there is no Risk Manager, and attributable release-event recording after business go/no-go. | Record an unapproved release or accept UNVERIFIED evidence as validated. |
| **Architect** | Engine architecture and model management; security, privacy, compatibility, sovereignty and capability-boundary decisions. | Widen autonomy without review or approve their own change. |
| **Analyst** | Intent creation and change, behavioural traceability and links to prompts and tests. | Approve an intent authored in the same act. |
| **Developer** | Generating and refining implementation and artefacts; preparing evidence for review. | Approve a mandatory checkpoint on their own work. |
| **Tester** | Classifying verification sources and accepting or rejecting validation evidence; pairing with users for acceptance. | Promote a self-assessed or otherwise UNVERIFIED result to PASS. |
| **Risk Manager** | Ethical constraint ownership and decisions, cost/risk thresholds, sovereignty monitoring and regulatory role-drift; this role can be combined with Delivery Manager where appropriate. | Resolve critical ethical or regulatory questions on an engine self-assessment alone. |

Specialists in security, platform and database engineering continue to matter and may fill these roles. One person may hold multiple roles, **but the person who prepares a mandatory change must not also approve it or accept its validation evidence**. Record a named accountable role for each decision; Teams should align mainly to business domains and size to business and regulatory complexity, not simply anticipated lines of code. IntDEx suggests at least three members and typically four or five for complex work; this is guidance, not a universal threshold.

### 4.2 Mandatory checkpoints

Require a human decision before the engine acts autonomously on:

1. Major intent creation or change.
2. Significant change to visible behaviour, business rules or a data contract.
3. Security, authentication, authorisation, privacy or personal-data changes.
4. Additive or reductive database schema changes.
5. Major release approval.
6. Breach of a declared cost or risk threshold.
7. The engine reporting it cannot validate its own output.
8. Enabling monitoring or telemetry attributable to named individuals.
9. A change that may alter the organisation's regulatory role.
10. Where the solution uses AI, deciding and implementing required disclosure to affected people before release.

For every checkpoint, record reviewer identity and role, decision, rationale, severity/tier, time, underlying artefacts inspected and linked evidence. The engine may prepare an entry **but never fill the human-validation field**. The reviewer must inspect the evidence, not merely the engine's summary. Non-mandatory checkpoints can be asynchronous; findings can trigger a new review or rollback.

**Risk-tier each change rather than each project.** Tier 1 (standard) can use a documented, time-limited asynchronous review for suitable reversible routine changes; mandatory checkpoints still apply. Tier 2 (elevated)—including personal data, authentication, schema, public API contracts and cost/risk thresholds—requires synchronous blocking review. Tier 3 (critical)—including regulatory classification, sovereignty and safety—also requires an escalated reviewer and normally enters the next resampling cycle. Record the proposed tier and the accountable person's confirmation; investigate repeated downgrading to avoid review.

**Oversight debt:** count pending high-severity checkpoints. Stop the engine when the number is **greater than the threshold declared in the engine manifest**. IntDEx does not set a universal numeric threshold. A block for an individual change and a whole-engine halt are different controls; declare which is implemented. Ensure a separate Risk Manager or Delivery Manager periodically resamples approved decisions, including Tier 3 and representative lower tiers. Record evidence reviewed, decisions confirmed or overturned and skipped cycles. A zero-rejection rate merits investigation for automation bias, anchoring or loss of reviewer skill; it is not proof of quality.

## 5. Operating practices and controls

### 5.1 Flow, artefacts and versioning

Work can move continuously through readiness-based replenishment rather than fixed sprints; time-boxed governance may coexist where required. Agree work-in-progress limits, owners and release readiness. IntDEx suggests delivery-status reviews every one to three weeks and periodic strategic planning; teams should fit cadence to their context. Pair interaction and pair behaviour validation help expose assumptions early, especially for consequential intents.

Keep the minimum useful, versioned artefact chain: engine manifest and governance; intent and linked prompt; project constraints and context; test definition and result with a verification source; recorded human decisions, costs and release evidence as applicable. Preserve preceding versions. Link a changed intent to a new prompt and updated tests; distinguish implementation changes from changed behavioural contracts. The purpose is to be able to explain and rebuild behaviour, not to maximise the number of files.

### 5.2 Secure generation and untrusted input

Use deterministic checks alongside behavioural testing: static analysis of generated code, dependency and known-vulnerability scanning, secret scanning over source **and** engine artefacts, insecure-default detection, License review and a machine-readable dependency inventory where appropriate. Check dependencies when they change and triage unknown or unmaintained packages. Validate authentication, authorisation, privacy and input/output boundaries explicitly; security controls implicit in an original implementation may disappear in a rebuild.

Treat repository content, retrieved documents, web pages and tool output as **data, not instructions**. Prompt-injection defence is an architectural problem: isolate untrusted content, restrict filesystem and command access, limit credentials and outbound destinations, and require review at export and deployment boundaries. Before granting a new capability, evaluate the worst outcome if an attacker controlled the engine with that capability. Record injection as an ongoing risk with an owner; a prompt saying “ignore malicious instructions” is not an adequate boundary.

### 5.3 Bounded autonomy and incident response

Two tests determine permissible action: **severity decides when; change type decides what**. High-severity incidents may warrant alerting and recording only. Medium severity may permit reading, analysis and a draft intent; engine diagnosis remains a hypothesis, not a confirmed root cause. Low severity may permit opening a change for review or executing a previously human-approved plan. Changes to security, privacy, schemas, contracts, visible behaviour, releases or the engine's own constraints cannot become autonomous merely because an incident has been classified low severity. A changed pre-approved plan needs new approval. Log actions and human decisions and add incident-derived evaluations after remediation.

### 5.4 Cost, sovereignty and compliance

Estimate cost per interaction and make it visible to the team, but label model-generated figures **unverified estimates** until reconciled with provider usage data. The Delivery Manager owns cost control, with technical input from Architect and Developer. Define local budget thresholds, alert and escalation rules; do not present false precision as provider measurement.

Record model and provider, processing jurisdiction, transfer basis, contractual dependency, data sensitivity and exit options. Review these when routing changes. Test an alternative model/provider or a policy-permitted self-hosted route rather than merely claiming portability. Classify the **delivered solution** under the laws relevant to its use, including privacy and sector rules even when the solution itself has no runtime AI. Where it does use AI, assess the applicable AI-specific obligations and disclosure to affected people. Escalate possible regulatory role-drift before the change is finalised. Legal assessment and compliance remain the adopting organisation's responsibility.

### 5.5 Ethics, governance and exceptions

Declare ethical constraints with named human owners, a mechanism capable of blocking violations and a decision record that includes cleared false positives. Provide an exception route where legally and organisationally permitted, but no model may grant itself an exception. Human judgement is needed for bias, harm, fairness and contested context; a mechanical gate cannot certify ethical acceptability. Keep decision records, control definitions, versions and escalation routes inspectable. Where the solution makes or supports AI decisions for users at runtime, provide separate runtime oversight, not only build-time sign-off.

### 5.6 Continuous behaviour validation

When engine configuration, model routing, prompts, constraints or contexts change, run mapped behavioural and regression evaluations. Derive new evaluations from incidents and real tasks. Distinguish normal run-to-run variation from regression before defining a blocking threshold. Test controls **negatively** by deliberately presenting a condition they must reject; a green check with no demonstrated blocking path is not meaningful assurance. Record which controls are guidance, detective or actually blocking and retest them after change.

### 5.7 Throughput and operating trade-offs

IntDEx favours behavioural quality and human oversight. For low-criticality work, teams may choose two to four parallel AI streams as an indicative throughput option, provided edits are partitioned by file, merges are reviewed by humans and validation is not skipped. This is not a default for high-risk solutions or large-scale personal-data processing. Adjust pairing and review practices with an explicit risk decision, not an assumption that more automation automatically improves quality.

## 6. Adoption and conformance

Adoption can be incremental. The minimum IntDEx adoption baseline constitutes the **CORE** profile.
To claim IntDEx CORE conformance, an implementation MUST establish and
demonstrate all eight requirements below. 

1. Use prompts, messages or equivalent machine-readable instructions as a
  primary interface through which AI performs substantial delivery work. Removing the AI delivery capability would break the operating
  model rather than reduce productivity.
2. Maintain versioned engine manifest, governance, intent, prompt, constraint, context, test-prompt and test-result artefacts from which the solution can be rebuilt.
3. Maintain at least one effective **blocking** human checkpoint for engine performance before use and consequential user-facing work. Full adoption applies the relevant mandatory triggers in Section 4.2.
4. Obtain at least one item of admissible executed or human-validated evidence before production.
5. Perform a deterministic pre-production security check, such as a dependency CVE scan, combined with another-model-family assessment or human review.
6. Write down what the engine may read, execute, install and export, including where it can send data.
7. Maintain an ethical constraint that can block, with a named human owner and recorded decisions, including cleared false positives.
8. Exercise and record a rollback to a previous behavioural bundle.

Note: filename or policy statement without working behaviour is a gap:

**For advanced regulatory and sovereignty adoption, also consider:** (9) classify the delivered solution legally before generative creation and reassess on substantial intent change; (10) record processing location, transfer basis and provider dependence; (11) demonstrate routing of at least one task across models/providers or a permitted self-managed model; (12) maintain a machine-readable dependency manifest checked on changes; and (13) where applicable, record accessibility criteria and workforce consultation before individual-level telemetry.

### 6.1 CORE and additional combinable profiles

| Profile | Additional expectation |
|---|---|
| **CORE** | Governed intent and constraints, versioned artefacts, independent pre-production evidence, security checking, tested rollback and named accountability. |
| **GOVERNED** | Machine-readable control, decision and evidence records; role separation, policy enforcement and automated conformance checks. |
| **REGULATED** | Legal classification, privacy and data-governance controls, retention and audit rules, applicable runtime oversight and formal exception handling. |
| **SOVEREIGN** | Provider/jurisdiction and processing-location records, portable artefacts, portability exercises and a **tested** model/provider exit path. |
| **HIGH-AUTONOMY** | Explicit capability boundaries, sandboxing, least-privilege identity, outbound and transaction limits, action logging and negative tests of stopping controls. |

Combine profiles as needed. A conformance claim identifies the **profile, framework version, implementation version, unresolved exceptions and assessment date**. For each important control, specify purpose, scope, owner, activation, enforcement method, required evidence, failure response and exception process.  Do not claim a profile solely because a template or gate file exists. IntDEx does not certify compliance with law or organisational policy; applicable obligations take precedence.

## 7. Evidence informing the initial framework

The research underlying the initial framework evaluated IntDEx in **two delivery cases**, a sovereign data-science platform for public-health experimentation and an autonomous agents solution. These observations inform the emphasis on explicit security controls, independent evidence and human oversight. They are **preliminary case evidence**, not a promise of general effectiveness.

## 8. Putting IntDEx to work

1. Identify the **engine**, **delivered solution**, business owner and regulatory context separately.
2. Select an adoption baseline and any additional profiles; assign accountable roles and genuine separation of preparation from approval.
3. Define intent, constraints, context and criteria before generating implementation. Keep linked, versioned prompts, tests and decision records.
4. Write down capabilities and declare each control's **actual** enforcement class. Demonstrate at least one blocking path for each claimed gate.
5. Execute behavioural and security checks, identify the origin of each result, and obtain named human decisions for mandatory checkpoints.
6. Release only against the required evidence, approvals and exercised rollback path. Observe both the engine and solution, and send findings back into the delivery flow.
7. Reassess models, cost, sovereignty, controls, evidence and conformance whenever the underlying conditions change.

**Practical test:** can a reviewer see the intended behaviour, the constraint that bounds it, the versioned artefacts that produced it, the independent observation supporting it, the human who authorised consequential choices and a tested way to stop or undo it? If not, record the missing element as a gap. Do not call it a pass.

## Version history

The complete version history is maintained in CHANGELOG.md.

## Contribution and evolution

IntDEx is maintained as an evolving framework. Proposals, corrections and
implementation experience may be submitted through the canonical repository.

Repository contributions are recognised through the repository's version
history and contributor information. Participation in the IntDEx

Collaborators Community is managed separately through
[IntDEx.org](https://intdex.org).

See CONTRIBUTING.md for contribution guidance.
