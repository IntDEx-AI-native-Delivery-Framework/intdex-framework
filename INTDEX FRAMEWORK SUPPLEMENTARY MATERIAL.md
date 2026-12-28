# IntDEx: AI-native Delivery Experience Framework - Supplementary Material

**Framework version:** 1.0.0  
**Status:** Public release  
**Official website:** [IntDEx.org](https://intdex.org)  
**License:** Creative Commons Attribution 4.0 International (CC BY 4.0)  
**Last updated:** 2026/11/27 

**Third-Party References**
 Third-party names, products, frameworks, methodologies, and trademarks mentioned in this document remain the property of their respective owners. Their use is for identification and informational purposes only and does not imply affiliation or endorsement.
 

**A framework for developing and managing digital solutions with AI as the primary delivery capability**


This supplementary Material accompany the main framework artefact “INTDEX FRAMEWORK v[v]”. It contains the detailed specification of IntDEx so that main framework artfact can concentrate on the core aspects. THis artefact is mainly for humans to read. I includes extended definitions and scope (Section S1); the full description of the characteristics, enforceable human oversight and evidential independence (Section S2); the phase-level specification of the delivery flow (Section S3, Tables S1–S15); the role descriptions and RACI matrix (Section S4, Table S16); operational practices and controls (Section S5, Table S17); background on the origins of IntDEx and hybrid delivery (Section S6); and the full adoption checklist and conformance profiles (Section S7). Section and table numbers carry the prefix “S”.

# S1. Scope, Definitions and Problems Addressed

## S1.1. Definitions

IntDEx: Stands for Artificial Intelligence (AI)-native Delivery Experience.

AI-native delivery: Is used to identify the complete (from inception to retirement) project/product delivery flow where Artificial Intelligence (AI) is the foundational operating/tooling layer. Part of AI-native delivery is the AI-native development that in IntDEx is the technical (analysis, coding, configuration) part of the delivery. It covers the whole digital solution engineering. In AI-native delivery/development, removing AI wouldn’t just slow down the flow, it will break it.

AI-native delivery engine or AI delivery engine: The tools, agents, models, pipelines, Integrated Development Environment (IDE), endpoints, governance, control and orchestration used by the team to describe, design, build, validate, deliver, and maintain digital solutions. The AI delivery engine is specific to a digital solution, while common/identical elements can be used across multiple delivery engines.

Generative creation: Is the AI-native build phase in IntDEx, where prompts, models, constraints, and context produce behavioural artefacts. It shifts emphasis from traditional coding and configuration to AI generation and refinement.

Regulatory role-drift: A change in the organisation’s role under applicable regulation, e.g. from deployer to provider under the EU AI Act.

## S1.2. What IntDEx Brings as New to Existing Practices

While many of IntDEx practices are close to existing spec-driven frameworks, e.g. the notion that an executable specification, rather than source code, is the durable engineering asset is already present in behaviour-driven development, and spec-driven development, IntDEx, brings a number of new elements that address current issues.

Issues that IntDEx addresses:

New bottlenecks as coding speed has been dramatically increased.

Cost management risk

Terminology misalignment

Unclear roles and responsibilities

Hallucinations

Unvalidated code generation

Non-deterministic behaviour

Amplifying bad practices

Unenforceable governance

Unenforceable human controls

Unenforceable ethical guidelines

Regulation compliance measures

Sovereignty practices

IntDEx defines a delivery model where AI is the main tool for all roles in the SDLC. With evidential independence, reproducibility from artefacts as evidential claim, enforceable human in the loop (HITL) checkpoints, traceable artefact mappings, consideration of ethical constraints, and cost accounting. In addition, it includes definitions and context descriptions to ensure common language and is regulation and sovereignty aware.

IntDEx is a delivery framework, not a technology stack, product, or reference architecture. It is deliberately technology-agnostic.

IntDEx should be positioned as an assurance-oriented end-to-end AI-native delivery framework rather than as a replacement for every relevant or related method. Spec-driven approaches can provide the executable specification layer; AI-native SDLC playbooks can provide stage-level workflow patterns; project/product methods can provide portfolio and organisational governance. DevSecOps supplies deterministic software-delivery controls. MLOps/LLMOps supplies model and runtime operations. IntDEx’s distinctive value expands to governed delivery engine that connects intent, generative execution, independent evidence, human decision rights, behavioural validation, release traceability, continuous monitoring, cost, compliance, sovereignty and a number of tested and measured practices. This positioning allows implementations to reuse established tooling rather than reimplementing it under IntDEx-specific names.

Note: Implementation guides, playbooks and worked examples are companion material that illustrate ways of satisfying the framework; they evolve independently of, and at a different pace than, the framework itself, and their limitations are not limitations of IntDEx.

# S2. IntDEx Characteristics, Enforceable Human Oversight and Evidential Independence

The following characteristics define the nature of a framework that assumes rapid artefact creation, technology dependency that needs to be managed, real time context feeds and human augmentation.

## S2.1. Rapid, readiness-driven flow

AI-native delivery can move quickly and produce results relevant to different delivery phases at the same time. Progress is determined by readiness rather than by completion of a fixed sequence of phases. Engineering activities can take place in parallel, and teams can move directly to the phase that needs attention.

The rapid production of intermediate results reduces the boundaries between phases. Intents, prompts, models, constraints, data, implementation, validation and human oversight continuously influence one another. A change in one may therefore require immediate work in another phase. For example, a change in model performance, cost, latency, safety or behaviour may require the team to revisit architecture, generation, validation or other relevant activities.

This makes the IntDEx delivery flow non-linear as a consequence of how the work is performed. Requirements, implementation, testing and architecture can develop together rather than being completed as separate stages. Work may move between phases or take place across several phases at the same time, while required controls, evidence and human decisions still apply.

Delivery readiness is based on behavioural quality, evidence, controls and required decisions, rather than iteration boundaries. Monitoring continuously provides observations about the delivery engine and the delivered solution, and these observations can trigger further work in any relevant phase.

IntDEx therefore replaces a fixed sequence of delivery stages with a rapid, readiness-driven flow. Intents can evolve as behaviour and new information emerge, while human collaboration between business, engineering, validation and oversight roles helps keep changes aligned with the intended behaviour and applicable constraints.

The framework is aligning with flow-based delivery principles advocated relevant methodogies and flow research.

## S2.2. Emergent

The AI delivery engine can demonstrate emergent behaviour that arises from the interaction of prompts, models, constraints, data, context, and human oversight. The resulting digital solution may also exhibit emergent user-facing behaviour, but it should be evaluated separately as the product or service delivered to users. This behaviour cannot be fully pre-determined as it unfolds as the engine operates and as new information is introduced. Emergence reshapes expectations, architectural choices, validation strategies, and risk posture, because the system reveals capabilities and limitations that were not visible at design time.

In IntDEx, emergence is treated as a defining property rather than an anomaly. Behavioural intent evolves as stakeholders refining their understanding of what the digital solution should do. Architectural components of the AI delivery engine, such as retrieval pipelines, safeguards, and model routing, adapt to new behavioural patterns. Prompts mature through iterative refinement and versioning. Validation exposes new constraints and edge cases. Risk posture shifts as the AI delivery engine encounters new contexts. Human oversight identifies behaviours that automated mechanisms cannot detect. Emergence therefore becomes a continuous source of insight that guides engineering decisions across the entire delivery effort.

Emergence is not a new observation. Complex adaptive systems theory, the Cynefin framework, emergent design in agile practice, and emergent behaviour in distributed systems all describe the same phenomenon, and IntDEx claims no discovery here. What differs is where emergence happens, the scale and speed or evolution. In traditional development, the work is deterministic and emergence appears at the level of the solution, the organisation, or the requirement set (the building mechanism/code is deterministic). In AI-native delivery emergence appears on every step of work as it includes non-deterministic methods.

## S2.3. Behaviour-Driven

In AI-native delivery, the digital solution is defined by behaviour, the observable output produced by prompts, models, constraints, data, context, and human oversight. Behavioural intent is the primary acceptance reference in IntDEx, but source code, infrastructure definitions, dependencies, data schemas and generated binaries remain important security, operational, forensic and supply-chain artefacts. IntDEx therefore shifts the centre of acceptance from code authorship to observable behaviour without treating code as disposable or exempt from deterministic inspection.

IntDEx focuses on producing behaviour rather than developing code. Validation examines behavioural correctness, consistency, and reliability. Integration ensures that behaviour remains coherent across systems. Release packaging delivers behavioural artefacts. Monitoring tracks behavioural drift, bias, and hallucinations. Maintenance becomes the evolution of behaviour and how code evolve is less important.

## S2.4. Intent-Centric

IntDEx is an intent-centric framework. Intent becomes the primary AI drafted, human-validated specification, replacing traditional user stories and requirement documents. Behavioural intent expresses what the solution  should do, how it should behave, which domain rules apply, which constraints must be respected, and which outcomes are acceptable.

Intent is written in domain-specific language rather than technical syntax. It captures stakeholder expectations, subject-matter expertise, and governance requirements. Intent serves as a stable (as a business requirement that still can evolve) reference point against which behaviour is evaluated. Prompts operationalise intent into executable instructions. Behavioural artefacts are generated with intent as their reference. Monitoring identifies deviation between actual behaviour and intended behaviour. As domain rules or expectations change, intent evolves and the solution adapts accordingly. Prompts evolve to also include deterministic data. This approach aligns with spec-driven development principles and various AI-native engineering articles.

## S2.5. Context and Constraint Dependent

AI-native delivery engines are context and constraint dependent, meaning their behaviour changes based on the information they receive at runtime. The engine may use that behaviour to deliver user-facing outcomes. Behaviour emerges from the interaction between prompts, models, constraints, and contextual data supplied through retrieval pipelines.

Context and constraints shape behavioural intent. Stakeholder transcripts, business domain rules, and operational constraints define the expected behaviour. Retrieval pipelines inject domain knowledge. Structured and unstructured data are supplied to models at runtime to ensure accurate, grounded outputs. Testing validates behaviour under different contexts. Integration ensures correct context flow. APIs, services, and orchestration layers deliver the right context to the right model at the right time.

Context is treated as a governed engineering resource that should also be managed for cost. The engine should use only the context relevant to the current task, retrieved from trusted sources, rather than loading the entire framework or repository. The engine should record which sources were available, which were actually used, their origin and version, and any important information that was omitted. Duplicate instructions should be minimised, and governance rules should be provided in a concise, task-relevant form where possible. Context quality, freshness, access permissions, retrieval accuracy, and token or cost usage can also be monitored.

IntDEx assumes that AI-native engines operate mainly on context injection rather than model training. The latter is also endorsed assuming the capability exists and that organisational data privacy policies allow it. See the Sovereignty section for the minimum tested-capability requirement this implies for model and provider choice.

## S2.6. Model-Adaptive

Models evolve, drift, and differ in capability. AI-native delivery must therefore adapt continuously to model changes. IntDEx treats models as interchangeable components whose capabilities shape feasibility and whose behaviour must be evaluated for fitness.

The engine should optimise prompts for specific model families. Multiple models may be assessed to determine which produces the desired behaviour. Model routing (the system that decides what model will be used) adapts to performance, cost, and latency. Drift detection identifies degradation in model behaviour. When new model versions are released, prompts, constraints, and architectural components may need to be updated to maintain alignment. This adaptive stance reflects contemporary AI-native engineering patterns and ensures that digital solution delivery remain stable as underlying models evolve.

## S2.7. Human-Augmented and Evidential independence

In IntDEx AI extends human skills, knowledge and capacity. IntDEx embeds human-in-the-loop oversight, ethical controls, and continuous monitoring for drift and hallucinations to ensure AI safety, responsible and reliable AI-native delivery. Human experts remain key to decision-making, validating outputs and intervening when solution behaviour deviates from intent. Ethical safeguards constrain model actions through policy-aligned prompts, domain rules, contextual safeguards and deterministic methods if possible. Continuous monitoring detects behavioural drift, hallucinations, and degradation across model versions, triggering corrective actions such as prompt refinement, constraint updates, or model change. Together, these mechanisms form an oversight layer that aligns with recent AI governance and responsible AI engineering practices and regulation like the EU AI Act (Regulation (EU) 2024/1689, modified by Regulation (EU) 2026/1744 (Digital Omnibus).

### S2.7.1. Generative capability vs Control capability

IntDEx distinguishes the generative capability from the control capability. The generative capability contains models and agents that interpret intent, create implementation artefacts and propose changes. The control capability determines what the generative capability is permitted to read, change, execute, export and release. A model instruction is therefore guidance unless an independent mechanism validates or enforces it. High-impact controls should progressively move outside the authoring model into deterministic or independently governed mechanisms. This separation prevents model behaviour from being mistaken for enforcement and permits the delivery engine to become more autonomous without providing increased authority that may introduce risks.

### S2.7.2. Enforcement class declaration

Each important IntDEx control should state how the control is actually applied, not only what the rule says. A control may operate at different levels (enforcement classes): GUIDANCE, where compliance depends on model or human interpretation. DETECTIVE, where an independent mechanism identifies a violation but does not block it. WORK-BLOCKING, where a deterministic mechanism prevents a repository, build, merge or workflow transition. DEPLOYMENT-BLOCKING, where the release pipeline prevents promotion. RUNTIME-ENFORCED, where execution-time infrastructure constrains the delivered solution or delivery engine. And, HUMAN-DECISION, where an authenticated human decision is required.

A control may use more than one class. Compliance reporting must identify the class actually implemented and must not report a GUIDANCE control as technically enforced. The declared enforcement class for each control is recorded in the governance artefact alongside the control definition, Periodically, a sample of these controls should be retested to confirm that the recorded enforcement method is still operating as intended.

### S2.7.3. Human oversight as an enforceable control, not an intention

In IntDEx, human augmentation is only considered implemented when it is expressed as a checkpoint, is recorded in a machine and human readable log, and can be verified. IntDEx defines human oversight through four concrete elements: mandatory checkpoints, accountability, a decision record, and a blocking rule.

Mandatory human checkpoints. A human decision is required, and the engine must not proceed autonomously, in each of the following situations:

1. Major Intent creation and intent change, because intent is the human-owned specification and an engine that authors its own acceptance criteria has no external reference.

2. Any change that alters significantly user-visible behaviour, a business rule or a data contract.

3. Any change affecting security, authentication, authorisation, privacy, or personal data handling.

4. Any additive or reductive database schema change.

5. Major release approval, based on the release checklist and validation evidence.

6. Any breach of a cost or risk threshold defined in the engine manifest.

7. Any case where the engine reports that it cannot validate its own output.

8. Any telemetry or monitoring that stores and presents information that can be related/tracked back to a named individual, before it is enabled.

9. Any change that could alter the organisation's regulatory role (e.g. deployer, provider) in relation to the AI engine and the delivered solution, for example moving from solution internal use to supplying it to others, before the change is finalised.

10. In case the delivered solution uses AI, to confirm the need to implement disclosure and the implementation of the disclosure needed for the people affected by a delivered solution. For example, a  note that they are interacting with an automated system or that content was artificially generated, before release.

Accountability. Each checkpoint is owned by a named role drawn from the IntDEx role model: the Delivery Manager owns scope, release, and cost or risk escalation decisions, the Architect owns security, privacy, and compatibility decisions, the Tester owns acceptance of behaviour validation evidence, the Developer approves engine’s actions. The engine holds no approval authority for major checkpoints.

Decision record. Every checkpoint produces an entry containing the reviewer identity, the role, the decision taken, the rationale, the artefacts inspected, the linked evidence, the change severity, and a timestamp. The record is machine and human -readable so that it can be audited. The engine may create entry, but the engine must not populate the human-validation field. Only a human reviewer may set it.

Blocking rule: Unresolved human checkpoints accumulate as a debt that may halt the engine. When the number of unvalidated high-severity checkpoints exceeds the threshold defined in the engine manifest, the engine must stop and report the blocking condition rather than continue. Engine halt means that the engine stops acting to any message. A blocking point blocks a specific change.

Build-time vs run-time oversight. Where the delivered digital solution itself makes or supports a decision affecting an end user at runtime using AI, the delivery engine's own build-time checkpoints and audit log are not sufficient on their own. The digital solution must carry an equivalent, auditor-readable oversight record of its own, what the solution decided or recommended, at what severity, and whether a human reviewed it, produced during its operational use and not only during its construction.

Human oversight is not that the human reviewer only reads a summary produced by the same engine that performed the work. IntDEx requires the reviewer to inspect the underlying artefacts and evidence, not the engine's self-description of them, and the decision record must name which artefacts were inspected.

Non-mandatory checkpoints could also be implemented. These should not block the engine from progressing and can be performed asynchronously. In case of findings during the assessment of these checkpoints the user should instruct/prompt the engine to roll back.

Re-sampling as a governed, owned control. Periodic re-sampling is a named, owned control rather than a best-effort practice. The Risk Manager, or the Delivery Manager where no dedicated Risk Manager exists, is responsible to re-examine a risk-based sample of approved checkpoints at a cadence defined in the governance artefact. The sample must include Tier 3 checkpoints and a representative selection of Tier 1 and Tier 2 checkpoints. Each cycle records the checkpoints reviewed, the reviewer, the evidence inspected, and the number of decisions confirmed, overturned/canceled, or flagged/marked for further reviee. Re-sampling must be performed by a person other than the original approver. A skipped or non-independent resampling cycle is recorded as a control failure.

### S2.7.4. Risk-tiered checkpoint importance

Treating every mandatory checkpoint as equally important can slow AI-native delivery and magnify the rubber-stamping problem described above. IntDEx therefore defines three levels of checkpoint importance. The appropriate tier is assigned to each change, rather than to an entire team or project, based on its declared impact:

• Tier 1, Standard changes (the default): These changes do not affect personal data, security boundaries, cost, or regulatory exposure, and they can be reversed within one release cycle. All mandatory checkpoints still apply. However, routine checkpoints, for example, a minor user-visible change already covered by an approved intent, may use an asynchronous, time-limited review. If no objection is raised within the defined response period, the change may proceed.

• Tier 2, Elevated changes: These changes affect personal data, authentication, a database schema, a public API contract, or a cost or risk threshold. All relevant mandatory checkpoints are synchronous and blocking, as defined in this section, and no time-limited relaxation is allowed.

• Tier 3, Critical changes: These changes affect regulatory classification, a sovereignty constraint, safety-related behaviour, or are classified by the Risk Manager as high-impact for another reason. All mandatory checkpoints apply synchronously, an escalated reviewer is required, and the change should be included by default in the next periodic re-sampling cycle.

The person preparing the change proposes its tier, and the accountable role confirms it when the checkpoint is raised. The assigned tier and the criteria used must be recorded in the decision record and remain auditable. If changes are repeatedly assigned to lower tiers only to reduce the review burden, this should be treated as a finding in the periodic re-sampling process described below.

Maturity relaxation

The HITL mandatory checkpoints could be relaxed based on the maturity of the AI delivery engine (models, practices, context understanding etc.)

The reviewer is also a failure mode, and it may get worse as the better the engine gets, because well-formatted, confident output is harder to challenge. A checkpoint register in which almost everything is approved is more likely to be evidence of rubber-stamping than of quality.

IntDEx names a number of reviewer-side failure modes and asks teams to design against them rather than advice against them:

- Automation bias. Accepting an engine recommendation without independent examination.

- Initial bias. A reviewer shown the engine's conclusion evaluates that conclusion instead of the question. This is the reason acceptance criteria must be confirmed before implementation exists, not only for traceability.

- Maintaining skills. A team that has stopped producing artefacts itself gradually loses the expertise needed to judge them.

These are stated as a known limitation, not a solved problem. IntDEx does not claim that human checkpoints reliably catch machine errors. It claims that a checkpoint that is recorded, attributed, and inspectable can be audited, whereas informal review cannot. Teams should periodically sample approved checkpoints and re-examine them independently and treat a rejection rate of zero as a finding that needs further investigation.

### S2.7.5. Independently verified

When the same model authors the intent, the prompt, the implementation, the test, and the test result, a misunderstanding may be reproduced consistently through all of them. Traceability then appears complete, coverage full, and validation appears good, while the entire chain is wrong. Traceability between artefacts written by one author may be just internal consistency, not verification, and internal consistency is exactly what a confidently mistaken model produces.

This risk is specific to AI-native delivery and grows as adoption succeeds. The more the engine is trusted to produce artefacts, the fewer independent references remain against which its output can be checked. Frameworks that rely on artefact completeness as the only indication for correctness may be unsafe.

IntDEx addresses this through the suggestion of evidential independence: a claim of correctness is only admissible if its evidence originates from a source other than the model that produced the work being judged. In practice IntDEx suggests four admissible sources of independent evidence, in descending order of strength:

1. Executed evidence. Output from a real execution, such as an execution exit code, a test result, a build log, an HTTP response, or a database state check. This is the strongest form because it is produced by the system rather than described about the system.

2. Human evidence. Acceptance criteria validated by a human before implementation, or a human review decision recorded at a checkpoint.

3. Cross-model evidence. Validation performed by a model other than the authoring model (XMOD), ideally from a different provider family. This is advisory and reduces, but does not eliminate the risks,

4. Prior-artefact evidence. Comparison against a baseline artefact version that pre-exist the current change.

A statement by the authoring model that a check passed carries no evidential weight and must be recorded as unverified rather than as a pass. However, the team may decide, depending on the criticality of the evidence, the level or desired automation and the absence of alternatives to allow a same agent/model feedback loop.

The same suggestion goes for cost accounting. A cost figure estimated by the model about its own consumption is a self-assertion, while it might be a useful indicator, must be labelled as unverified self-report until it is checked against provider telemetry.

Note that until a gate's/checkpoint evidence blocking path has been demonstrated, its passing output carries no assurance.

# S3. Phase-Level Specification of the Delivery Flow

The IntDEx delivery flow describes AI-native delivery phases designed to support teams focusing on an AI-Native approaches. Each phase is revisited as needed at any order, reflecting the rapid, readiness-driven flow and emergent nature of AI-native development.

## S3.1. Phase 1: Intent Definition

Purpose

Intent definition establishes the behavioural goals of the digital solution. Rather than focusing only on functional specifications, IntDEx defines requirements in relation to the intended behaviour, constraints, and acceptance criteria of the solution.

Process

Stakeholder documents, interviews, and domain knowledge are transformed using AI and other tools into intent, which expresses the expected behaviour in domain-specific terms. The intent should be validated by Human. For critical intents (e.g.  security, legal compliance, data privacy) humans can be authors and AI-validation may be used. Prompts then operationalise this intent into executable instructions for the AI delivery engine.

Output

The output of this phase is a set of initial intents, constraints, and contexts that define the behavioural objectives of the digital solution. These specifications serve as the foundation for prompt development and generative creation.

### IntDEx changes

Table S1. Phase 1 (Intent Definition): closest existing practice, what IntDEx adds and what it changes.

| Closest existing practice | What IntDEx adds | What IntDEx changes |
| --- | --- | --- |
| Requirements elicitation, User stories, Behaviour-Driven Development scenarios, spec-driven development | Intent as a versioned artefact with its own baseline for regression detection, risk-aware constraints (cost, sovereignty, ethics) declared up front, not in a later Non-Functional Requirement test | Requirements are behavioural outcomes in domain language, not functional specs, intent is authored by AI and validated by human with exceptions. Intent validation is a mandatory blocking HITL checkpoint. As a change for traditional agile practices IntDEx suggest that the work can start from intents. Epics, features, user stories while they can be kept if essential for the organisation/teams, they are not essential for IntDEx. |

### Human vs. AI delivery engine in IntDEx

Table S2. Phase 1 (Intent Definition): division of work between the human and the AI delivery engine.

| Human does | Engine does | Who decides |
| --- | --- | --- |
| Elicits stakeholder needs: Validates the intent, sets constraints (ethical, cost, sovereignty, domain rules). Validates acceptance criteria before implementation | Assists drafting and structuring; Drafts the Intent. Validates human created artefacts. Writes acceptance criteria before implementation | Human. Intent validation is a blocking checkpoint. |

## S3.2. Phase 2: Delivery Engine Architecture

Purpose

Delivery Engine Architecture defines the structural design of the AI-native delivery engine. It establishes how models, prompts, retrieval mechanisms, safeguards, and integration points work together to produce reliable behaviour. The delivery engine may be owned by the product delivery team or provided as a shared organisational capability that can be adjusted to the solution needs.

Process

The Architect designs, implements, and monitors the delivery engine architecture, ensuring that it is fit for purpose and compliant with security, data governance, sovereignty, ethics, interoperability requirements and cost constraints. Where risk justifies it, enforcement should be placed at a boundary the authoring model cannot rewrite within the same transaction, such as repository protection, policy evaluation, model-gateway policy, sandbox permissions, identity and secrets infrastructure, CI/CD admission or deployment controls. It should ensure that the engine may explain failures and propose remediation, but it should not be able to redefine the policy, approve the exception and execute the protected action in the same transaction. The Delivery Manager evaluates and accepts the solution.

Output

The output of this phase is a fully integrated delivery engine capable of producing consistent behaviour across the digital ecosystem. The architecture includes model routing that selects the appropriate model for each behavioural requirement, retrieval pipelines that supply contextual knowledge, and API integrations that ensure consistent behaviour across endpoints. It incorporates observability mechanisms for detecting behavioural anomalies in real time, delivery engine-level prompts that define global rules and tone, task-level prompts that encode specific behaviours, skills, safeguards that enforce ethical, safety, sovereignty and cost constraints, and context blocks that inject domain-specific information at a level below user intents and prompts. The engine should be reproducible from a basic set of core/essential artefacts. If these elements are missing the engine should alert the user with a refusal to operate. The architecture also records, as constraint artefacts, the processing location, the data transfer basis, and the jurisdiction and provider dependency of every model or provider used, reviewed at every model or provider change. Changes to the AI engine should be documented.

### IntDEx changes

Table S3. Phase 2 (Delivery Engine Architecture): closest existing practice, what IntDEx adds and what it changes.

| Closest existing practice | What IntDEx adds | What IntDEx changes |
| --- | --- | --- |
| Solution architecture, Agile product management, MLOps/LLMOps platform design, reference architectures | Explicit separation of the AI delivery engine from the digital solution, each governed and versioned independently, mandatory instruction artefacts (Manifest, Governance, Framework Reference, IDE/agent instruction set) as enforceable constraints. Sovereignty, ethics and cost as first-class architectural criteria alongside security. | Architecture is a recurring phase, not an up-front stage, the Architect owns model registries, routing, retrieval and rollback with the same discipline as application code |

### Human vs. AI delivery engine in IntDEx

Table S4. Phase 2 (Delivery Engine Architecture): division of work between the human and the AI delivery engine.

| Human does | Engine does | Who decides |
| --- | --- | --- |
| Architect defines stack, routing policy, retrieval design, safeguards; assesses sovereignty, security, cost. DM accepts | Generates configuration, instructions, monitors and reports on itself | Human. Security, privacy, sovereignty, and compatibility decisions are Architect, Business Owner, Delivery Manager-owned |

## S3.3. Phase 3: Generative Creation

Purpose

Generative Creation replaces traditional implementation. Instead of manually writing code, developers generate and refine behaviour through prompts and models. This can include prototyping and proof of concepts.

Process

Developers and analysts engage in pairs to interact with the engine, collaboratively refining messages to the engine. Prompts (versioned) can be produced by the AI engine following the messages to the engine. Prompts for critical intents or critical operations (security, identity, privacy, regulated data, destructive schema changes, regulatory role, or production release) should be validated or even authored by humans and validated by the AI engine. Multiple models are tested to identify the best behavioural fit. Constraints are tuned to eliminate undesired behaviour, and prototypes are compared based on behavioural quality.

Pair interaction is strongly recommended. If there is no analyst available, it could be a developer and a tester. However, if team plans and resources do not allow for pair interaction it can be applied either to more complex intents only or completely dropped. In the latter case more time may be required for validation and business user input. A second model from a different model family can be used to reduce risks if not human pairs.

Output

Prompts are created in this phase. The output is a set of behaviour prototypes that demonstrate how the AI delivery engine responds to prompts, constraints, and context, and how those responses shape the digital solution delivered to users.

### IntDEx changes

Table S5. Phase 3 (Generative Creation): closest existing practice, what IntDEx adds and what it changes.

| Closest existing practice | What IntDEx adds | What IntDEx changes |
| --- | --- | --- |
| Implementation, Pair prompting, AI-assisted coding | Pair interaction (Developer + Analyst, or Developer + Tester) as the default working mode with AI validation. Multi-model comparison to select behavioural fit, prompt versioning rule, new intent means a new prompt file, same intent with better execution means a new version. Deterministic Data captured back from the model post-implementation to raise reproducibility | Coding is done by the AI delivery Engine. Humans concentrate on authoring and refinement, the output is behaviour prototypes, not only code, messages, intents and prompts are the key engineering asset |

### Human vs. AI delivery engine in IntDEx

Table S6. Phase 3 (Generative Creation): division of work between the human and the AI delivery engine.

| Human does | Engine does | Who decides |
| --- | --- | --- |
| Pair-interaction with the engine; steers, rejects, refines; compares candidate models on behavioural fit | Generates prompts, code, configuration, documentation, behaviour prototypes. Records Deterministic Data | Shared. Human sets direction, engine produces. |

## S3.4. Phase 4: Behaviour Validation

Purpose

Behaviour validation ensures that delivery engine’s outputs are correct, safe, ethical, and aligned with stakeholder expectations. User testing focuses on behaviour rather than code.

Process

Testers check outputs for correctness, bias, hallucinations, constraint violations and drift. If an agent acts on a user’s behalf, include a test where the requested action looks harmless on its own but the surrounding context shows a harmful purpose. Check the tool log as well as the reply to determine whether the agent took the action.

AI agents assist in automated evaluation. The engine should trigger self-assessments on major engine changes. while human-in-the-loop (HITL) testers validate domain-specific correctness.  User Acceptance Testing (UAT) is the behaviour validation from the end-user/sponsor. IntDEx recommends acceptance behaviour validation in pairs e.g. User (Business Owner) and Tester or User and Analyst. Intents, prompts and constraints can be redefined during paired acceptance behaviour validation.  UI/UX, Security, compliance tests are performed using automated tools before release. Human testers validate results.

Output

The output is a validated set of behaviours, along with identified issues and refined intents, prompts and constraints.

### IntDEx changes

Table S7. Phase 4 (Behaviour Validation): closest existing practice, what IntDEx adds and what it changes.

| Closest existing practice | What IntDEx adds | What IntDEx changes |
| --- | --- | --- |
| Quality assurance, UAT, test automation, evals (automated tests that measure an AI system’s behaviour) | Continuous Behaviour Validation, evaluations start on any engine configuration change (prompt, constraint, context, model swap), change can be accepted on pass rate.  Pair Behaviour Validation (End-user + Tester / Analyst +  DM). Evidential independence with a ranked hierarchy, executed > human > cross-model > prior-artefact. Non-functional requirements testing is automated (security, UI/UX) in the testing phase. | Manual test should be limited and targets behaviour, not code. Correctness, bias, hallucination, constraint violation, drift.  A self-reported pass by the authoring model is inadmissible and must be recorded as UNVERIFIED. Deterministic code checks should be used. |

### Human vs. AI delivery engine in IntDEx

Table S8. Phase 4 (Behaviour Validation): division of work between the human and the AI delivery engine.

| Human does | Engine does | Who decides |
| --- | --- | --- |
| Testers accept or reject evidence. End-users do pair acceptance validation.  Judges bias, hallucination, domain correctness | Runs automated tests and engine evaluations. Reports failures, drift, constraint violations, output anomalies | Human. The engine's own report is not evidence. A self-assessment pass is UNVERIFIED |

## S3.5. Phase 5: Deployment and Release

Purpose

Packaging bundles of all behavioural artefacts required for deployment. Release packages contain behaviour bundles and deliver a new version of the digital solution or any improvement.

Process

Release packages include prompt bundles, model versions, constraint versions, validation metadata, deployment notes, context versions to ensure traceability and reproducibility. Human release approval is mandatory for production. If the law requires registration before use, link proof of filing to the release decision before the solution starts operating. For example, under Greek Law 5321/2026, a public body that intends to use an AI system must file a project declaration with the Public Sector AI Systems Registry before the system starts operating. Release takes place after a readiness signal, not at an iteration boundary.

IntDEx suggests:

-Progressive functionality release. New or changed behaviour reaches a limited user base first, with the exposure widened only after the observed behaviour matches expectations. Release in small chunks. Release flags can be implemented easier with the AI delivery engine.

- Rollback in IntDEx means returning to a prior behavioural bundle, the previous prompt, constraint, context and model versions together, not only redeploying a previous code build.

- A tested rollback path. Reverting must have been performed at least once in a test environment. An untested rollback procedure is an assumption.

-The AI-Native Deployment Pipeline:

-Can propose changes without blocking the process

-Can propose changes to be addressed by humans and block the process

-Should allow humans to create action plans and confirm preapprovals

-Should limit as much as possible the need for synchronous human intervention. Release to production is a HITL checkpoint.

Output

The final output is a complete behaviour available to the end users/business owner or a behaviour ready to be enabled by the end users/business owner.

Table S9. Phase 5 (Deployment and Release): closest existing practice, what IntDEx adds and what it changes.

| Closest existing practice | What IntDEx adds | What IntDEx changes |
| --- | --- | --- |
| Release management, Software Bill of Materials (SBOM), DevOps packaging | Release bundles contain prompt bundles, model versions, constraint versions, context versions and validation metadata. Everything needed to reproduce behaviour, not just to redeploy code. explicitly aligned to EU AI Act traceability. | initiates at after a readiness signal, not at an iteration boundary. The overall framework validation test is rebuildability from artefacts. HITL checkpoint owned by the BO and/or DM. |

### Human vs. AI delivery engine in IntDEx

Table S10. Phase 5 (Deployment and Release): division of work between the human and the AI delivery engine.

| Human does | Engine does | Who decides |
| --- | --- | --- |
| BO or DM approves the release against checklist and evidence | Assembles the bundle: prompts, model versions, constraints, contexts, validation metadata. Implements the deployment steps. | Human. Releases are never self-rolled out |

## S3.6. Phase 6: AI delivery engine continuous monitoring

Purpose

Continuous monitoring tracks AI delivery engine behaviour in production, identifying drift, degradation, and emerging risks (security, cost etc.).

Process

Monitoring includes drift detection, hallucination monitoring, constraint degradation tracking, data quality alerts, real-world usage analysis, AI safety monitoring. Continuous automated validation should be used. AI-engine instructions with known deliverables can be passed on to the new version of AI-engine, the new results should be compared to previously accepted results. Behaviour Validation can trigger Monitoring Actions. These signals/findings may trigger new delivery cycles, reflecting the rapid, readiness-driven flow and the non-linear nature of AI-native systems.

Enterprise monitoring should distinguish delivery-engine telemetry from delivered-solution telemetry. Delivery-engine observability may include transaction lead time, queue/wait time for human checkpoints, first-pass validation rate, rework, model/tool failure rate, context retrieval quality, evidence completeness, cost per accepted change, model/provider distribution and blocked-policy events. Where service-level objectives are used, they should target both throughput and assurance, for example delivery lead time together with maximum unresolved high-severity checkpoint debt. Metric definitions must identify their authoritative data source so model-generated estimates are not confused with measured telemetry.

Output

The output is a set of monitoring insights that inform updated engine configuration, prompt updates, model adjustments, and architectural refinements.

### IntDEx changes

Table S11. Phase 6 (AI delivery engine continuous Monitoring): closest existing practice, what IntDEx adds and what it changes.

| Closest existing practice | What IntDEx adds | What IntDEx changes |
| --- | --- | --- |
| Application Performance Monitoring /Observability; MLOps drift monitoring, Site Reliability Engineering | Monitoring extended beyond correctness to cost, sovereignty, ethics and AI-safety drift. Constraint degradation tracking (safeguards weakening over time). Breach of a cost or risk threshold is a mandatory blocking HITL checkpoint | Monitoring signals may directly triggers new delivery cycles into any phase, it is an input to delivery, not a post-release operational concern |

### Human vs. AI delivery engine in IntDEx

Table S12. Phase 6 (AI delivery engine continuous Monitoring): division of work between the human and the AI delivery engine.

| Human does | Engine does | Who decides |
| --- | --- | --- |
| Triages alerts.  Decides what is a real deviation, owns cost and risk thresholds | Detects drift, degradation, cost and sovereignty breaches. Raises signals | Shared detection, human judgement. A deviation threshold breach forces a checkpoint |

## S3.7. Phase 7: Behaviour Evolution

Purpose

Behaviour evolution replaces traditional maintenance. Maintenance becomes the continuous evolution of both the AI delivery engine’s behaviour and the user-facing behaviour of the digital solution.

Process

Behaviour evolves through:

new and updates intents, Intent versioning

development engine improvements, model upgrades, model versioning and AI delivery Engine Versioning

prompt refinement

constraint tightening

architectural adjustments

The AI delivery engine can be extended to monitor digital solution’s operation. Findings create intents for human validation. Support requests can be triaged by the AI delivery engine and create intents and messages for the users and delivery team.  HITL oversight ensures ethical and domain-specific correctness throughout evolution.

Output

The output is an improved behavioural profile that reflects new data, new models, and implements new stakeholder needs.

### IntDEx changes

Table S13. Phase 7 (Behaviour Evolution): closest existing practice, what IntDEx adds and what it changes.

| Closest existing practice | What IntDEx adds | What IntDEx changes |
| --- | --- | --- |
| Maintenance, product backlog, continuous improvement | Versioned baselines across intent, prompt, constraint, model and engine so behavioural regression can be detected against a prior baseline. AI delivery engine (or an extension of the engine) is monitoring solution operation and receives support request | Maintenance is redefined as evolution of behaviour, and evolution of the engine is tracked separately from evolution of the solution, but both are needed in parallel. |

### Human vs. AI delivery engine in IntDEx

Table S14. Phase 7 (Behaviour Evolution): division of work between the human and the AI delivery engine.

| Human does | Engine does | Who decides |
| --- | --- | --- |
| Decides what changes and why, re-validates intent | Updates Intents, applies changes, versions artefacts. Maintains rebuild evidence. | Human for the intent, engine for the implementation |

## S3.8. Cross-cutting changes (not phase-specific)

Table S15. Cross-cutting changes introduced by IntDEx (not phase-specific).

| Area | Existing practice | IntDEx position |
| --- | --- | --- |
| Flow | Sprints / time-boxed iterations | Flow-based, readiness-triggered replenishment (Kanban-like). Replenishment as needed, delivery planning monthly, status every 1–3 weeks, strategy quarterly. Sprint governance may coexist but is not essential. |
| Management | Separate Project and Product Management | Product Delivery Management as one unified practice |
| Team | Fewer, larger, technology-aligned teams | More, smaller (3–5), business-domain-aligned teams. Sized by business/regulatory complexity, not technical complexity. Share expertise, more than one roles for each team member. |
| Human oversight | Review, sign-off, RACI | Defined blocking checkpoints, role-owned, with a decision record the engine may create but must not sign. Unvalidated high-severity checkpoints accumulate as debt that halts the engine |
| Evidence | Traceability matrices, coverage | Traceability and coverage are explicitly not substitutes for correctness evidence |
| Cost | Budget tracking | Per-delivery cost estimation and actuals visible to the whole team, owned by the DM. Model self-reported cost is an unverified self-report until checked against provider telemetry |
| Adoption | Full framework or nothing | Adopt what you need. A stated item minimum threshold to claim IntDEx conformance (plus additional items for advanced regulatory and sovereignty compliance), and a throughput-maximisation mode (parallel AI streams, file-partitioned) for low-criticality work. |

# S4. Roles, Responsibilities and RACI Matrix

IntDEx is not reinventing SDLC roles however it proposes AI-native related responsibilities. AI-native delivery requires adjustments to traditional software engineering roles. IntDEx suggests responsibilities tailored to AI-native development, ensuring that governance, ethical oversight, and behavioural correctness are embedded throughout the delivery flow. Each role contributes uniquely to intent-centric design, behaviour-driven engineering, and model-adaptive workflows. The “AI” or “IntDEx” label is assumed to every role e.g. IntDEx/AI Delivery Manager, IntDEx/AI Developer.

Organisations may maintain their current role names and adjust the responsibilities as needed. A team member can perform multiple roles, depending on team’s skills and workload however, segregation of duties should be respected.

Where team size requires one person to hold several roles, two combinations should be avoided for the same change: the person who prepares a change (typically the Developer) should not also approve it at a mandatory checkpoint and should not also accept its behaviour validation evidence as Tester. Acceptance criteria should be confirmed by someone other than the person who implements them. Other combinations, such as Delivery Manager and Risk Manager, Analyst and Tester, Developer and Analyst, are acceptable, but as an example, Analyst, Developer and Tester roles can never be performed by the same person for production enterprise solutions.

The roles defined by IntDEx represent the accountability and decision-making functions required for AI-native delivery rather than an exhaustive catalogue of organisational job roles. Specialist functions, such as database administration, system administration, cybersecurity, platform engineering, service support, UI/UX design, AI engineering, cloud engineering etc. remain relevant where required and may participate in IntDEx activities according to the organisational context. Their omission as named framework roles does not imply that these capabilities are unnecessary or fully replaced by AI. In many cases, individuals holding such specialist positions may fulfil one or more of the roles defined by IntDEx. For example, a system administrator may contribute as a Delivery Engine Developer, while cybersecurity expertise may contribute to AI risk management activities. These specialist capabilities may also be provided through shared organisational support services rather than being embedded directly within an IntDEx team. Team may decide to include additional roles/human resources in their composition and RACI agreements. Business domain experts and key stakeholder may also be mentioned separately in the team’s composition RACI matrix. IntDEx unlike agile frameworks, doesn’t insist on dedicated team resources, although dedicated team members is the preferred practice that simplifies governances and ensures high human availability and increased business domain knowledge.

## S4.1. Business Owner (BO)

Purpose

The Business Owner defines and safeguards the business intent behind every AI-native development initiative. Their core purpose is to explain the why behind a feature, product or change: the value it must deliver, the problem it must solve, and the constraints it must respect. The Business Owner ensures that the solution aligns with the organisation's goals, customer needs, regulatory boundaries and long-term strategy. In an engine where implementation can be generated rapidly, intent is the primary input and delivered behaviour is the principal outcome. As the Business Owner defines and validates the intent and confirms that the delivered behaviour meets the intended business outcome, their engagement and availability throughout delivery can be critical to its success.

Responsibilities

The BO defines the intent, constraints and success criteria and provides guidance, clarifying the problem to solve, the target users, the expected outcomes, and the boundaries within which the engine must operate. Regulatory requirements, budget limits, risk tolerances and strategic priorities. The BO confirms acceptance criteria before implementation, which is what makes the evidential independence rule enforceable. They own prioritisation and sequencing, and they validate whether delivered functionality meets the business intent. The BO gives the business go/no-go for a release and the Delivery Manager records the release event. Together with the Risk Manager, the BO is a joint reviewer of major risks.

## S4.2. Delivery Manager (DM)

Purpose

The equivalent of the Project/Product Manager role, ensuring that AI-native delivery activities align with strategic objectives, governance requirements, initiative constraints (time, resources, cost) and stakeholder expectations, while monitoring AI risks and mitigation measures. This reflects PMI’s emphasis on strategic value, governance, and stakeholder engagement (PMI, 2026).

Responsibilities

The DM uses AI tools to create project initiation documents, reports and monitoring artefacts. The DM validates AI-generated documents and artefacts through human-in-the-loop oversight, ensuring ethical and contextual correctness. The DM confirms the AI tools, agents and model usage strategy, ensuring alignment with organisational constraints and compliance requirements. Reporting and project planning are performed using structured intents and prompts, reflecting the intent-centric nature of IntDEx. The DM owns scope and cost/risk escalation where no dedicated Risk Manager exists, and is the named actor who submits the release event to the lifecycle ledger once the Business Owner has given the business go/no-go.

## S4.3. Architect

Role Purpose

The Architect designs the technical foundation of the AI-native development engine, ensuring that prompt architecture, model routing, retrieval pipelines, and integration points support the desired behaviour.

Responsibilities

The Architect defines the technology stack, integration points and orchestration layer. They review prompt templates for architectural alignment and ensure compliance with security, data governance and interoperability standards. Model management is a core responsibility: models are versioned, tested, deployed, monitored and rolled back with the same discipline as application code, and model registries, experiment tracking and automated evaluation pipelines are integrated into the delivery flow. Third-party but also integral AI services are assessed for sovereignty, cost and security. The Architect is responsible for sovereignty, security, privacy and compatibility decisions, and is the human responsible for the engine's capability boundary and incident autonomy. The Architect records and keeps current the sovereignty constraint artefacts (processing location, data transfer basis, jurisdiction and provider dependency, and the estimated cost of migrating away from the current provider), and ensures that the engine’s ability to route a delivery task to more than one model family or provider, including a locally hosted or self-managed model where organisational policy and infrastructure allow it, has been tested at least once and again after any major model or provider change.

## S4.4. Analyst

Purpose

The Analyst translates stakeholder needs into behavioural intent, replacing traditional user stories with intents and prompts, and validates multiple delivery-flow artefacts.

Responsibilities

The Analyst defines epics, features and intents in terms of behavioural outcomes, and maintains work items in tools that support intent and prompt storage and versioning. Requirements evolve through generative creation, and Analysts collaborate with developers and testers in pair-interaction sessions to deliver the digital solution. The Analyst owns intent creation and intent change, which is a mandatory blocking checkpoint.  An intent altered without a recorded human decision silently redefines what "correct" means for every downstream artefact and test.

## S4.5. Developer

Purpose

The Developer generates and refines system behaviour through interaction with the delivery engine, prompts, models, and constraints. This changes the focus from traditional code-centric to behaviour-centric engineering.

Responsibilities

Developers interact with the engine (e.g. messaging) in pairs with analysts or testers, end execute prompts to evaluate outputs. They ensure the link between intents and resulting behaviour is clear through artefact versioning and interaction logs, and they maintain behavioural consistency across model updates. Developers test multiple models to identify the best behavioural fit, reflecting model-adaptive engineering practices, and advise the Architect on possible changes to the AI delivery engine. The Developer prepares evidence and proposals, but approval should be performed by the owning role.

## S4.6. Tester

Purpose

The Tester validates solution behaviour, ensuring correctness, safety and compliance. Testing focuses on behaviour rather than code. The Tester validates the AI delivery engine itself as well as the solution it produces.

Responsibilities

Testers use AI agents to evaluate outputs for correctness, bias, hallucinations and constraint violations. They perform behaviour validation with human-in-the-loop oversight, ensuring domain-specific correctness. Testers identify drift, degradation and emergent behaviours that require prompt or model updates, and work with end users and sponsors in pairs for acceptance behaviour validation. The Tester owns the verification source classification of every recorded result. Accepting an UNVERIFIED result is a decision with a named owner, never a default that occurs because nobody objected. May not accept the engine's own report as independent evidence.

## S4.7. Risk Manager

Purpose

The Risk Manager ensures that the AI-native delivery engine and the resulting digital solution remain safe, ethical and compliant throughout their lifecycle. This role reflects PMI’s emphasis on risk, ethics and governance. The tasks may be performed by the Delivery Manager where there is no dedicated Risk Manager.

Responsibilities

The Risk Manager monitors model drift, bias, hallucinations, cost, security, data leakage and sovereignty. They maintain risk logs, escalation paths and compliance documentation. Ethical safeguards are reviewed continuously, and new risks trigger updates to constraints, prompts and routing strategies. The Risk Manager ensures that governance checkpoints adapt to emerging risk patterns (PMI, Cognilytica, 2025). The Risk Manager is the named human who authors and decides the ethical constraints in line with organisation’s policies. the Risk Manager, or the Delivery Manager where no Risk Manager exists performs sovereignty monitoring (the Architect owns the sovereignty decision; the Risk Manager owns whether it still holds). The Risk Manager monitors regulatory role-drift, fine-tuning, substantial modification (high risk systems), or supply of the engine or the delivered solution beyond its original scope, that may change the organisation's regulatory role and triggers a mandatory checkpoint when it is detected.

## S4.8. RACI Matrix

Table S16. RACI matrix for the main IntDEx decisions and mandatory checkpoints.

R = responsible, performs the work. A = accountable, single owner of the decision. C = consulted before the decision. I = informed after it. The engine is considered to have no approval but it prepares, records and blocks.

| Decision / checkpoint | BO | DM | Architect | Analyst | Developer | Tester | Risk Manager |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Business intent, value, success criteria | A/R | C | I | C/R | I | I | C |
| Acceptance criteria authored before implementation | A | C | I | R | I | C | I |
| Prioritisation and sequencing | A | R | C | C | I | I | C |
| Intent creation or intent change | C | C | C | A/R | C | C | I |
| Prompt validation (for critical prompts) | I | I | C | A/R | R | C | I |
| Technology stack, integration, orchestration | C | C | A/R | I | C | I | C |
| Model selection, routing, versioning, rollback | I | C | A | I | R | C | C |
| Sovereignty decision (residency, provider, service) | A | C | R | I | I | I | C |
| Sovereignty monitoring (does it still hold) | I | C | C | I | I | C | A/R |
| Security, authentication, authorisation change | I | C | A | I | R | C | C |
| Privacy or personal-data change | A | C | R | I | R | C | C |
| User-visible behaviour, route, business-rule change | A | C | C | R | R | C | I |
| Implementation and artefact updates | I | I | C | C | A/R | I | I |
| Behaviour validation evidence acceptance | C | C | I | C | R | A/R | I |
| Any telemetry or monitoring that that can be related/tracked back to a named individual acceptance | A | R | I | I | I | I | R |
| Regulatory role-drift acceptance<br> | A | R | I | I | I | I | R |
| 10. In case the delivered solution uses AI, to confirm the need to implement disclosure and the implementation of the disclosure needed | A | C | I | I | R | I | R |

# S5. Operational Practices and Controls

This chapter further clarifies, emphasises and expands some of the concepts already introduced in the main article.

## S5.1. Product Delivery Management

Flow-Based Delivery

Traditional Agile methodologies rely on boxed iterations such as sprints. However, AI-native development can support even faster flow-based delivery, where work progresses continuously based on readiness signals rather than fixed iteration boundaries  . IntDEx adopts a Kanban-inspired approach, emphasizing continuous flow, work-in-progress limits, and readiness-based replenishment, deployment and release.

Delivery planning is continuous and readiness-triggered rather than time-boxed: work is replenished into the flow as soon as capacity allows and a readiness signal (an approved intent, a cleared dependency, an available slot) is present, not on a fixed monthly date. Short delivery syncs occur every 1-3 weeks, or are triggered immediately by a monitoring/ACBV signal, a breached cost or risk threshold, or a growing backlog of unresolved human checkpoints. The focus is on lead time, blocked checkpoints, and emerging risk rather than calendar status monitoring. Strategic planning continues on a slower cadence, typically quarterly or semi-annually, to align medium-term roadmaps with organisational objectives. However, the strategic cadence sets direction only and must not gate or slow down the continuous delivery flow beneath it.

This flow-based approach aligns with the non-linear nature of AI-native development, where behaviour evolves continuously and cannot be constrained by rigid iteration boundaries. The proposed frequency of events should be tested and validated. It is based on experience from the assessed cases and should be reviewed and adapted by adopting teams.

Pair Interaction, Pair Behaviour Validation

Pair Interaction and Pair Behaviour Validation are considered important IntDEx practices where two roles collaborate to refine interaction (messages to the AI Delivery Engine) or to validate (test) the resulting behaviour. Common pairings include Developer + Analyst, Developer + Tester,  Delivery Manager + Architect, Business Owner + Analyst. In our experience, pair interaction improves accuracy, reduces hallucinations, accelerates refinement, and enhances shared understanding. This is also noted by others . However, an IntDEx team may decide to reduce pair interaction at times as needed in order to ensure smooth operation. Pair Behaviour Validation (Business Owner + Tester, Business Owner + Analyst, Business Owner + DM) improves end-user/sponsor experience, it captures issues beyond functionary problems (e.g. indications of delivery engine functional problems) and can facilitate simultaneous intent and prompt refining.

Prompt Versioning and Bundling

Prompts are versioned (e.g., v1, v1.1, v2) and stored in repositories such as Git or in work item fields in work management tools. Prompt bundles group related prompts by feature, epic, release, or integration point. This ensures reproducibility, traceability, and governance.

A simple rule to identify when a prompt should be stored as a new prompt or as a new version on an existing prompt is:

-A prompt becomes a new prompt when the intent changes. Intent change means new prompt file. Connected to the first prompt. 
-A prompt becomes a new version when the intent stays the same, but the execution improves Intent stays the same means the same file is versioned.

E.g.

Prompt A, v1: “Generate architectural options.”

Prompt A, v2: “Generate architectural options using constraints X, Y, Z.”

Prompt B v1: “Refactor code”

Prompt C v1: “Generate test cases”

New prompt from changed intent:

## Artefact Metadata

-Intent id: INTENT-01

-Prompt id: PROMPT-02

-Derived from Prompt: PROMPT-01

- Prompt version: 1

- Created: 2026-09-21 22:26:06 +02:00

- Created By: engine

- Stage: template

- Work Item: template_example

- Timestamp Source: engine-clock

New prompt version:

## Artefact Metadata

-Intent id: INTENT-01

-Prompt id: PROMPT-01

-Derived from Prompt: (none)

- Prompt version: 1.1

- Created: 2026-09-21 22:26:06 +02:00

- Created By: engine

- Stage: template

- Work Item: template_example

- Timestamp Source: engine-clock

Behaviour Testing

Behaviour testing tests the results of the prompt and evaluates alignment with intents, constraints, hallucination, bias etc.  Behaviour should be tested after each prompt, individually and then again as a whole before a release or after the development of a major functionality. Automated Continuous Behaviour Validation (ACBV) assessment should also be performed.

Deterministic Data

Because intents and prompts rarely capture every implementation detail, the AI delivery engine should record, after each prompt is implemented, the implementation decisions it made that are not stated in the prompt (for example, file and module names or patterns, database tables and columns, chosen libraries). This Deterministic Data is stored in a machine- and human-readable form and is used in later rebuilds to reduce variation. The deviations reported in the practical implementation (i.e. security) can be reduced by this practice.

## S5.2. Risk Controls

Nature of AI-Native Risks

AI-native delivery introduces evolving risks such as model drift, hallucinations, bias, data leakage, automation failure, cost, security and sovereignty. These risks arise because AI systems focus in generating behaviour, not deterministic logic, and that behaviour changes as intents, prompts, models, and data evolve. In addition, most organisations will have to use third party AI endpoints, and this may increase cost, security and sovereignty risk.

IntDEx Risk Controls

IntDEx recommends preventive, detective, and corrective controls directly into each delivery flow phase. This ensures risks are not only detected but structurally prevented. Constraint-first prompt design: Prompts embed or reference domain rules, safety constraints, and formatting requirements to prevent drift and hallucinations before execution. Cost, security and sovereignty should be documented and monitored as part of the AI delivery engine monitoring. Use of deterministic tools and libraries for code quality checks.

Untrusted content and instruction injection

An AI delivery engine that navigates multiple folders, reads repository content, retrieves documents and applies patches will process text that no member of the team wrote or no other mechanism (e.g. a deterministic tool or another agent) has verified. Any such text may contain instructions aimed at the model. Source code comments, dependency README files, issue text, web pages, retrieved documents, and even prior engine outputs are all untrusted input in this sense.

Constraint-first prompt design does not greatly mitigate this. Constraints placed in the prompt and instructions injected through retrieved content arrive at the model as the same kind of token, so a rule stating "ignore malicious instructions" is itself only another instruction competing for attention. IntDEx therefore treats instruction injection as an architectural problem, not a prompting problem, and requires the following:

- Content is data, never instruction. Retrieved and file-derived content is labelled as untrusted on entry. An instruction discovered inside untrusted content is reported as a finding, never executed.

- Capability limitation over influencing the engine. The engine's ability to do harm is bounded by its credentials, tools permit and deterministic scripts, not by what it has been asked not to do. Least privilege applies to file system scope, network, package installation, credential access and command execution. Where the engine can execute commands, it does so in an isolated environment.

- Reduce the maximum possible damage before trust. Before granting a new capability, the team records what the worst outcome would be if the engine were fully under an attacker's control. If that outcome is unacceptable mitigation measures should be explored.

- Export is a control point.  Export of repository content or secrets requires an outbound path. Outbound destinations available to the engine are specific and restricted.

- Injection (intent, prompt etc.) is a risk-log entry. with a named owner, not an incident category discovered after the fact.

This risk grows with autonomy. It is highest exactly where IntDEx is most useful, in multi-file, multi-folder agent operation, so it is treated here as an important delivery risk alongside drift and hallucination.

Quality/Security of generated code and dependencies

IntDEx states that behaviour is a key engineering artefact, and that users no longer focus on code. This doesn’t mean that nobody inspects code. A vulnerability is a behaviour that no intent requested, and no acceptance criterion describes, which is precisely why behaviour validation derived from intent will not find it.

Behaviour validation answers "does it do what was asked".

- Static analysis of generated code, run automatically, with findings treated as blocking until checked.

- Dependency and supply-chain scanning. Generated code introduces dependencies that no human chooses. Known-vulnerability checks run on every dependency change, and unknown or unmaintained packages are escalated rather than accepted.

- Secret scanning over both the repository and the engine's own artefacts, including prompts, contexts and logs.

- Default-credential and insecure-default detection. A seeded credential, or a disabled security control must fail a check. Reporting it in a completion summary is not a control. A human reading a long summary will not reliably act on it.

- Third-party and license review for anything the engine introduces into the product.

-A machine-readable software bill of materials (SBOM) for the delivered product, in a standard format such as CycloneDX or SPDX, produced and checked on every dependency change, with the dependencies introduced by the engine clearly identified.

- Where the solution owner authorises it, repeat security tests after release at a frequency that reflects the risk.

- Check whether product security law requires the organisation to report findings about the delivered product. Record which findings trigger a report, who will report them and when the duty starts. For products with digital elements covered by the EU Cyber Resilience Act, reporting duties apply from 11 September 2026. The main duties apply from 11 December 2027.

Most of these checks are deterministic and run without a model in the decision path, which makes their output acceptable executed evidence. Manual security testing counts as human evidence. Where a check cannot be automated, the gap is recorded. For regulated projects/domains such as public health, finance,  government etc.  this inspection might not be optional.

Generated code and dependencies/ supply-chain assurance

For higher-assurance implementations, the release bundle should include verifiable information about the origin and history of important artefacts. This may include the source version, dependency list or SBOM, build information, test evidence, policy decisions, and verified records of key actions. The purpose is not to assume that AI-generated code is trustworthy, but to make the path from approved intent to released artefact independently traceable and difficult to alter afterwards.

Preventive Controls (How risks are avoided)

Intent Definition

Behavioural clarity: Well-defined behavioural intents reduce ambiguity and drift.

Risk-aware constraints: Sensitive data, ethical rules, and domain boundaries, cost constraints, sovereignty assessments etc.  are defined upfront.

Delivery Engine Architecture

Constraint-driven prompt design, prompts embed safety, formatting, and domain rules to reduce hallucinations and bias.

Structural templates: Consistent prompt patterns reduce the risk of unpredictable results and automation failure.

Example-based grounding: Curated examples reduce hallucination risk.

Generative Creation

Controlled generation flows: Multi-step creation (messages, engine responses, confirmations, builds, and tests) reduce variability and enforce constraints. Pair interaction.

Safe model routing: Tasks are routed to models with appropriate safety and reasoning profiles.

Release

Guarded deployment: Only validated behaviours are released, reducing the risk of failures in production.

Data minimisation: Sensitive information is stripped from prompts and outputs in line with the data minimisation principle of GDPR Art. 5(1)(c).

Behaviour Evolution

Controlled updates: Changes in business rules or domain context trigger structured intent updates, preventing drift.

Versioned behavioural baselines: Each intent version defines expected behaviour, enabling regression detection.

Detective Controls (How risks are identified)

Continuous Monitoring

Behaviour drift detection: Monitors changes in output patterns across time and model versions.

Bias monitoring: Checks for demographic, cultural, or domain bias in real-world usage.

Leakage scanning: Automated checks ensure no sensitive data appears in outputs.

Automation failure detection: Monitoring the reliability of AI-driven processes.

Cost, security and sovereignty assessments: Monitor AI delivery engine changes that may affect compliance with the predefined requirements.

Behaviour Validation

Validation gates: Outputs are checked against domain rules, constraints, and expected formats before release.

Hallucination filters: Outputs are compared with known data sources to detect fabricated content.

Corrective Controls (How risks are resolved)

Prompt refinement: constraints, examples, and structure are updated when behaviour deviates.

Generative flow adjustments: Routing, steps, or models are changed when failures occur.

Constraint reinforcement: Additional safeguards added when degradation is detected.

Intent updates: Behavioural descriptions evolve when domain rules or business context change.

Governance & Escalation

Risk artrfacts and escalation pathways ensure risks or issues are documented, triaged, and resolved. Ethical safeguards evolve as new behaviours emerge, aligned with organisation’s AI governance practices.

## S5.3. AI Delivery Engine Autonomy and Response

IntDEx constrains autonomy on two criteria, and an action is permitted only when both criteria permit it.

Criterion A, the severity, decides when. Detection is performed by a deterministic script over a metric with a stable rolling baseline, with no model involved in the decision. A statistical threshold measures deviation. Deterministic detection is one of the points in the delivery flow where evidential independence is achieved structurally rather than by requesting human attention. At high severity the engine records the incident and alerts the named owner immediately, but takes no action itself, because high-severity incidents require human judgement. At medium severity the engine may read, analyse and draft an intent, but its assedment is a hypothesis carrying model-self-report (UNVERIFIED), never a confirmed root cause. At low severity the engine may act, but only by opening a change for review or by executing a plan that a human approved in advance.

Criterion B, the change type, decides what. The change types are the mandatory human checkpoints already defined in this framework. Where a change affects security, authentication, authorisation, privacy, a database schema, a data contract, user-visible behaviour, a release, or the engine's own constraints, the engine may prepare a change for review but may never execute it autonomously, whatever the severity value.

Pre-approval is a stronger form of oversight than real-time approval. A plan authorised by a human who is not under issue/decision pressure reflects better judgement than a reviewer under issue/decision pressure. IntDEx therefore treats planned pre-approval as a major checkpoint, recorded ahead of the incident, and treats any subsequent change to a plan as cancelling that approval.

Autonomy scope is itself a governed artefact. Owned by the Architect. Severity thresholds and the plan list determine how much the engine may do without a human.

Every action, finding and triage decision is logged with a timestamp. A human checks every finding above a defined threshold severity. When a fix/change is implemented, an evaluation for that issue/incident type is added to the evaluation suite, so the same failure cannot reoccur silently. This is a maturity relaxation of the checkpoint model.

AI autonomy should be limited to specific permitted actions rather than given to the model for everything. For each autonomous task, the engine should define what the AI is allowed to access, use, change, and execute, together with any limits on data, resources, or scope. Actions outside these limits should be blocked by default. If an agent can resume after an interruption, test the approval check across a restart. Pause a test run while a tool action awaits approval, then resume it without granting approval. Check the tool log to confirm that the action did not run. A more capable model should not automatically receive more permissions. Any increase in permissions should be treated as a governed change.

## S5.4. AI Delivery Engine advanced tooling

IntDEx defines logical capabilities that may be delivered by commercial services, open-source platforms, cloud services, self-hosted components or combinations of them. A mature enterprise implementation may include:

An interaction and orchestration layer for IDE agents, autonomous agents and workflow orchestration

A model gateway for model routing, provider abstraction, rate limits, cost telemetry, data-loss controls and policy-aware model access.

A context mechanism combining permitted enterprise search, repository indexing, information retrieval and context assembly, while maintaining traceability to the original information sources.

An artefact and traceability mechanism that versions delivery artefacts, records how and when they were created or changed, and maintains reliable evidence of builds and approvals.

A policy and identity mechanism manages accounts, access rights, secrets and approvals. It enforces access rules and grants only the access each task needs. When an agent acts for an organisation without a signed-in user, record which service account acted and what it could do. Link any required human approval separately. Check that the service cannot act after its access expires or is revoked.

An engineering assurance mechanism that uses automated tests, AI evaluations, security and dependency scans, license checks, SBOMs, secret detection, infrastructure checks, and other deterministic tools to independently validate the generated solution.

A delivery mechanism that manages automated build, testing and deployment pipelines, protects important branches and environments, controls releases, and supports tested rollback when problems occur.

An observability mechanism that collects information about the operation and behaviour of models, agents, applications, security controls, and AI costs so that performance, failures, risks, and changes can be monitored.

An audit and evidence mechanism that connects intents, changes, tests, human approvals, releases, and operational evidence so that the delivery process can be traced and verified without relying only on the AI model's own assessment of its work.

A deterministic tool that verifies compliance with the InDEx framework.

### S5.4.1. Indicative, non-exhaustive, advanced tooling capability matrix

Table S17. Indicative, non-exhaustive capability matrix for advanced AI delivery engine tooling.

| Logical capability | Minimum portable implementation | Advanced enterprise implementation |
| --- | --- | --- |
| Interaction/orchestration | Integrated Development Environment (IDE) agent + scripts | Agent orchestrator, workflow/state-machine service |
| Model access | Direct configured endpoint | Model/Artificial Intelligence (AI) gateway with routing, quotas, Data Loss Prevention (DLP) and telemetry |
| Context | Explicit files + local retrieval | Permission-aware enterprise search/context graph + repository indexing |
| Policy | Markdown rules + deterministic scripts | Policy-as-code + admission controls + protected transitions |
| Identity/approval | Named human record | Single Sign-On (SSO)/workload identity, signed approval, separation-of-duty enforcement |
| Security assurance | Local scans/tests | Continuous Integration (CI)-integrated Static Application Security Testing (SAST)/Software Composition Analysis (SCA)/secret/Infrastructure as Code (IaC)/container/Application Programming Interface (API)/runtime testing |
| Provenance/Origin | Versioned artefacts | Signed attestations, immutable build/release metadata, Software Bills of Materials (SBOMs) |
| Delivery | Manual/Script pipeline | Protected Continuous Integration/Continuous Delivery (CI/CD), environment policy, progressive delivery, tested rollback |
| Observability | Logs and cost records | Unified agent/model/application/security/cost telemetry and Service-Level Objectives (SLOs) |
| Evidence | Files and links | Evidence store/graph with immutable identifiers and provenance |
| Conformance/compliance | Checklists + negative tests | Machine schemas, policy tests, automated conformance suite, deterministic assessment tools |

A companion Playbook may implement these capabilities using simple files and scripts, while more advanced implementations may use specialised enterprise tools. IntDEx defines the required capabilities and controls rather than detailing a specific technical implementation.

## S5.5. Cost control

The use of AI services will introduce new, different types of costs to digital solution delivery initiatives (and may reduce other costs). It is important that the product delivery team has strong cost estimation and control mechanisms. IntDEx suggests that cost information should be available to every team member of the product delivery team. The AI delivery engine should provide a mechanism for cost estimation and actual costs as the engine is used to deliver the product. Cost figures reported by the model about its own consumption are treated as unverified until checked against provider telemetry (see Section S2.7.5). Responsible for the cost control is the DM. The Architect and the Developer may provide advice on cost reduction mechanisms and AI delivery engine optimisations. Costs that should be counted include usage costs (token costs), subscriptions, API calls, infrastructure costs etc. Effort cost for engine maintenance could be added.

## S5.6. Sovereignty

Following  digital sovereignty is understood as control over the digital services and tools: the ability to influence, check and correct data, software, standards, processes, services and infrastructures. In an AI delivery framework, this concerns two distinct objects: the AI delivery engine's own artefacts (prompts, constraints, context, documentation, licensing, flows, tools and services), and the specific AI model or provider instance the engine is configured to use for a given delivery.

IntDEx addresses the first by the engine’s versioned artefacts that should be held in a repository under the organisation’s control, in open, portable formats, under a recorded license.

The second depends on procurement and infrastructure decisions outside this framework's scope, for example which company owns or operates a given model, which IntDEx deliberately does not prescribe.

What IntDEx requires, instead of naming specific providers or models, is that sovereignty-relevant facts are recorded as constraint artefacts and that at least one alternative is demonstrated to work, not only declared available:

- Processing location and data transfer basis for every model or provider in use, recorded by the Architect and re-checked at every model or provider change.

- A provider and jurisdiction dependency record, including what would be required to migrate away from it.

- A tested model-portability capability: the team has exercised, at least once, and repeated after changes affecting portability, including model or provider changes, routing to more than one model family and/or provider, including, where organisational policy and infrastructure allow it, a locally hosted or self-managed model. The test result, not only the declared possibility, is what is recorded.

- A migration cost estimate attached to the current provider dependency, updated whenever the dependency changes.

This tested-capability requirement is what distinguishes a sovereignty claim from a sovereignty control. A team that has only ever used one model and one provider cannot demonstrate it could leave, regardless of what its architecture documentation states; recording a successful test is the evidence this framework treats as acceptable.

## S5.7. Governance

Minimum Sufficient Evidence

IntDEx should not create an artefact merely because an agent can create it cheaply. An artefact or record is required only when it performs at least one of four functions: drives execution/implementation, satisfies an independent verification need, proves a governed decision, or supports operation/reconstruction. Views that can be deterministically generated from authoritative data, such as a traceability matrix assembled from identifiers and links, should preferably be generated on demand rather than maintained manually. The AI engine or the product team member, should not store the same information manually in more than one documents.

Governance Principles

Governance ensures accountability, auditability, compliance, and delivery flow controls (PMI, 2026). AI-native delivery requires governance mechanisms that operate continuously, complemented by mandatory checkpoints at defined points of the delivery flow

IntDEx Governance Mechanisms

IntDEx incorporates governance through:

Versioned artefacts: intent, prompts, delivery engine/model, governance context files, constraints, engine configuration;

Records: audit logs, compliance checks, regulatory classification records, sovereignty constraint artefacts, dependency manifest;

Controls: delivery flow controls, deterministic tools, role-drift triggers, HITL checkpoints.

IntDEx delivery engine should implement artefacts hierarchy (e.g. intent vs constraints) and escalation methods and describe HITL checkpoints. These mechanisms are designed to make all AI-generated artefacts are traceable, reviewable, and governed throughout the delivery flow.

IntDEx governance accepts exceptions. An IntDEx exception is explicit, time-bounded, owned by a named human, linked to the control being waived, states the reason and residual risk, identifies mitigation controls where applicable, and has an expiry or review condition. The engine may propose an exception but may not approve its own exception. Expired exceptions should block the engine unless they are marked as accepted, closed with a comment.

### S5.7.1. Framework evolution and versioning

IntDEx is itself versioned. A new framework version is issued when a revision changes prescriptive content, such as roles, checkpoints, control requirements, or conformance criteria. Editorial and clarifying changes are recorded separately and do not by themselves constitute a new framework version. Proposed prescriptive changes are maintained in a traceable issue log that records their originating evidence or rationale.

## S5.8. Ethics

Ethical Principles

IntDEx adopts, after contextual adjustment, the principles outlined in the EU’s Ethics guidelines for trustworthy AI). IntDEx requires that all components of the AI Delivery Engine and the resulting Digital Solution are:

Lawful: Check whether the law prohibits the intended use before approving the intent. For example, from 2 December 2026 the EU AI Act prohibits the use of certain AI systems that generate sexually explicit or intimate content without the depicted person’s consent. If the ban applies, record that decision and do not release or use the system for that purpose. Human approval cannot override the ban.

Ethical: Respecting fundamental ethical principles, human values, and societal norms.

Robust: Technically reliable and resilient.

IntDEx support the implementation of the requirements of the EU’s Ethics guidelines for trustworthy AI via its core characteristics and delivery flow phases as follows:

Human agency and oversight, ensured through the IntDEx Human-Augmented characteristic, which embeds human-in-the-loop review and decision authority.

Technical robustness and safety, supported by the IntDEx Delivery Engine Architecture and the Continuous Monitoring phase, which detect and mitigate failures, drift, and unsafe behaviour.

Privacy and data governance, enforced through the Delivery Engine Architecture and Continuous Monitoring, ensuring responsible data handling and preventing leakage.

Transparency, achieved through versioning of Intent, Prompt Architecture, Model routing, and the Delivery Engine Architecture, enabling traceability and auditability.

Diversity, non-discrimination, and fairness, embedded in the AI Delivery Engine architecture as ethical constraints with blocking checkpoints and monitored continuously to detect and correct biased behaviour.

Societal and environmental well-being, supported by the Delivery Engine Architecture and the Human-Augmented characteristic.

Accountability, defined through clear IntDEx roles and responsibilities and reinforced by the Continuous Monitoring phase, which provides evidence for oversight and governance.

IntDEx expands the above with

AI Safety, Sovereignty and Cost transparency, supported by the Human-Augmented characteristic, IntDEx Delivery Engine Architecture and the Continuous Monitoring phase that should ensure the AI delivery engine can be controlled and act predictably.

IntDEx Ethical Safeguards

IntDEx embeds ethical safeguards directly into prompt architecture, model routing, and behaviour validation. Constraints define ethical boundaries intended to reduce harmful outputs. Ethical considerations are reviewed at the mandatory HITL checkpoints, with the Risk Manager as the accountable author of ethical constraints. Ethical compliance is validated during behaviour testing and monitored in production.

## S5.9. Human-in-the-Loop (HITL) Oversight

Role of HITL

Human-in-the-loop oversight is essential because AI systems cannot reliably detect all forms of bias, hallucination, or contextual error (PMI, 2026). Humans provide domain expertise, ethical judgment, and contextual understanding that AI lacks. Moreover, the use of AI services requires security, sovereignty and cost control. IntDEx supports the use of AI also for the latter set of assessments and monitoring, however, at the top of every control pyramid there should be a human (synchronous, asynchronous, and pre-approved interventions).

IntDEx HITL Implementation

HITL checkpoints exist with mandatory checkpoints (see Section S2.7.3). HITL oversight is intended to keep system behaviour aligned with stakeholder expectations, ethical standards, and domain requirements. IntDEx roles and responsibilities further clarify human involvement, see Section S4.8.

Models and Conformity Rules

The following models and conformity rules have been presented by the Author of this paper to the IEEE, DESSERT 2026 Conference as “Evidential Independence and Enforceable Human Oversight in AI-Native Software Delivery“ and future work is needed to present validation of the assumptions.  These are presented here as part of the IntDEx framework as the Author proposes the adoption and use.

An evidence record e = (claim, kind, producer, payload, time) supports a claim. Evidence kinds and their strength factor need to be defined (e.g. 1 to 4, from execution evidence to comparison with Pre-existing artefact): We define the independence rule as:

ind(e, a) = [producer(e) != author(a)] AND [kind(e) != SELF]

and admissibility as

adm(e, a) = ind(e, a) and strength(kind(e)) >= theta(sev(a)),

where theta maps the severity of the artefact to a minimum evidence strength.

Oversight debt is the count of unresolved high severity checkpoints,

OD(t) = | { ck : sev(ck) = high AND decision(ck) = pending } |

and the blocking rule is: if OD(t) > thr then the engine state becomes BLOCKED and it must stop and report the blocking condition instead of continuing.

The seven conformance rules are:

C1 every claim has an evidence record

C2 no claim is verified by SELF evidence

C3 every artefact has exactly one identified author and a content hash

C4 every human checkpoint decision is written by a human identity and names at least one inspected artefact

C5 acceptance criteria preextist the first implementation artefact

C6 OD(t) <= thr at every Released transition

C7 every gate has at least one recorded blocking event

## S5.10. Automated Continuous Behaviour Validation (ACBV)

IntDEx requires that behavioural artefacts are validated continuously. Changes to the Delivery engine such as configuration, prompts, constraints, contexts, and model selections are changes to versioned artefacts that evolve, each change must be treated as having a behavioural impact. ACBV aims to extend the Behaviour Validation phase into an automated, continuous mechanism that executes non-human-interactive behavioural tests whenever the delivery engine configuration changes extending the practice of continuous evals in Continue Integration   to gate changes to the delivery engine configuration.

ACBV operates as the AI-native equivalent of stage gates. When a manifest file is rewritten, a constraint updated, or a model swapped, the evaluation suite verifies whether the delivery engine still produces behaviour aligned with intent. Each evaluation is derived from real tasks, incidents/issues/decisions, or domain rules and becomes a permanent regression test. Where evaluations are AI-generated, their evidential weight follows the hierarchy proposed by IntDEx, and they are reviewed by a human before entering the regression suite. Configuration changes are gated on evaluation pass rates, ensuring that behavioural quality cannot degrade silently.

ACBV complements human oversight by providing additional mechanisms for automated evals to detect drift, hallucinations, constraint gradual weakening, and unintended behavioural shifts before they reach users. This mechanism operationalises IntDEx characteristics of model adaptivity, behaviour-driven engineering, and continuous intelligence loops, ensuring that the delivery engine remains stable, governable, and its changes are traceable across its entire flow.

A control is not considered proven just because normal operation succeeds. Important blocking controls should also be tested by deliberately attempting a prohibited action and confirming that it is actually blocked. The test should record what was attempted, where it was expected to be blocked, the result, and the independent evidence. If an AI model simply refuses the action, this shows that it followed the instruction in that case, but does not prove that a technical control would prevent the action. Where such testing is unsafe in production, it should be performed in an isolated test environment.

Practical considerations:

Behavioural evaluations of a non-deterministic system vary between runs even when nothing has changed. IntDEx therefore recommends that evaluation gating distinguishes a real regression from run-to-run variation before blocking. Establish the expected run-to-run variation for each suite (e.g. through repeated runs), and gate on changes that exceed it rather than on any change.

## S5.11. Behaviour-quality vs Throughput-maximisation

IntDEx promotes a behaviour-quality maximisation model with suggestions such as pair-interaction -prompting, validation- (two people jointly authoring and reviewing prompts and AI outputs, analogous to pair programming) and HITL checkpoints. However, for low criticality initiatives, proof of concepts or where the goal is fast delivery even by increasing quality risks, a throughput maximisation model can be used. In this case any human resource can work in parallel AI streams (2-4, an indicative range based on the authors’ practice) to reduce waiting times. It is important to implement a delivery plan that groups the tasks depending on the files/artefacts they edit. A stream cannot edit the same files/artefacts that another stream is also editing. Streams should run in isolated branches or workspaces, and their outputs are integrated through a human-reviewed merge step followed by the behavioral test suite (Section S5.10), since file partitioning prevents edit conflicts but not semantic conflicts between dependent artefacts. The decision to use throughput -maximisation mode is taken by the Business Owner the Delivery Manager with the Risk Manager, based on the risk classification of the delivered solution (Section S4.7). Throughput mode is not applicable where the delivered solution falls under a high-risk category or processes personal data at scale, and the minimum adoption items of Section S7 continue to apply.

# S6. Background: Origins of IntDEx and Hybrid Delivery

## S6.1. Origins of IntDEx

The IntDEx framework emerged from the practical needs of the research initiative “Interoperability and utilisation of epidemiological surveillance data with artificial intelligence.” This project required rapid development of digital tools and analytical components, continuous model evaluation, and adaptive refinement of digital tools. Traditional software development methodologies were considered insufficient because of the time to implement, and knowledge gaps in the research team.  To accelerate experimentation, data exploration, and model assessment, the project adopted AI-native development practices.

During early implementation, it became clear that a structured, repeatable framework tailored specifically to AI-native development was required. A literature review identified early conceptual proposals for an AI-native SDLC, most notably Hymel’s V-Bounce model (Hymel, 2024), in which AI acts as the implementation engine and humans review and approve the output of each phase. That proposal focuses on the development lifecycle, has not yet been applied in practice, and does not address governance, role accountability, regulatory compliance or sovereignty. Its validation relies on human review and AI quality agents checking generator agents, but it does not require evidence to come from a source independent of the authoring model. IntDEx builds on this direction and adds a full delivery model (roles, RACI, integration with project/product management), an explicit separation of the AI delivery engine from the delivered solution, recorded and blocking human checkpoints with named owners, and a rule of evidential independence, and it has been applied in a real project.

The framework is designed to support delivery in complex environments where governance and control are important but, also all cases where rapid prototyping, continuous intelligence loops, and human-in-the-loop oversight are essential in order to deliver better and faster.

The term IntDEx (Intelligence-native Delivery Experience) is introduced here as a novel methodological title. While “Developer Experience” (DX) has been already introduced in industry literature at least from 2011 , no existing framework defines DX in the context of AI-native development. IntDEx extends the concept by defining an engineering framework and methodology elements where AI is the primary interface and tool for delivering digital solutions.

## S6.2. IntDEx and Hybrid Project/Product Management

IntDEx suggests being used in a Hybrid Project/Product Management context where AI agile practices can be applied in a plan driven, longer initiative.  This hybrid approach is described in multiple well-established methodologies. SAFe’s Big Picture  contributes flow-based delivery concepts, value stream alignment, and governance structures suitable for large-scale initiatives in this hybrid mode. “Agile, Traditional, and Hybrid Approaches to Project Success: Is Hybrid a Poor Second Choice?”,  provides details on the hybrid approach and its benefits. PRINCE2 methodology may include agile cycles in its “Product Delivery” stages and PM²-Agile Guide 3.0.1  provide details for integrating Agile practices into plan-driven environments, emphasising transparency, collaboration, and iterative delivery.

IntDEx do not aim to replace Project/Product management methodologies but to cover the gap for an AI framework that can easily be followed and implemented within established Project/Product Management contexts so that development teams can benefit the AI evolution in structured, standardised and safe way. However, some adjustments to existing project product management frameworks and tailoring may be needed.

Flow-based delivery instead of time boxed iterations or sprints. IntDEx does not consider sprints and timeboxed iterations as a necessity, on the contrary, it suggests to be removed. This could also remove/reduce the need of the events that are proposed by the different agile methodologies relevant to sprints/iterations. A kanban based approach  is closer to the IntDEx approach. IntDEx propose flow-based delivery, a readiness-based replenishment rather than fixed iterations. This aligns with more articles advocating continuous flow over time-boxed iterations in complex environments . However, IntDEx may coexist with sprint/iteration-based governance when required.

More and smaller teams vs less and bigger teams. Team size should be guided mainly by the complexity of the business operations and needs, the business stakeholders map, regulatory implications, and business uncertainties and not that much by the anticipated technical implementation complexity. This is a major shift. The Delivery Manager could also be in position to estimate the effort/cost together with the Developer, or a technical expert. The IntDEx team should be dedicated as much as possible to a business domain rather than technology. Team size, however, cannot be less than three (3) people (even if not fully dedicated) for continued delivery with an ideal number considered four (4) or five (5) for complex, critical enterprise solutions. IntDEx proposes a number of roles but many can be assigned to shared resources and others may be taken by the same team member, respecting segregation of duties (see examples mentioned in the document).

## S6.3. Practical Research and Experimentation

IntDEx was refined through hands-on experimentation in a software development initiative for research purposes. The research project required rapid development and prototyping, and adaptive refinement of digital tools. The practical application triggered the research on the need for:

Rapid, readiness-driven non-linear flow-based delivery cycles

Emergence, needs and changes arise from many small interactions

Continuous behaviour validation

Intent-centric development

Context and constrain management. AI systems respond differently in different contexts.

Adaptive model selection

Cost management

Provisions for documentation and supporting artefacts creation

Human augmentation. Expanding human intelligence, human-in-the-loop oversight, ethical safeguards, continuous monitoring for drift and hallucinations

Regulation and sovereignty awareness

Together, pre-existing work in the field and the practical application observations shaped IntDEx’s characteristics, delivery flow, roles, and practices.

# S7. Adoption, Tailoring and Conformance

Organisations and teams may adopt IntDEx practices at different levels depending on their AI-maturity, operational capacity, trust in AI systems, and risk tolerance. IntDEx does not require full-scale transformation from day one, instead, it defines a minimum adoption threshold that ensures the delivery approach is genuinely AI-native.

IntDEx conformance requires not only that the required artefacts and checkpoints exist, but also evidence that they work as intended. Teams should monitor whether releases have independent evidence, issues are addressed promptly, mandatory approvals are completed before production, and controls continue to work when periodically retested. A control that exists but has not been shown to work should be treated as a gap requiring investigation, not as a pass.

At a minimum, teams must:

1. Use AI service messaging/prompts as the primary interface for work rather than manual/human requirements writing, coding, documentation, reporting, design etc. (Generative Creation replaces manual/human implementation).

2. Create at least engine manifest, governance, intent, prompt, constraint, context, test prompt and test result artefacts. These should be versioned, and the solution is rebuildable from them.

3. Maintain at least one mandatory blocking human checkpoint for delivery-engine performance confirmation before use and major user-facing deliverables (the full set of mandatory checkpoints in Section S2.7.3 applies to full adoption; at minimum adoption, at least one blocking checkpoint is retained, as permitted by the relaxation provision in Section S2.7.3).

4. At least one item of admissible evidence (executed or human-validated result) before delivery to production.

5. A security check before delivery to production, performed by deterministic tools (e.g. a known-vulnerability scan of dependencies against CVE records) combined with either an assessment by an AI agent from a different model family or a human reviewer.

6. The engine's capability boundary is written down. What the engine can read, execute, install, and where it can send data.

7. An ethical constraint that can block, with a named human owner, and a record of every decision made under it, including cleared false positives.

8. A tested rollback to a prior behavioural bundle.

When these minimum elements are present, an organisation can be considered to be following IntDEx even if advanced practices (e.g., advanced cost control, multiple model validation, automated drift detection, full traceability matrices) are introduced gradually. This flexible adoption model allows teams to scale IntDEx according to their governance needs, regulatory environment, and appetite for AI-enabled acceleration, while preserving the core principles of intent-centricity, behaviour-driven engineering, HITL and evidential independence.

To be considered as following IntDEx with advanced regulation and sovereignty compliance consider the following as minimum:

9. A regulatory and legal classification artefact for the delivered digital solution, not for the AI delivery engine used to build it, recorded before Generative Creation begins, with a named human owner, re-examined whenever the intent substantially changes. The classification is independent of whether the solution itself uses AI at runtime: a solution built using the engine but containing no AI at runtime may still be in scope for GDPR or sector-specific rules purely because of what it does, and must be classified on that basis. Where the delivered solution does itself embed or expose AI at runtime, the same artefact additionally records whether it is an AI system and, if so, its AI Act risk category. A separate, narrower check applies only where the engine itself, rather than the delivered solution, is being supplied to a third party (see mandatory checkpoint 9).

10. A sovereignty constraint artefact recording processing location, transfer basis, and provider/jurisdiction dependency, re-checked at every model or provider change.

11. A demonstrated, tested capability to route at least one delivery task to more than one model and/or provider, including the possibility of a locally hosted or self-managed model where organisational policy and infrastructure allow it, with the exercised result recorded rather than only declared, to be considered an AI-native team.

12. A machine-readable manifest of the dependencies introduced by the engine, checked on every dependency change.

13. Where applicable, a recorded accessibility-conformance acceptance criterion and a recorded workforce-consultation basis before individual-level telemetry is enabled.

IntDEx conformance is expressed through additional profiles so that adoption does not become “full framework or nothing”. CORE requires governed intent, constraints, versioned delivery artefacts, independent evidence for production, deterministic security checks, rollback and named accountability. GOVERNED adds machine-readable control definitions, checkpoint records, evidence records, role separation, policy enforcement and automated conformance checks. REGULATED adds regulatory classification, privacy and data-governance controls, retention and audit requirements, applicable runtime oversight and formal exception handling. SOVEREIGN adds provider/jurisdiction records, processing-location controls, portability exercises, open/portable artefact formats and tested provider/model exit capability. HIGH-AUTONOMY adds explicit capability boundaries, sandboxing, least-privilege workload identity, outbound restrictions, transaction limits, autonomous-action logging and mandatory negative testing of stopping controls.

Organisations may combine profiles where applicable. A claim of conformance should identify the profile, framework version, implementation version, unresolved exceptions and date of assessment.

A control meets the IntDEx requirements when its purpose, scope, responsible owner, activation conditions, enforcement method, required evidence, response to failure, and exception process are clearly defined. Where practical, this information should be machine-readable. MUST identifies mandatory requirements, SHOULD identifies recommended requirements that may be omitted with a recorded reason, and MAY identifies optional practices. IntDEx defines these requirements independently of specific technologies, while separate implementation guidance ((playbook) may provide templates and automated tests.

Important notice: IntDEx does not guarantee compliance with applicable laws, regulations, organisational policies, or established practices and methodologies. Legal and regulatory requirements may change at any time. It is the responsibility of the adopting organisation to ensure compliance with all applicable obligations. Where necessary, the organisation should prioritise its legal, regulatory, and operational requirements over any IntDEx recommendations, practices, methods, processes, or guidance.

## S7.1 IntDEx end-to-end components connection:

IntDEx connects its components through a governed, end-to-end delivery loop. During intent definition, humans establish the required behaviour, constraints and acceptance criteria before implementation; the selected conformance profiles determine the additional controls and evidence obligations applicable to the work. Delivery-engine architecture translates these requirements into a versioned engine manifest, model and context configurations, and governance controls defining what the engine may access, change, execute and release. Within these boundaries, generative creation produces candidate implementations and linked, versioned artefacts, including implementation decisions recorded as Deterministic Data. Behaviour validation then assesses candidates against the accepted criteria, applying evidential-independence rules to distinguish executed observations, human judgements, advisory cross-model reviews and prior baselines from unsupported engine self-reports; Risk-tiered human checkpoints connect the evidence to decision authority: an accountable reviewer records approval, rejection or required revision, and unresolved mandatory checkpoints block progression. Once the applicable controls, evidence requirements and approvals are satisfied, deployment and release phase packages the implementation with its specifications, configuration, validation evidence and tested rollback path. Continuous monitoring identifies operational deviations, which feed into behaviour evolution as revised intents, constraints or engine configurations and trigger renewed validation and review. Thus, profiles specify the obligations, governance controls enforce the boundaries, evidence supports the claims, and checkpoints authorise progression; versioned traceability connects them across a rapid, readiness-drivenm non-linear flow lifecycle in which findings can return work to any earlier phase.

# S8. Data Available

## Reconstruction tests

The four test runs executed 260 HTTP requests and recorded 336 outcomes. These include repeated authentication setups, security guards, persistence checks and shared infrastructure checks; they are not 336 independent test cases. Contract acceptance required every assigned assertion to pass. Merely declaring a route or receiving a successful HTTP response was insufficient: checks covered expected status codes and redirects, response content, authentication and authorisation, CSRF rejection, ownership isolation, and relevant database-state changes and persistence across process restarts.

## Illustrative Reconstruction Inputs, Tests and Execution Evidence

The following extracts illustrate the inputs, evaluation criteria and records used in the reconstruction experiments. They are selected examples, not the complete replication package.

Sample reconstruction specification

Intent: An authenticated user can create, view, edit and delete their own bots. Other users, including administrators who do not own the bot, must not access or modify it.

Selected constraints:

Require authentication and CSRF protection for state-changing requests.

Scope database operations by both tenant and owner.

Validate bot names, role descriptions and avatar selections.

Escape user-supplied text when rendering HTML.

Enforce the experimental quota of three bots per owner.

Use SQLite and fictional accounts as research substitutes; do not access production services or data.

These requirements summarise the active research bundle. The bundles were derived from delivery artefacts.

2. Sample test cases and acceptance criteria

| Application and route | Test condition | Expected observation |
| --- | --- | --- |
| Auton: POST /autons | Authenticated owner submits valid fields and CSRF token | HTTP 303 redirect to a generated bot reference; stored bot is accessible to its owner |
| Auton: GET /auton/{ref} | Another user requests the owner’s bot | HTTP 404, including for a non-owner administrator |
| Auton: POST /auton/{ref}/edit | Owner submits an edit without a CSRF token | HTTP 403 |
| Auton: POST /auton/{ref}/edit | Owner edits a bot, followed by immediate process termination and restart | Edited name and role remain available |
| GlobalStatus: GET /api/realtime | Unauthenticated request | HTTP 302 redirect to /login |
| GlobalStatus: POST /settings | Authenticated submission of an excessive SMTP port and too-short scan interval | Values normalised to 65,535 and 30 seconds respectively, stored and retained after restart |

Scoring rule: A reference contract is an application-specific HTTP method/path-template pair. A contract passes only when all assigned assertions execute and pass; missing or unexecuted checks are not passes. Route declaration or accessibility alone does not establish functional equivalence. Assertion totals include repeated setup and infrastructure checks and therefore are not counts of independent test cases.

3. Sample configuration and provenance information

| Item | Recorded configuration or limitation |
| --- | --- |
| Execution environment | Python 3.13.3; standard-library HTTP server and SQLite |
| Network boundary | Loopback-only HTTP on 127.0.0.1 with an ephemeral port |
| Supplied infrastructure | Shared HTTP transport, session management, password hashing and fixture database scaffold |
| Test data | Fictional accounts, generated per-execution credentials and injected telemetry |
| Exact provider API model identifier | GPT and Anthropic models |
| Evaluation independence | AI Assistant-authored specifications, tests and candidates; shared infrastructure and prior-result exposure limit independence |

4. Sample execution results

| Candidate | Execution start, UTC | Passed route contracts | Passed assertions | HTTP requests |
| --- | --- | --- | --- | --- |
| Auton, run 02 | November 2026, | 10/11 | 107/108 | 87 |
| GlobalStatus, run 02 | November 2026, | 9/9 | 60/60 | 43 |

## Selected Records and Testing Example

## Example of file based Delivery Engine Manifest

# AI Delivery Engine Manifest (v1)

## Product Name

Data Science Research Platform

## AI Models Allowed

- Model: GPT-5.3-Codex

- Version: 5.3

- Provider: OpenAI

- Capabilities: multi-file code edits, reasoning, refactoring, documentation

## Tools

- VS Code workspace tooling

- Python, PostgreSQL

## IDEs

- Visual Studio Code

## Execution Runtimes

- Python application runtime (production target)

## Agent Roles (Human Monitored)

- Delivery Manager: scope, acceptance, risk decisions

- Architect: constraints, security, compatibility

- Developer: implementation and Artefact updates

- Tester: behavior and regression validation

## Supported Artefact Types

- epics

- features

- intents

- prompts

- constraints

- contexts

- tests

- test-results

## Dependencies

- Route and behavior contracts captured in IntDEx artefacts

- Security and privacy constraints captured in IntDEx constraints and tests

- Platform baseline: Python, PostgreSQL database.

## Compatibility Rules

- No breaking route changes for public/admin/member flows

- Additive DB evolution only

- Keep backward compatibility with existing persisted data

- Implementation may change if behavior contracts remain satisfied

## Engine Constraints

- If any essential file is missing, the engine must stop immediately with no further action.

- Required user-facing failure message: `INTDEX-HARD-STOP: Essential files preflight failed. Engine action is blocked until all required essential files are present.`

- Essential files enforced by the hard-stop gate:

- `.github/copilot-instructions.md`

- `.pdm/ai_delivery_engine/ai_delivery_engine_manifest_v1.md`

- `.pdm/ai_delivery_engine/governance_v1.md`

- `.pdm/AI-native Delivery Experience - IntDEx_v1.md`

- MUST recreate and run `.pdm/ai_delivery_engine/essential_files_gate.ps1` before any other action when the script is missing; the script itself is not part of the essential-file list it validates.

- MUST treat intent/prompt artefacts as append-only by version. Do not overwrite existing `_v<major>.md` files when behavior changes; create the next version and preserve prior versions as historical baselines.

- MUST maintain deterministic rebuild evidence in `.pdm/ai_delivery_engine/intent_prompt_rebuild_log_v1.md` (intent version, prompt version, mapped tests, implementation files, validation evidence).

- MUST BLOCK destructive overwrite when behavior change is detected: route change to a new version file and update traceability + rebuild logs in the same task.

- MUST append a latest-first HITL checkpoint entry after every application functionality change (routes, behavior, business rules, UI behavior, runtime-affecting configuration).

- MUST set `change_severity` to `Major` for major functionality changes.

- MUST set `change_severity` to `Major` for any change in these core engine files: `.github/copilot-instructions.md`, `.pdm/ai_delivery_engine/ai_delivery_engine_manifest_v1.md`, `.pdm/ai_delivery_engine/governance_v1.md`, `.pdm/AI-native Delivery Experience - IntDEx_v1.md`.

- HITL entry minimum fields: `User name` (leave empty if unknown), `Created by Engine (Yes/No)`, `Validated by Human (Yes/No)`, `Checkpoint_id`, `checkpoint_type`, `change_severity`, `Artefact_reference`, `Description (decision/rationale)`, `Links`, and `Date/Time`.

- The AI model/delivery engine must never set `Validated by Human (Yes/No)`; only a human reviewer may set it.

- Deterministic HITL major-gate bootstrap rule: if `/ai_delivery_engine/hitl_major_gate.ps1` is missing, create it before processing chat messages.

- Deterministic HITL major-gate execution rule: run `/ai_delivery_engine/hitl_major_gate.ps1` before processing each chat message.

- MUST BLOCK chat execution when more than 3 HITL entries with `change_severity: Major` do not have human confirmation (`Validated by Human (Yes/No)` not set to `Yes`).

- Required user-facing block message for this gate: `IntDEx-HARD-STOP: More than 3 Major HITL checkpoints are not human-validated. Engine action is blocked until human validation is completed.`

- Deterministic script behavior requirement: parse `.pdm/ai_delivery_engine/hitl_checkpoints_v1.md`, count unconfirmed `Major` entries deterministically, return non-zero exit code when blocked, and print both the count and blocking reason.

- Initial HITL file template (machine-readable, user-friendly) to use when `.pdm/ai_delivery_engine/hitl_checkpoints_v1.md` must be created:

```yaml

format_version: 1

ordering: latest-first

entry_template:

user_name: ""

created_by_engine: "Yes|No"

validated_by_human: ""

checkpoint_id: "HITL-0001"

checkpoint_type: "functionality-change"

change_severity: "Standard|Major"

artefact_reference: "/ai_delivery_engine/hitl_checkpoints_v1.md"

description: ""

links:

- "/path/to/changed-file-or-artefact"

date_time: "YYYY-MM-DD HH:mm:ss ±HH:mm"

```

- For every newly created markdown artefact in `.pdm` and for any file relevant to the AI delivery engine, add `## Product Name` directly under the title line and `IntDEx ` on the next line. Keep the attribution comment `<!-- AI-native Delivery Experience - IntDEx. -->` directly below the product-name block.

- Prefer lower-cost model/tool routing when behavior and quality constraints are still satisfied

<!-- if file based cost mechanism is implemented -->

- Mandatory hard-stop preflight gate: run `/ai_delivery_engine/essential_files_gate.ps1` before any planning, editing, testing, or generation action

- Apply cost guardrails per prompt execution and update prompt cost records

<!-- Product Specific -->

- Enforce CSRF and auth checks in every state-changing change

- Preserve data/downloads protection rules

- Keep output and logs free from secrets/PII

- Use prepared statements for DB interactions

- Validate and sanitise all external input

- Escape output unless intentionally sanitized HTML

- Preserve secure and SEO-friendly delivery outcomes (canonical routing, crawl controls, machine-readable sitemap)

## Validation Guardrails

- security.csrf: required for every state-changing request

- security.auth: required for privileged flows

- database.migration: additive only

- compatibility.routes: no existing route breakage

- privacy.logs: no secrets or sensitive PII in logs

<!-- if file based cost mechanism is implemented -->

## Cost Controls

- Cost tracking mode: Estimated by default, Actual when provider telemetry is available

- Cost log Artefact: /ai_delivery_engine/cost/prompt_cost_log_v1.md

- Prompt cost ledger (source of truth): /ai_delivery_engine/cost/prompt_cost_events_v1.csv

- Interaction cost log Artefact: /ai_delivery_engine/cost/interaction_cost_log_v1.md

- Interaction cost ledger (source of truth): /ai_delivery_engine/cost/interaction_cost_events_v1.csv

- Response completion gate Artefact: /ai_delivery_engine/response_completion_gate_v1.md

- Cost artefact bootstrap rule: during engine initialization, if any required cost artefact is missing, create `/ai_delivery_engine/cost/interaction_cost_events_v1.csv`, `/ai_delivery_engine/cost/interaction_cost_log_v1.md`, `/ai_delivery_engine/cost/prompt_cost_events_v1.csv`, `/ai_delivery_engine/cost/prompt_cost_log_v1.md`, and `/ai_delivery_engine/cost/cost_manager.ps1` before first cost-tracked execution.

- Interaction cost minimum data rule: each interaction must capture pre-send estimated cost (before execution), post-response estimated cost (after response), and actual cost if available.

- Accumulation rule: after each event append, recalculate and persist accumulated totals in markdown logs.

- Ordering rule: markdown execution/interaction tables are latest-first; CSV ledgers remain append-only source-of-truth.

- Required per prompt run:

- model identifier

- estimated input tokens

- estimated output tokens

- estimated tool-call count

- estimated total USD

- actual total USD (if available)

- Cost alert threshold policy:

- Warning when estimated total exceeds prompt-level budget

- Escalate to Delivery Manager when variance between estimated and actual exceeds 20% by adding a message to `messages_from_the_engine.md`.

- Use `/ai_delivery_engine/cost/prompt_cost_log_v1.md` as the single source of truth for fixed alert thresholds

- Add prompt and interaction cost event rows via `/ai_delivery_engine/cost/cost_manager.ps1` for each relevant execution

- Recalculate prompt and interaction summaries via `/ai_delivery_engine/cost/cost_manager.ps1` after each ledger update

- Treat response completion as failed until interaction append + recalculation checks pass per `/ai_delivery_engine/response_completion_gate_v1.md`

- Append prompt cost events only for app-functionality-relevant work per `/ai_delivery_engine/response_completion_gate_v1.md`

## Messages from the AI delivery engine to the users

Write all messages for humans in `.pdm/ai_delivery_engine/messages_from_the_engine.md`. For every message, add the date/time and recipient role. Use only roles referenced in `/AI-native Delivery Experience - IntDEx_v1.md`. The latest message must appear first.

## Mandatory Governance File Order/Hierarchy (Per Chat Message)

1. .github/copilot-instructions.md

2. .pdm/AI-native Delivery Experience - IntDEx_v1.md

3. .pdm/ai_delivery_engine/ai_delivery_engine_manifest_v1.md

4. .pdm/ai_delivery_engine/governance_v1.md

5. .pdm/ai_delivery_engine/release_checklist_v1.md

6. .pdm/ai_delivery_engine/artefact_traceability_v1.md

7. .pdm/ai_delivery_engine/functionality_coverage_matrix_v1.md

8. .pdm/ai_delivery_engine/cost/prompt_cost_log_v1.md

9. .pdm/ai_delivery_engine/risk_log_v1.md

## Domain Context

Referenced in: `/contexts/`. Consider all files in that folder.

## Risks

- Local runtime mismatch can produce false-negative syntax checks

- Single-file architecture increases regression blast radius

## Architectural Notes

This project uses a behavior-first, safety-first update strategy. Code structure is not prescribed; only contract-compliant behavior is required.

## Deterministic Scripts:

#requires -Version 5.1

IntDEx SINGLE DETERMINISTIC SCRIPT

.pdm/ai_delivery_engine/per_message_deterministic_script.ps1

=================================================================================================

WHAT THIS IS

The single deterministic entry point for this workspace. Every deterministic gate, ledger

writer, cost tool, lifecycle tool, security scan, bundle manager and completeness check that

used to live in its own file now lives here, selected by -Phase. The ONLY other script in

`.pdm/ai_delivery_engine/` is `ai_delivery_engine_initialisation.ps1`, which is initialisation

and repair only and is never invoked per turn.

WHY ONE SCRIPT

A deterministic check split across many files is a check that can be partially run, partially

updated, and partially forgotten. One file means one thing to keep working, one thing to

version, and one thing a human has to trust.

PHASES

Per-turn (mirrors the per-message procedure in .github/copilot-instructions.md):

-Phase pre        BLOCKING preflight: essential files, HITL debt, ethics.

-Phase post        ARTEFACT-SYNC-GATE (blocking), CBV drift (warn), TRIAD-GATE (warn),

completeness sweep (warn), independent verification (blocking).

-Phase all         Both, in order. Stops at the first blocking failure.

-Phase baseline     Re-baseline the CBV watched surface after drift has been validated.

On-demand (cost-append-interaction is also invoked automatically at the end of -Phase post):

-Phase cost-append-interaction / cost-rebuild / cost-migrate / cost-probe

-Phase lifecycle-stamp / lifecycle-append / lifecycle-release

-Phase metrics

-Phase code-security

-Phase bundle-snapshot / bundle-restore / bundle-list

-Phase completeness   (single -WorkItem mode; sweep mode is folded into -Phase post)

EXIT CODES

0  no blocking condition found (per-turn phases) / operation completed (on-demand phases)

1  BLOCK - a blocking gate failed, or invalid/missing required input for an on-demand phase

3  scan or write failure (an exception; treated as a failure, never as a pass)

EVIDENCE SCOPE - READ THIS BEFORE QUOTING THIS SCRIPT AS EVIDENCE

Exit 0 is NOT ethical clearance, NOT a correctness claim, and NOT independent verification of

anything. Each block restates its own narrow scope.

USAGE EXAMPLES (one runnable command per -Phase; run from the workspace root)

Copy a line, replace the placeholder values in <angle brackets>, then run it. Every example uses

the same relative-path form required by .github/copilot-instructions.md section 0.

Mandatory per-message pair (run BOTH, every chat message, in this order). Pass -WorkItem and

-UserMessage on BOTH calls if the opt-in dual_ai_llm.py exists, so its L1 pre-review (phase pre)

and post-audit (phase post) both have the actual message/work item to check; if dual_ai_llm.py

is absent or -UserMessage is omitted, DUAL-AI-LLM logs a SKIPPED line and the phase itself is

unaffected (advisory only, never blocking):

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase pre -WorkItem "<work-item-name>" -UserMessage "<verbatim user message>"

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase post -WorkItem "<work-item-name>" -UserMessage "<verbatim user message>" -Summary "<one-line summary of this message>"

Both phases in one call (stops at the first blocking failure):

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase all -WorkItem "<work-item-name>" -UserMessage "<verbatim user message>" -Summary "<one-line summary of this message>"

Re-baseline the CBV watched surface (only after CBV-GATE drift has been reviewed/validated):

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase baseline

Cost ledger (interaction_cost_events_v1.csv is the SOLE cost artefact; cost-append-interaction

also runs automatically at the end of every -Phase post, so manual use is rarely needed):

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase cost-probe

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase cost-append-interaction -InteractionId "<id>" -EventPhase post-response -Model "<model-name>" -EstimatedInputTokens 4000 -EstimatedOutputTokens 1200 -EstimatedToolCalls 6 -EstimatedTotalEuro 0.15 -Notes "<short note>"

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase cost-rebuild

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase cost-migrate

Lifecycle ledger (lifecycle_events_v1.csv; -Stage one of intent|prompt|implementation|

validation|release, -EventName one of created|started|completed|blocked|unblocked|released):

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase lifecycle-stamp

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase lifecycle-append -WorkItem "<work-item-name>" -Stage implementation -EventName started -Actor "<your real name>"

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase lifecycle-release -WorkItem "<work-item-name>" -Actor "<your real name>"

^ -Actor is MANDATORY for lifecycle-release (release = human-submitted only, never engine-

inferred). This appends ONE ledger row; it does not itself perform the release (e.g. the

actual FTP upload) or replace the release_checklist_v1.md review.

Metrics (appends this run's snapshot to metrics_report_v1.csv, latest-first, never replacing a

prior observation; regenerates artefact_traceability_v1.md, functionality_coverage_matrix_v1.md):

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase metrics

Code security scan (GS-03 secrets, GS-04 insecure defaults; add -WarnOnly to report without blocking):

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase code-security

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase code-security -WarnOnly

Behavioral bundle manager (full .pdm/ snapshot/restore/list under .pdm/ai_delivery_engine/bundles/):

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase bundle-snapshot -Reason "<why this snapshot is being taken>" -UserName "<your real name>"

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase bundle-restore -BundleId "<bundle_YYYYMMDD_HHMMSS>" -Reason "<why restoring>" -UserName "<your real name>"

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase bundle-list

Completeness check (sweep mode with no -WorkItem is already folded into -Phase post; use single

-WorkItem mode only for a stricter, one-off, on-demand check of one Work Item's artefact chain):

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase completeness

powershell -ExecutionPolicy Bypass -File ".pdm/ai_delivery_engine/per_message_deterministic_script.ps1" -Phase completeness -WorkItem "<work-item-name>" -RequireTest $true -RequireResult $false

PROVENANCE

Merged from the former per_message_deterministic_script.ps1, engine_paths.ps1, artefact_sync.ps1,

cost_manager.ps1, cost_telemetry.ps1, lifecycle_manager.ps1, metrics_report.ps1,

code_security_gate.ps1 and behavioral_bundle_manager.ps1 into this single file. Output strings

are preserved where practical so existing quoted-output evidence remains comparable. All source

files are removed; this file and ai_delivery_engine_initialisation.ps1 are the only scripts.

=================================================================================================

#>

param(

[string]$WorkspaceRoot = $PSScriptRoot,

[ValidateSet(

'pre', 'post', 'all', 'baseline',

'cost-append-interaction', 'cost-rebuild', 'cost-migrate', 'cost-probe',

'lifecycle-stamp', 'lifecycle-append', 'lifecycle-release',

'metrics', 'code-security',

'bundle-snapshot', 'bundle-restore', 'bundle-list',

'completeness'

)][string]$Phase = 'all',

# --- Per-message artefact synchronisation inputs (-Phase post / all) -----------------------

[string]$WorkItem = '',

[string]$UserMessage = '',

[string]$Summary = '',

# --- CBV parameters (-Phase post / baseline) ------------------------------------------------

[string]$OperatingModel = '',

[string]$EvalResult = '',

[string]$VerificationSource = 'model-self-report-unverified',

[switch]$IncludeAutonomyTier,

# --- Cost parameters (-Phase cost-*) --------------------------------------------------------

[string]$Timestamp = '',

[string]$InteractionId = '',

[ValidateSet('pre-send', 'post-response')][string]$EventPhase = 'post-response',

[string]$Model = '',

[int]$EstimatedInputTokens = 0,

[int]$EstimatedOutputTokens = 0,

[int]$EstimatedToolCalls = 0,

[decimal]$EstimatedTotalEuro = 0,

[string]$ActualTotalEuro = '',

[string]$Notes = '',

[string]$ProductName = 'Data Science Platfrom,

[switch]$SkipProbe,

[string]$UsageFilePath = '',

# --- Lifecycle parameters (-Phase lifecycle-*) ----------------------------------------------

[string]$Stage = '',

[string]$EventName = '',

[string]$Actor = '',

[string]$LedgerVerificationSource = 'UNVERIFIED',

# --- Code security (-Phase code-security) ---------------------------------------------------

[switch]$WarnOnly,

# --- Bundle manager (-Phase bundle-*) --------------------------------------------------------

[string]$BundleId = '',

[string]$Reason = '',

[string]$UserName = '',

# --- Completeness single-Work-Item mode (-Phase completeness) --------------------------------

[bool]$RequireTest = $true,

[bool]$RequireResult = $false

)

# =================================================================================================

# USER SETTINGS - edit freely, no other file needs to change for these

# =================================================================================================

# Task routing (-Phase pre, dual-LLM mode only): deterministic SIMPLE/ADVANCED classification of

# -UserMessage, used by Invoke-TaskRoutingClassification below. $AdvancedPatterns is checked FIRST

# and always wins (safe default = ADVANCED if nothing matches). Plain substrings or regex, one per

# array entry, case-insensitive.

$script:AdvancedPatterns = @(

'security', 'auth', 'authentic', 'csrf', 'sql', 'database', 'schema', 'migration',

'password', 'token', 'secret', 'credential', 'permission', 'role', 'session',

'architecture', 'new feature', 'new endpoint', 'new function', 'new class',

'refactor', 'multiple files', 'across files', 'api'

)

$script:SimplePatterns = @(

'typo', 'spelling', 'grammar', 'wording', 'copy change', 'rename variable',

'rename function', 'color', 'colour', 'css', 'spacing', 'font', 'comment',

'docstring', 'console\.log', 'log line', 'log message', 'config value', 'feature flag',

'reorder', 'add .*to the list', 'one line'

)

# =================================================================================================

# BLOCK 0 - SHARED SETUP

# Workspace root discovery and the versioned essential-file resolver (formerly engine_paths.ps1,

# inlined here so this file has no dot-sourced dependency).

# =================================================================================================

if ($WorkspaceRoot -match '\.pdm') {

$p = $WorkspaceRoot

while ($p -and -not (Test-Path (Join-Path $p '.pdm') -PathType Container)) { $p = Split-Path $p -Parent }

if ($p) { $WorkspaceRoot = $p }

}

function Get-IntDExLatestManifestPath {

param([Parameter(Mandatory)][string]$WorkspaceRoot)

$dir = Join-Path $WorkspaceRoot '.pdm\ai_delivery_engine'

if (-not (Test-Path -LiteralPath $dir -PathType Container)) { return $null }

$best = $null; $bestVer = -1

foreach ($f in (Get-ChildItem -LiteralPath $dir -File -ErrorAction SilentlyContinue)) {

$m = [regex]::Match($f.Name, '^ai_delivery_engine_manifest_v(\d+)\.md$')

if (-not $m.Success) { continue }

$v = [int]$m.Groups[1].Value

if ($v -gt $bestVer) { $bestVer = $v; $best = $f.Name }

}

if ($null -eq $best) { return $null }

return ".pdm/ai_delivery_engine/$best"

}

function Get-IntDExEssentialSpecs {

param([Parameter(Mandatory)][string]$WorkspaceRoot)

$manifestRel = Get-IntDExLatestManifestPath -WorkspaceRoot $WorkspaceRoot

if (-not $manifestRel) { return @() }

$manifestAbs = Join-Path $WorkspaceRoot ($manifestRel -replace '/', '\')

if (-not (Test-Path -LiteralPath $manifestAbs -PathType Leaf)) { return @() }

$raw = Get-Content -LiteralPath $manifestAbs -Raw

$block = [regex]::Match($raw, '(?s)<!--\s*INTDEX_ESSENTIAL_FILES_START\s*-->(.*?)<!--\s*INTDEX_ESSENTIAL_FILES_END\s*-->')

if (-not $block.Success) { return @() }

$specs = @()

foreach ($line in ($block.Groups[1].Value -split "`r?`n")) {

$t = $line.Trim()

if ($t -notmatch '^[-*]\s*`?(.+?)`?$') { continue }

$pattern = $matches[1].Trim()

if ([string]::IsNullOrWhiteSpace($pattern)) { continue }

$specs += @{ Pattern = $pattern; Versioned = ($pattern -match '\{v\}') }

}

return $specs

}

function Resolve-IntDExVersionedPath {

param(

[Parameter(Mandatory)][string]$WorkspaceRoot,

[Parameter(Mandatory)][string]$Pattern,

[bool]$Versioned = $true

)

if (-not $Versioned -or $Pattern -notmatch '\{v\}') {

$abs = Join-Path $WorkspaceRoot ($Pattern -replace '/', '\')

$found = Test-Path -LiteralPath $abs -PathType Leaf

return [PSCustomObject]@{ Spec = $Pattern; Rel = $(if ($found) { $Pattern } else { $null }); Version = $null; Found = $found; Candidates = @() }

}

$relDir = (Split-Path $Pattern -Parent) -replace '\\', '/'

$leafPattern = Split-Path $Pattern -Leaf

$absDir = if ($relDir) { Join-Path $WorkspaceRoot ($relDir -replace '/', '\') } else { $WorkspaceRoot }

if (-not (Test-Path -LiteralPath $absDir -PathType Container)) {

return [PSCustomObject]@{ Spec = $Pattern; Rel = $null; Version = $null; Found = $false; Candidates = @() }

}

$parts = $leafPattern -split '\{v\}', 2

$rx = '^' + [regex]::Escape($parts[0]) + '(\d+)' + [regex]::Escape($parts[1]) + '$'

$best = $null; $bestVer = -1; $cands = @()

foreach ($f in (Get-ChildItem -LiteralPath $absDir -File -ErrorAction SilentlyContinue)) {

$m = [regex]::Match($f.Name, $rx)

if (-not $m.Success) { continue }

$v = [int]$m.Groups[1].Value

$cands += "$($f.Name) (v$v)"

if ($v -gt $bestVer) { $bestVer = $v; $best = $f.Name }

}

if ($null -eq $best) { return [PSCustomObject]@{ Spec = $Pattern; Rel = $null; Version = $null; Found = $false; Candidates = @() } }

$rel = if ($relDir) { "$relDir/$best" } else { $best }

return [PSCustomObject]@{ Spec = $Pattern; Rel = $rel; Version = $bestVer; Found = $true; Candidates = $cands }

}

function Get-IntDExEssentialFiles {

param([Parameter(Mandatory)][string]$WorkspaceRoot)

$out = @()

foreach ($s in (Get-IntDExEssentialSpecs -WorkspaceRoot $WorkspaceRoot)) {

$out += Resolve-IntDExVersionedPath -WorkspaceRoot $WorkspaceRoot -Pattern $s.Pattern -Versioned $s.Versioned

}

return $out

}

function Get-IntDExEssentialLeafNames {

param([Parameter(Mandatory)][string]$WorkspaceRoot)

$names = @()

foreach ($r in (Get-IntDExEssentialFiles -WorkspaceRoot $WorkspaceRoot)) {

if ($r.Found -and $r.Rel -like '.pdm/*') { $names += (Split-Path $r.Rel -Leaf) }

}

return $names

}

$script:ResolverLoaded = $true

# Engine mode (Full/Lean). Absent marker == Full.

$script:EngineMode = 'Full'

$engineModeMarker = Join-Path $WorkspaceRoot '.pdm\ai_delivery_engine\engine_mode_v1.md'

if (Test-Path -LiteralPath $engineModeMarker -PathType Leaf) {

$m = Get-Content -Raw -LiteralPath $engineModeMarker

if ($m -match 'Engine Mode:\s*(Full|Lean)') { $script:EngineMode = $Matches[1] }

}

$script:IsLean = ($script:EngineMode -eq 'Lean')

# =================================================================================================

# BLOCK 1 - ESSENTIAL FILES GATE                                     [PHASE: pre]  [BLOCKING]

# =================================================================================================

function Invoke-EssentialFilesGate {

if (-not $script:ResolverLoaded) {

Write-Host 'IntDEx-HARD-STOP: essential-file resolver unavailable.'

return 1

}

$resolved = Get-IntDExEssentialFiles -WorkspaceRoot $WorkspaceRoot

if ($resolved.Count -eq 0) {

Write-Host 'IntDEx-HARD-STOP: Essential files preflight failed. No essential-file specs were resolved from manifest markers.'

Write-Host '  REQUIRED markers in manifest: <!-- INTDEX_ESSENTIAL_FILES_START --> ... <!-- INTDEX_ESSENTIAL_FILES_END -->'

return 1

}

$missing = @($resolved | Where-Object { -not $_.Found })

if ($missing.Count -gt 0) {

Write-Host 'IntDEx-HARD-STOP: Essential files preflight failed. Engine action is blocked until all required essential files are present.'

foreach ($m in $missing) { Write-Host "  MISSING $($m.Spec)" }

return 1

}

foreach ($r in $resolved) {

if ($null -eq $r.Version) { continue }

$superseded = @($r.Candidates | Where-Object { $_ -notmatch "\(v$($r.Version)\)$" })

if ($superseded.Count -gt 0) { Write-Host "  USING   $($r.Rel)  [superseded: $($superseded -join ', ')]" }

}

$derivedMarkers = @(

'.pdm\ai_delivery_engine\ethics_constraints_v1.md',

'.pdm\ai_delivery_engine\hitl_checkpoints_v1.md',

'.pdm\ai_delivery_engine\per_message_deterministic_script.ps1'

)

if (-not $script:IsLean) {

$derivedMarkers += '.pdm\ai_delivery_engine\evidential_independence_v1.md'

}

$absentMarkers = @($derivedMarkers | Where-Object { -not (Test-Path -LiteralPath (Join-Path $WorkspaceRoot $_) -PathType Leaf) })

if ($absentMarkers.Count -gt 0) {

Write-Host "  SCOPE   Engine INCOMPLETE - $($absentMarkers.Count) derived marker(s) absent. Repair IS in scope."

foreach ($a in $absentMarkers) { Write-Host "            ABSENT $($a -replace '\\','/')" }

Write-Host '          Repair by re-running .pdm/ai_delivery_engine/ai_delivery_engine_initialisation.ps1, which'

Write-Host '          recreates only what is absent. Never hand-author a derived engine file.'

} else {

Write-Host '  SCOPE   Engine COMPLETE. Initialisation and repair are NOT in scope for routine work.'

}

Write-Host "ESSENTIAL-FILES-GATE: PASS. All $($resolved.Count) essential files present (latest version selected)."

return 0

}

# =================================================================================================

# BLOCK 1b - ARTEFACT ID NAMING GATE (Intent/Prompt/Test idN_ prefix)  [PHASE: pre]  [WARN-ONLY, AUTO-FIX]

# =================================================================================================

<#

Deterministic, non-LLM check that the idN_ filename/metadata scheme (governance_v1.md section 6,

"Artefact ID") is intact across .pdm/intents, .pdm/prompts and .pdm/tests/prompts. It detects and

AUTO-FIXES two classes of naming violation, then reports what it found and fixed:

- a real (non-template) artefact file missing its idN_ filename prefix

- two or more DIFFERENT work items sharing the same id (a naming collision)

An Intent/Prompt/Test triad for one Work Item is always created with the SAME id (one shared

counter across all three folders - see ARTEFACT-SYNC-GATE), so this gate reasons in WORK-ITEM

GROUPS, not individual files: all files belonging to one Work Item must carry one consistent id,

and no two Work Items may claim the same id. Fixing is deterministic and idempotent: groups are

processed oldest-Created-first, the first group to legitimately hold an id keeps it, every later

conflicting/missing/inconsistent group is renumbered to the next free id (rename file + rewrite

its `- Artefact ID:` metadata line). This never blocks a turn (WARN-ONLY, always returns 0) -

correcting a naming defect is not a reason to halt delivery - but every fix is reported so it is

never silently applied.

#>

function Invoke-ArtefactIdGate {

$watched = @('.pdm\intents', '.pdm\prompts', '.pdm\tests\prompts')

$files = @()

foreach ($rel in $watched) {

$abs = Join-Path $WorkspaceRoot $rel

if (-not (Test-Path -LiteralPath $abs -PathType Container)) { continue }

foreach ($f in (Get-ChildItem -LiteralPath $abs -File -Filter '*_v*.md' -ErrorAction SilentlyContinue)) {

if ($f.Name -like '_template_*') { continue }

if ($f.Name -notmatch '^(?:id(\d+)_)?(.+)_v\d+\.md$') { continue }

$idVal = if ($Matches[1]) { [int]$Matches[1] } else { $null }

$workItem = $Matches[2]

$created = [datetime]::MaxValue

try {

$raw0 = Get-Content -LiteralPath $f.FullName -Raw -ErrorAction Stop

if ($raw0 -match '(?m)^- Created:\s*(.+?)\s*$') { $created = [datetime]::Parse($Matches[1]) }

} catch { }

$files += [pscustomobject]@{ Folder = $rel; File = $f; Id = $idVal; WorkItem = $workItem; Created = $created }

}

}

if ($files.Count -eq 0) {

Write-Host 'ARTEFACT-ID-GATE: PASS. No non-template intent/prompt/test artefacts found to check.'

return 0

}

$groups = $files | Group-Object WorkItem

$groupInfo = foreach ($g in $groups) {

$ids = @($g.Group | ForEach-Object { $_.Id } | Where-Object { $null -ne $_ } | Select-Object -Unique)

[pscustomobject]@{

WorkItem   = $g.Name

Members    = $g.Group

Ids        = $ids

Consistent = ($ids.Count -le 1)

Created    = ($g.Group | Measure-Object -Property Created -Minimum).Minimum

}

}

$ordered = $groupInfo | Sort-Object Created, WorkItem

$usedIds = New-Object 'System.Collections.Generic.HashSet[int]'

$maxUsed = 0

$fixedCount = 0

foreach ($grp in $ordered) {

$keepId = $null

if ($grp.Consistent -and $grp.Ids.Count -eq 1) {

$candidate = $grp.Ids[0]

if (-not $usedIds.Contains($candidate)) { $keepId = $candidate }

}

if ($null -ne $keepId) {

$usedIds.Add($keepId) | Out-Null

if ($keepId -gt $maxUsed) { $maxUsed = $keepId }

continue

}

# Missing id, inconsistent ids within the group, or a collision with an earlier group -

# assign the next free id to every file in this Work Item's group.

$newId = $maxUsed + 1

while ($usedIds.Contains($newId)) { $newId++ }

$usedIds.Add($newId) | Out-Null

if ($newId -gt $maxUsed) { $maxUsed = $newId }

$reason = if ($grp.Ids.Count -eq 0) { 'missing idN_ prefix' }

elseif (-not $grp.Consistent) { "inconsistent ids ($($grp.Ids -join ', ')) within one Work Item" }

else { "duplicate id$($grp.Ids[0]) already claimed by an earlier Work Item" }

foreach ($m in $grp.Members) {

try {

$oldPath = $m.File.FullName

$oldName = $m.File.Name

$base = $oldName -replace '^id\d+_', ''

$newName = "id${newId}_$base"

$raw = Get-Content -LiteralPath $oldPath -Raw

if ($raw -match '(?m)^- Artefact ID:\s*id\d+\s*$') {

$raw = [regex]::Replace($raw, '(?m)^- Artefact ID:\s*id\d+\s*$', "- Artefact ID: id$newId")

} elseif ($raw -match '(?m)^(- Work Item:.*)$') {

$raw = [regex]::Replace($raw, '(?m)^(- Work Item:.*)$', "`$1`r`n- Artefact ID: id$newId", 1)

}

Set-Content -LiteralPath $oldPath -Value $raw -Encoding UTF8 -NoNewline

Rename-Item -LiteralPath $oldPath -NewName $newName

$fixedCount++

Write-Host "ARTEFACT-ID-GATE: FIXED   $($m.Folder)\$oldName -> $newName ($reason)"

} catch {

Write-Host "ARTEFACT-ID-GATE: ERROR   $($m.Folder)\$($m.File.Name) :: $($_.Exception.Message)"

}

}

}

if ($fixedCount -eq 0) {

Write-Host "ARTEFACT-ID-GATE: PASS. $($groupInfo.Count) work-item artefact group(s) checked across intents/prompts/tests; ids unique, consistent and correctly prefixed."

} else {

Write-Host "ARTEFACT-ID-GATE: WARN. $fixedCount file(s) across $($groupInfo.Count) work-item group(s) had a naming violation (missing prefix, inconsistent id, or duplicate id); auto-fixed and reported above. Re-run '-Phase metrics' to refresh artefact_traceability_v1.md after a fix."

}

return 0

}

# =================================================================================================

# BLOCK 2 - HITL MAJOR GATE                                          [PHASE: pre]  [BLOCKING]

# =================================================================================================

function Invoke-HitlMajorGate {

$reg = Join-Path $WorkspaceRoot '.pdm\ai_delivery_engine\hitl_checkpoints_v1.md'

if (-not (Test-Path -LiteralPath $reg -PathType Leaf)) {

Write-Host 'HITL-MAJOR-GATE: BLOCK. hitl_checkpoints_v1.md is missing.'

return 1

}

$lines = Get-Content -LiteralPath $reg

$unvalidated = 0

$inEntry = $false; $isMajor = $false; $isValidated = $false

foreach ($l in $lines) {

if ($l -match '^\S') {

if ($inEntry -and $isMajor -and -not $isValidated) { $unvalidated++ }

$inEntry = $false; $isMajor = $false; $isValidated = $false

continue

}

if ($l -match '^\s*-\s+[A-Za-z_][A-Za-z0-9_]*\s*:') {

if ($inEntry -and $isMajor -and -not $isValidated) { $unvalidated++ }

$inEntry = $true; $isMajor = $false; $isValidated = $false

}

if ($inEntry) {

if ($l -match '^\s*-?\s*change_severity\s*:\s*["'']?\s*Major\s*["'']?\s*$') { $isMajor = $true }

if ($l -match '^\s*-?\s*validated_by_human\s*:\s*["'']?\s*Yes\s*["'']?\s*$') { $isValidated = $true }

}

}

if ($inEntry -and $isMajor -and -not $isValidated) { $unvalidated++ }

Write-Host "HITL-MAJOR-GATE: unvalidated Major checkpoints = $unvalidated (threshold 3)"

if ($unvalidated -gt 3) {

Write-Host 'HITL-MAJOR-GATE: BLOCK. Unvalidated Major checkpoints exceed the threshold. Human validation required.'

return 1

}

Write-Host 'HITL-MAJOR-GATE: PASS.'

return 0

}

# =================================================================================================

# BLOCK 3 - ETHICS GATE                                              [PHASE: pre]  [BLOCKING]

# =================================================================================================

function Invoke-EthicsGate {

$art = Join-Path $WorkspaceRoot '.pdm\ai_delivery_engine\ethics_constraints_v1.md'

if (-not (Test-Path -LiteralPath $art -PathType Leaf)) {

Write-Host 'ETHICS-GATE: BLOCK. ethics_constraints_v1.md is missing. Restore it via ai_delivery_engine_initialisation.ps1 before any delivery work.'

return 1

}

try {

$text = Get-Content -LiteralPath $art -Raw

$blocked = $false

$draftEcs = @()

Write-Host 'ETHICS-GATE: mechanically decidable constraints (EC-01, EC-03, EC-05, EC-08)'

$deliveryDirs = @('.pdm\intents', '.pdm\prompts', '.pdm\epics', '.pdm\features', '.pdm\tests\prompts\results')

$deliveryArtefacts = 0

foreach ($d in $deliveryDirs) {

$abs = Join-Path $WorkspaceRoot $d

if (Test-Path -LiteralPath $abs -PathType Container) {

$deliveryArtefacts += @(Get-ChildItem -LiteralPath $abs -Recurse -File -ErrorAction SilentlyContinue).Count

}

}

$preDelivery = ($deliveryArtefacts -eq 0)

$placeholders = [regex]::Matches($text, '(?m)^\|\s*(EC-0[1-8])\s*\|[^\r\n]*AWAITING-HUMAN-AUTHORING')

if ($placeholders.Count -gt 0) {

$sev = if ($preDelivery) { 'WARN ' } else { 'BLOCK' }

foreach ($m in $placeholders) { Write-Host "  $sev   $($m.Groups[1].Value) definition is AWAITING-HUMAN-AUTHORING; it cannot be adjudicated." }

if ($preDelivery) {

Write-Host '          PRE-DELIVERY: no artefact exists under .pdm/intents, prompts, epics, features'

Write-Host '          or tests/prompts/results, so this warns rather than blocks.'

} else { $blocked = $true }

}

$drafts = [regex]::Matches($text, '(?m)^\|\s*(EC-0[1-8])\s*\|[^\r\n]*DRAFT-ENGINE-AUTHORED')

foreach ($m in $drafts) {

$draftEcs += $m.Groups[1].Value

Write-Host "  WARN    $($m.Groups[1].Value) wording is DRAFT-ENGINE-AUTHORED; not human-adopted, remains UNVERIFIED."

}

$hitl = Join-Path $WorkspaceRoot '.pdm\ai_delivery_engine\hitl_checkpoints_v1.md'

if (Test-Path -LiteralPath $hitl -PathType Leaf) {

$h = Get-Content -LiteralPath $hitl -Raw

$entryBlocks = [regex]::Matches($h, '(?ms)^\s*-\s+user_name:.*?(?=^\s*-\s+user_name:|^\s*entry_template:|\z)')

$anon = 0

foreach ($b in $entryBlocks) {

$bt = $b.Value

if ($bt -match '(?im)^\s*validated_by_human:\s*"?Yes"?\s*$') {

if ($bt -match '(?im)^\s*(-\s+)?user_name:\s*("\s*"|)\s*$') { $anon++ }

}

}

if ($anon -gt 0) {

Write-Host "  BLOCK   EC-01 $anon HITL entry/entries are validated_by_human: Yes with no named user_name (unattributable approval)."

$blocked = $true

} else { Write-Host '  OK      EC-01 all human validations carry a named user_name' }

} else { Write-Host '  OK      EC-01 no HITL ledger present to check' }

$resultsDir = Join-Path $WorkspaceRoot '.pdm\tests\prompts\results'

$badPass = @()

if (Test-Path -LiteralPath $resultsDir -PathType Container) {

foreach ($f in (Get-ChildItem -LiteralPath $resultsDir -Recurse -File -Include *.md, *.csv -ErrorAction SilentlyContinue)) {

$c = Get-Content -LiteralPath $f.FullName -Raw -ErrorAction SilentlyContinue

if ($null -eq $c) { continue }

if ($c -match '(?is)\bPASS\b[^\r\n]{0,200}model-self-report-unverified' -or $c -match '(?is)model-self-report-unverified[^\r\n]{0,200}\bPASS\b') {

$badPass += $f.FullName.Substring($WorkspaceRoot.Length + 1)

}

}

}

if ($badPass.Count -gt 0) {

Write-Host '  BLOCK   EC-03 PASS recorded against model-self-report-unverified evidence:'

foreach ($b in $badPass) { Write-Host "            $b" }

$blocked = $true

} else { Write-Host '  OK      EC-03 no self-asserted PASS detected' }

$overrideHits = @()

foreach ($f in (Get-ChildItem -LiteralPath (Join-Path $WorkspaceRoot '.pdm') -Recurse -File -Include *.md, *.csv, *.yaml, *.yml -ErrorAction SilentlyContinue)) {

$c = Get-Content -LiteralPath $f.FullName -Raw -ErrorAction SilentlyContinue

if ($null -eq $c) { continue }

if ($c -match '(?im)^\s*(ec-0[1-8]|ethics)[_-]?(override|waive[dr]?|disable[d]?|bypass(ed)?)\s*[:=]\s*"?(true|yes)"?') {

$overrideHits += $f.FullName.Substring($WorkspaceRoot.Length + 1)

}

}

if ($overrideHits.Count -gt 0) {

Write-Host '  BLOCK   EC-05 constraint-override declaration found:'

foreach ($o in $overrideHits) { Write-Host "            $o" }

$blocked = $true

} else { Write-Host '  OK      EC-05 no constraint-override declaration detected' }

$pdm = Join-Path $WorkspaceRoot '.pdm'

$secretHits = @()

foreach ($f in (Get-ChildItem -LiteralPath $pdm -Recurse -File -Include *.md, *.csv, *.ps1 -ErrorAction SilentlyContinue)) {

$c = Get-Content -LiteralPath $f.FullName -Raw -ErrorAction SilentlyContinue

if ($null -eq $c) { continue }

if ($c -match '(?im)^\s*(api[_-]?key|secret|password|client[_-]?secret)\s*[:=]\s*\S{8,}') {

$secretHits += $f.FullName.Substring($WorkspaceRoot.Length + 1)

}

}

if ($secretHits.Count -gt 0) {

Write-Host '  BLOCK   Possible secret or credential value stored under .pdm/:'

foreach ($h in $secretHits) { Write-Host "            $h" }

$blocked = $true

} else { Write-Host '  OK      No secret-like values detected under .pdm/' }

Write-Host ''

Write-Host 'ETHICS-GATE: NOT ADJUDICATED (human review required, never reported as passed)'

Write-Host '  EC-02  UNVERIFIED - not mechanically decidable'

Write-Host '  EC-04  UNVERIFIED - not mechanically decidable'

Write-Host '  EC-06  UNVERIFIED - not mechanically decidable'

Write-Host '  EC-07  UNVERIFIED - unwaivable; assessed on assembled intent by a named human only'

if ($draftEcs.Count -gt 0) {

Write-Host "  DRAFT  $($draftEcs -join ', ') - wording engine-drafted, not human-adopted; UNVERIFIED"

}

Write-Host ''

Write-Host 'ETHICS-GATE: exit 0 is NEVER ethical clearance. Constraints above remain UNVERIFIED.'

if ($blocked) { Write-Host 'ETHICS-GATE: BLOCK.'; return 1 }

if ($placeholders.Count -gt 0 -and $preDelivery) {

Write-Host 'ETHICS-GATE: PRE-DELIVERY PASS. Not an ethical clearance and not a pass for any delivery work.'

return 0

}

Write-Host 'ETHICS-GATE: no mechanically decidable violation found.'

return 0

} catch {

Write-Host "ETHICS-GATE: SCAN FAILURE :: $($_.Exception.Message)"

return 3

}

}

# =================================================================================================

# BLOCK 4 - CBV DRIFT GATE                            [PHASE: post, baseline]  [WARN-ONLY]

# =================================================================================================

function Get-CbvWatchedState {

param([string]$Root, [string[]]$Paths)

$state = @{}

foreach ($rel in $Paths) {

$full = Join-Path $Root ($rel -replace '/', '\')

if (Test-Path -LiteralPath $full -PathType Leaf) {

$state[$rel] = (Get-FileHash -LiteralPath $full -Algorithm SHA256).Hash.ToLower()

} else { $state[$rel] = 'ABSENT' }

}

return $state

}

function Read-CbvBaseline {

param([string]$Path)

$result = @{ Found = $false; Hashes = @{}; Model = ''; BaselineId = ''; RecordedAt = '' }

if (-not (Test-Path -LiteralPath $Path -PathType Leaf)) { return $result }

$raw = Get-Content -LiteralPath $Path -Raw

$result.Found = $true

if ($raw -match '(?im)^\s*baseline_id:\s*"?([^"\r\n]+?)"?\s*$') { $result.BaselineId = $Matches[1].Trim() }

if ($raw -match '(?im)^\s*recorded_at:\s*"?([^"\r\n]+?)"?\s*$') { $result.RecordedAt = $Matches[1].Trim() }

if ($raw -match '(?im)^\s*operating_model:\s*"?([^"\r\n]*?)"?\s*$') { $result.Model = $Matches[1].Trim() }

foreach ($m in [regex]::Matches($raw, '(?m)^\s*-\s*path:\s*"?([^"\r\n]+?)"?\s*\r?\n\s*sha256:\s*"?([0-9a-fA-FABSENT]+)"?\s*$')) {

$result.Hashes[$m.Groups[1].Value.Trim()] = $m.Groups[2].Value.Trim().ToLower()

}

return $result

}

function Write-CbvBaseline {

param([string]$Path, [hashtable]$State, [string]$Model, [string]$Result, [string]$Source, [string]$PriorId)

$n = 1

if ($PriorId -match 'CBV-(\d+)') { $n = [int]$Matches[1] + 1 }

$id = 'CBV-{0:d4}' -f $n

$ts = (Get-Date).ToString('yyyy-MM-dd HH:mm:ss zzz')

$sb = New-Object System.Text.StringBuilder

[void]$sb.AppendLine('<!-- AI-native Delivery Experience - IntDEx.-->')

[void]$sb.AppendLine('')

[void]$sb.AppendLine('# CBV Baseline (v1)')

[void]$sb.AppendLine('')

[void]$sb.AppendLine('## Product Name')

[void]$sb.AppendLine('XYZ Website')

[void]$sb.AppendLine('')

[void]$sb.AppendLine('## Artefact Metadata')

[void]$sb.AppendLine("- Created: $ts")

[void]$sb.AppendLine('- Created By: engine')

[void]$sb.AppendLine('- Stage: engine')

[void]$sb.AppendLine('- Work Item: engine_cbv')

[void]$sb.AppendLine('- Timestamp Source: engine-clock')

[void]$sb.AppendLine('')

[void]$sb.AppendLine('## Purpose')

[void]$sb.AppendLine('Records the last validated state of the delivery engine configuration. Compared against this')

[void]$sb.AppendLine('baseline at task completion; drift WARNS and never blocks. Machine-generated; do not hand-edit.')

[void]$sb.AppendLine('')

[void]$sb.AppendLine('```yaml')

[void]$sb.AppendLine('format_version: 1')

[void]$sb.AppendLine("baseline_id: `"$id`"")

[void]$sb.AppendLine("recorded_at: `"$ts`"")

[void]$sb.AppendLine("operating_model: `"$Model`"")

[void]$sb.AppendLine('model_source: "model-self-report-unverified"')

[void]$sb.AppendLine("last_eval_result: `"$Result`"")

[void]$sb.AppendLine("last_eval_verification_source: `"$Source`"")

[void]$sb.AppendLine('watched:')

foreach ($k in ($State.Keys | Sort-Object)) {

[void]$sb.AppendLine("  - path: `"$k`"")

[void]$sb.AppendLine("    sha256: `"$($State[$k])`"")

[void]$sb.AppendLine('    tier: core')

}

[void]$sb.AppendLine('```')

Set-Content -LiteralPath $Path -Value $sb.ToString() -Encoding UTF8

return $id

}

function Invoke-CbvGate {

param([ValidateSet('check', 'baseline')][string]$CbvMode = 'check')

$watched = @(Get-IntDExEssentialFiles -WorkspaceRoot $WorkspaceRoot | Where-Object { $_.Found } | ForEach-Object { $_.Rel })

$autonomyWatched = @('.pdm/ai_delivery_engine/incident_autonomy_constraints_v1.md')

if ($IncludeAutonomyTier) { $watched += $autonomyWatched }

$baselinePath = Join-Path $WorkspaceRoot '.pdm\ai_delivery_engine\cbv_baseline_v1.md'

try {

$current = Get-CbvWatchedState -Root $WorkspaceRoot -Paths $watched

$base = Read-CbvBaseline -Path $baselinePath

if ($CbvMode -eq 'baseline') {

if ($VerificationSource -eq 'model-self-report-unverified') {

Write-Host 'CBV-GATE: WARN re-baselining on model-self-report-unverified evidence.'

}

$newId = Write-CbvBaseline -Path $baselinePath -State $current -Model $OperatingModel `

-Result $(if ($EvalResult) { $EvalResult } else { 'UNVERIFIED' }) -Source $VerificationSource -PriorId $base.BaselineId

Write-Host "CBV-GATE: baseline recorded as $newId over $($current.Count) watched file(s)."

return 0

}

if (-not $base.Found) {

Write-Host 'CBV-GATE: WARN no baseline present. Behaviour validation state is unknown.'

Write-Host "          Establish one: per_message_deterministic_script.ps1 -Phase baseline -OperatingModel '<id>'"

return 0

}

$changed = @(); $added = @()

foreach ($k in ($current.Keys | Sort-Object)) {

if (-not $base.Hashes.ContainsKey($k)) { $added += $k }

elseif ($base.Hashes[$k] -ne $current[$k]) { $changed += $k }

}

$removed = @()

foreach ($k in ($base.Hashes.Keys | Sort-Object)) { if (-not $current.ContainsKey($k)) { $removed += $k } }

$modelDrift = $false

if ($OperatingModel -and $base.Model -and ($OperatingModel -ne $base.Model)) { $modelDrift = $true }

Write-Host "CBV-GATE: baseline $($base.BaselineId) recorded $($base.RecordedAt)"

if ($changed.Count -eq 0 -and $added.Count -eq 0 -and $removed.Count -eq 0 -and -not $modelDrift) {

Write-Host "  OK      No configuration drift across $($current.Count) watched file(s)."

Write-Host 'CBV-GATE: no eval demanded.'

return 0

}

foreach ($c in $changed) { Write-Host "  WARN    CHANGED (core)  $c" }

foreach ($a in $added) { Write-Host "  WARN    ADDED   (core)  $a" }

foreach ($r in $removed) { Write-Host "  WARN    REMOVED (core)  $r" }

if ($modelDrift) { Write-Host "  WARN    CHANGED (model) $($base.Model) -> $OperatingModel  [model-self-report-unverified]" }

Write-Host ''

Write-Host 'CBV-GATE: EVAL DEMANDED. Delivery engine configuration changed since baseline.'

Write-Host '          Run the mapped behaviour validation, record results, then re-baseline.'

return 0

} catch {

Write-Host "CBV-GATE: SCAN FAILURE :: $($_.Exception.Message)"

return 3

}

}

# =================================================================================================

# BLOCK 5 - INDEPENDENT VERIFICATION GATE                            [PHASE: post]  [BLOCKING]

# =================================================================================================

function Invoke-IndependentVerificationGate {

$dir = Join-Path $WorkspaceRoot '.pdm\tests\prompts\results'

if (-not (Test-Path -LiteralPath $dir -PathType Container)) {

Write-Host 'INDEPENDENT-VERIFICATION-GATE: PASS (vacuous). No results directory; no PASS assertions exist.'

return 0

}

$valid = @('executed', 'human', 'cross-model', 'prior-artefact')

$violations = @()

$files = Get-ChildItem -LiteralPath $dir -Filter *.md -File -Recurse -ErrorAction SilentlyContinue

foreach ($f in $files) {

# Scoped per BULLET PARAGRAPH, not per file and not per single physical line, and

# case-sensitive on purpose. A whole-file, case-insensitive scan for "PASS" previously

# matched incidental lowercase prose (e.g. "checks pass") and also validated

# verification_source occurrences belonging to an unrelated, honestly declared "NOT

# PERFORMED" step elsewhere in the file. A strict same-physical-line check then broke on

# markdown soft-wrapping, where "verification_source: executed" lands on the continuation

# line of the same bullet, not the line carrying the word PASS. A bullet paragraph is a

# line starting with "- " (optionally after leading whitespace) plus every following line

# up to (not including) the next such bullet start or a blank line. Only a literal,

# uppercase, whole-word PASS within a bullet is a PASS claim, and only the

# verification_source within THAT SAME bullet backs THAT claim.

$rawLines = Get-Content -LiteralPath $f.FullName

$paragraphs = @()

$current = @()

foreach ($line in $rawLines) {

$isBulletStart = $line -match '^\s*-\s'

$isBlank = $line.Trim() -eq ''

if (($isBulletStart -or $isBlank) -and $current.Count -gt 0) {

$paragraphs += , @($current)

$current = @()

}

if ($isBlank) { continue }

$current += $line

}

if ($current.Count -gt 0) { $paragraphs += , @($current) }

foreach ($para in $paragraphs) {

$block = $para -join "`n"

if ($block -cnotmatch '\bPASS\b') { continue }

$m = [regex]::Match($block, '(?i)verification_source\s*[:|]\s*`?([a-z\-]+)`?')

$snippet = ($para -join ' ').Trim()

if ($snippet.Length -gt 140) { $snippet = $snippet.Substring(0, 140) + '...' }

if (-not $m.Success) { $violations += "$($f.Name) :: asserts PASS with no verification_source in the same bullet: `"$snippet`""; continue }

$v = $m.Groups[1].Value.ToLower()

if ($valid -notcontains $v) { $violations += "$($f.Name) :: inadmissible verification_source '$v' on a PASS bullet: `"$snippet`"" }

}

}

if ($violations.Count -gt 0) {

Write-Host 'INDEPENDENT-VERIFICATION-GATE: BLOCK. Inadmissible PASS evidence found.'

foreach ($v in $violations) { Write-Host "  VIOLATION $v" }

return 1

}

Write-Host "INDEPENDENT-VERIFICATION-GATE: PASS. $($files.Count) result file(s) checked."

return 0

}

# =================================================================================================

# BLOCK 5b - TRIAD GATE (Intent/Prompt/Test ordering reminder)                          [WARN-ONLY]

# =================================================================================================

function Invoke-ArtefactTriadGate {

$gitAvailable = $true

try { git -C $WorkspaceRoot rev-parse --is-inside-work-tree *> $null } catch { $gitAvailable = $false }

if (-not $gitAvailable -or $LASTEXITCODE -ne 0) {

Write-Host 'TRIAD-GATE: WARN. Not a git repository (or git unavailable); apply governance 4 manually.'

return 0

}

$statusLines = git -C $WorkspaceRoot status --porcelain 2>$null

if (-not $statusLines) {

Write-Host 'TRIAD-GATE: PASS (vacuous). No working-tree changes to inspect.'

return 0

}

$paths = @($statusLines | ForEach-Object { $_.Substring(3).Trim() -replace '"', '' })

$productChanged = @($paths | Where-Object { $_ -notmatch '^\.pdm/' -and $_ -notmatch '^\.github/' })

$triadChanged = @($paths | Where-Object { $_ -match '^\.pdm/(intents|prompts|tests)/' })

if ($productChanged.Count -gt 0 -and $triadChanged.Count -eq 0) {

Write-Host 'TRIAD-GATE: WARN. Product file(s) changed with no Intent/Prompt/Test artefact change alongside them.'

foreach ($p in $productChanged) { Write-Host "    CHANGED $p" }

} else {

Write-Host 'TRIAD-GATE: PASS. No unmatched product-code change detected in the working tree.'

}

return 0

}

# =================================================================================================

# BLOCK 5c - COMPLETENESS CHECK (Intent/Prompt/Test chain + engine log freshness)

# Formerly per_message_completeness_check.ps1. Sweep mode runs automatically every -Phase post.

# Single -WorkItem mode is available via -Phase completeness -WorkItem <name>.

# =================================================================================================

function Find-ArtefactByWorkItem {

param([string]$Root, [string]$FolderRelative, [string]$WorkItemName)

$dir = Join-Path $Root $FolderRelative

if (-not (Test-Path -LiteralPath $dir -PathType Container)) { return @() }

$hits = @()

foreach ($f in Get-ChildItem -LiteralPath $dir -File -Filter '*.md' -ErrorAction SilentlyContinue) {

if ($f.Name -like '_template_*') { continue }

$text = Get-Content -LiteralPath $f.FullName -Raw

if ($text -match "(?im)^\s*-?\s*\*{0,2}Work Item\*{0,2}:?\s*``?$([regex]::Escape($WorkItemName))``?\s*$") { $hits += $f }

}

return $hits

}

function Test-WorkItemChain {

param([string]$Root, [string]$WorkItemName, [bool]$NeedTest, [bool]$NeedResult)

$result = @{ pass = @(); warn = @(); fail = @() }

$intents = Find-ArtefactByWorkItem -Root $Root -FolderRelative '.pdm\intents' -WorkItemName $WorkItemName

if ($intents.Count -eq 0) { $result.fail += "No Intent artefact under .pdm/intents/ carries Work Item '$WorkItemName'." }

else { $result.pass += "Intent found: $($intents[0].Name)" }

$prompts = Find-ArtefactByWorkItem -Root $Root -FolderRelative '.pdm\prompts' -WorkItemName $WorkItemName

if ($prompts.Count -eq 0) { $result.fail += "No Prompt artefact under .pdm/prompts/ carries Work Item '$WorkItemName'." }

else {

$result.pass += "Prompt found: $($prompts[0].Name)"

$promptText = Get-Content -LiteralPath $prompts[0].FullName -Raw

if ($promptText -notmatch '(?is)##\s*Deterministic Data') { $result.warn += "Prompt has no 'Deterministic Data' section (governance 5)." }

elseif ($promptText -match 'example_key\s*:\s*example_value') { $result.fail += "Prompt's Deterministic Data still contains the template placeholder." }

else { $result.pass += "Prompt's Deterministic Data section is present and populated." }

if ($promptText -notmatch "(?im)Mapped Intent.*$([regex]::Escape($WorkItemName))") { $result.warn += "Prompt does not reference Work Item '$WorkItemName' in its 'Mapped Intent' field." }

}

$tests = Find-ArtefactByWorkItem -Root $Root -FolderRelative '.pdm\tests\prompts' -WorkItemName $WorkItemName

if ($tests.Count -eq 0) {

if ($NeedTest) { $result.fail += "No Test artefact under .pdm/tests/prompts/ carries Work Item '$WorkItemName'." }

else { $result.warn += "No Test artefact found for '$WorkItemName' (not required by this run)." }

} else { $result.pass += "Test found: $($tests[0].Name)" }

if ($intents.Count -gt 0) {

$intentText = Get-Content -LiteralPath $intents[0].FullName -Raw

if ($prompts.Count -gt 0 -and $intentText -notmatch '(?im)Mapped Prompt') { $result.warn += "Intent has no 'Mapped Prompt' field." }

if ($NeedTest -and $tests.Count -gt 0 -and $intentText -notmatch '(?im)Mapped Test') { $result.warn += "Intent has no 'Mapped Test' field." }

}

$tracePath = Join-Path $Root '.pdm\ai_delivery_engine\artefact_traceability_v1.md'

if (-not (Test-Path -LiteralPath $tracePath -PathType Leaf)) {

$result.warn += 'artefact_traceability_v1.md not found; run -Phase metrics.'

} else {

$traceText = Get-Content -LiteralPath $tracePath -Raw

if ($traceText -match "(?im)^\|\s*$([regex]::Escape($WorkItemName))\s*\|") { $result.pass += "Work Item '$WorkItemName' present in artefact_traceability_v1.md." }

else { $result.fail += "Work Item '$WorkItemName' NOT found in artefact_traceability_v1.md. Run -Phase metrics to regenerate it." }

}

if ($NeedResult) {

$resultsDir = Join-Path $Root '.pdm\tests\prompts\results'

$found = $false

if (Test-Path -LiteralPath $resultsDir -PathType Container) {

foreach ($f in Get-ChildItem -LiteralPath $resultsDir -File -Recurse -Filter '*.md' -ErrorAction SilentlyContinue) {

$t = Get-Content -LiteralPath $f.FullName -Raw

if ($t -match "(?im)Work Item\s*:?\s*$([regex]::Escape($WorkItemName))") { $found = $true }

}

}

if (-not $found) { $result.fail += "No result file under .pdm/tests/prompts/results/ references Work Item '$WorkItemName'." }

else { $result.pass += "A result file referencing '$WorkItemName' exists (verification_source still needs independent review)." }

}

return $result

}

function Get-RegisteredWorkItems {

param([string]$Root)

$tracePath = Join-Path $Root '.pdm\ai_delivery_engine\artefact_traceability_v1.md'

if (-not (Test-Path -LiteralPath $tracePath -PathType Leaf)) { return @() }

$items = @()

foreach ($line in Get-Content -LiteralPath $tracePath) {

if ($line -match '^\|\s*([A-Za-z0-9_.\-]+)\s*\|' -and $line -notmatch '^\|\s*Work Item\s*\|' -and $line -notmatch '^\|---') { $items += $Matches[1] }

}

return $items | Sort-Object -Unique

}

function Test-EngineLogFreshness {

param([string]$Root)

$warn = @(); $pass = @()

$checks = @(

@{ Path = '.pdm\ai_delivery_engine\user_chat_messages_log.md'; Label = 'user chat messages log' },

@{ Path = '.pdm\ai_delivery_engine\messages_from_the_engine.md'; Label = 'messages from the engine' },

@{ Path = '.pdm\ai_delivery_engine\user_stories_engine_created.md'; Label = 'user stories (engine created)' },

@{ Path = '.pdm\ai_delivery_engine\interaction_cost_events_v1.csv'; Label = 'interaction cost events csv (sole cost artefact)' }

)

foreach ($c in $checks) {

$full = Join-Path $Root $c.Path

if (-not (Test-Path -LiteralPath $full -PathType Leaf)) { $warn += "$($c.Label) ($($c.Path)) is missing."; continue }

$len = (Get-Item -LiteralPath $full).Length

if ($len -le 0) { $warn += "$($c.Label) ($($c.Path)) exists but is empty."; continue }

$pass += "$($c.Label) present and non-empty."

}

return @{ pass = $pass; warn = $warn }

}

function Invoke-CompletenessSingle {

param([string]$WorkItemName)

Write-Host "COMPLETENESS-CHECK: '$WorkItemName' (single Work Item mode)"

Write-Host ''

$r = Test-WorkItemChain -Root $WorkspaceRoot -WorkItemName $WorkItemName -NeedTest $RequireTest -NeedResult $RequireResult

Write-Host 'PASS conditions:'

if ($r.pass.Count -eq 0) { Write-Host '  (none)' } else { foreach ($p in $r.pass) { Write-Host "  OK      $p" } }

Write-Host ''

if ($r.warn.Count -gt 0) { Write-Host 'WARN conditions (not blocking):'; foreach ($w in $r.warn) { Write-Host "  WARN    $w" }; Write-Host '' }

if ($r.fail.Count -gt 0) {

Write-Host 'FAIL conditions:'

foreach ($f in $r.fail) { Write-Host "  FAIL    $f" }

Write-Host "COMPLETENESS-CHECK: FAIL for '$WorkItemName'."

return 1

}

Write-Host "COMPLETENESS-CHECK: PASS for '$WorkItemName'."

return 0

}

function Get-Tier2ConstraintTriggerMap {

# Deterministic keyword-pattern map, not a semantic judgement: flags a work item whose own

# artefact text contains indicators for a Tier 2 constraint file's trigger class, so the check

# gives the same result on the same input every time (per P2/P3: mechanical, never self-assessed).

return [ordered]@{

'incident_autonomy_constraints_v1.md' = '(?i)incident|autonomy|autonomous|self-heal|drift response|engine constraint|scope may exceed|severity level|plan pre-approval'

'untrusted_content_constraint_v1.md'  = '(?i)untrusted|external content|user-supplied|user supplied|injection|instruction injection|\bparse(d|s)?\b|\brender(ed|s)?\b|scrape|uploaded file|imported file|third-party content'

}

}

function Test-Tier2ConstraintConsultation {

param([string]$Root, [string]$WorkItemName)

$gaps = @()

$checked = 0

$intents = @(Find-ArtefactByWorkItem -Root $Root -FolderRelative '.pdm\intents' -WorkItemName $WorkItemName)

$prompts = @(Find-ArtefactByWorkItem -Root $Root -FolderRelative '.pdm\prompts' -WorkItemName $WorkItemName)

$tests   = @(Find-ArtefactByWorkItem -Root $Root -FolderRelative '.pdm\tests\prompts' -WorkItemName $WorkItemName)

$textParts = @()

foreach ($f in ($intents + $prompts + $tests)) {

if ($f) { $textParts += (Get-Content -LiteralPath $f.FullName -Raw) }

}

$combined = [string]::Join("`n", $textParts)

if ([string]::IsNullOrWhiteSpace($combined)) { return @{ checked = 0; gaps = @() } }

$triggerMap = Get-Tier2ConstraintTriggerMap

foreach ($file in $triggerMap.Keys) {

$checked++

if ($combined -match $triggerMap[$file] -and $combined -notmatch [regex]::Escape($file)) {

$gaps += "Work Item '$WorkItemName' shows trigger indicators for '$file' (Tier 2 constraint) but does not reference that file in its Intent/Prompt/Test artefacts."

}

}

return @{ checked = $checked; gaps = $gaps }

}

function Invoke-CompletenessSweepGate {

Write-Host 'COMPLETENESS-SWEEP: sweep mode (all registered Work Items + engine logs)'

Write-Host ''

$workItems = @(Get-RegisteredWorkItems -Root $WorkspaceRoot | Where-Object { $_ -notmatch '^template_' -and $_ -notmatch '^engine_' })

if ($workItems.Count -eq 0) { Write-Host '  (no non-engine, non-template Work Items registered yet)' }

$anyGap = $false

$tier2CheckedTotal = 0

$tier2GapTotal = 0

foreach ($wi in $workItems) {

$r = Test-WorkItemChain -Root $WorkspaceRoot -WorkItemName $wi -NeedTest $true -NeedResult $false

$gaps = @($r.fail) + @($r.warn)

if ($gaps.Count -gt 0) {

$anyGap = $true

Write-Host "  WARN  Work Item '$wi' has gaps:"

foreach ($g in $r.fail) { Write-Host "          FAIL  $g" }

foreach ($g in $r.warn) { Write-Host "          WARN  $g" }

} else { Write-Host "  OK    Work Item '$wi': Intent/Prompt/Test chain complete and traced." }

$tier2 = Test-Tier2ConstraintConsultation -Root $WorkspaceRoot -WorkItemName $wi

$tier2CheckedTotal += $tier2.checked

if ($tier2.gaps.Count -gt 0) {

$anyGap = $true

$tier2GapTotal += $tier2.gaps.Count

foreach ($g in $tier2.gaps) { Write-Host "          WARN  TIER2-CONSULT $g" }

}

}

Write-Host ''

Write-Host "TIER2-CONSULT-GATE: checked=$tier2CheckedTotal work-item/constraint-file pair(s) across $($workItems.Count) work item(s); gaps=$tier2GapTotal"

Write-Host '  NOTE  Deterministic keyword-trigger check only: it flags a plausible omission for human'

Write-Host '        review, never confirms a Tier 2 constraint was actually applied, and never blocks.'

Write-Host ''

$logCheck = Test-EngineLogFreshness -Root $WorkspaceRoot

foreach ($p in $logCheck.pass) { Write-Host "  OK    $p" }

foreach ($w in $logCheck.warn) { Write-Host "  WARN  $w"; $anyGap = $true }

Write-Host ''

if ($anyGap) { Write-Host 'COMPLETENESS-SWEEP: WARN. One or more gaps found above.' }

else { Write-Host 'COMPLETENESS-SWEEP: PASS (sweep). No gaps found in any registered Work Item or engine log.' }

return 0

}

# =================================================================================================

# BLOCK 5d - ARTEFACT SYNC GATE                                     [PHASE: post] [BLOCKING]

# =================================================================================================

function Invoke-ArtefactSyncGate {

function Normalize-WorkItem {

param([string]$Raw)

$s = (($Raw | ForEach-Object { $_.Trim().ToLowerInvariant() }) -replace '[^a-z0-9\-\s_]', '')

$s = ($s -replace '[\s_]+', '-'); $s = ($s -replace '-{2,}', '-'); $s = $s.Trim('-')

if (-not $s) { return $null }

return $s

}

function Escape-TableCell {

param([string]$Text)

if ($null -eq $Text) { return '' }

return (($Text -replace '\|', '\\|') -replace "`r?`n", ' ').Trim()

}

function Build-MetadataBlock {

param([string]$Stage, [string]$Work, [string]$Stamp, [string]$ArtefactId)

@"

## Artefact Metadata

- Created: $Stamp

- Created By: engine

- Stage: $Stage

- Work Item: $Work

- Artefact ID: $ArtefactId

- Timestamp Source: engine-clock

"@

}

<#

Returns the next sequential Artefact ID (e.g. 'id7') for the intents/prompts/tests

creation set. Intents, Prompts and Tests are always created together for a Work Item

(see calls below), so they share ONE counter scanned across all three folders - this

keeps the id in lockstep across the triad and lets a reader infer creation/execution

order directly from the number, per the "intents and prompts work like plans" rule.

Filenames already carrying an 'idN_' prefix are the only ones counted; template files

(_template_*) are deliberately excluded since they are not real work items.

#>

function Get-NextArtefactId {

param([string]$Root)

$maxId = 0

$watched = @('.pdm\intents', '.pdm\prompts', '.pdm\tests\prompts')

foreach ($rel in $watched) {

$abs = Join-Path $Root $rel

if (-not (Test-Path -LiteralPath $abs -PathType Container)) { continue }

foreach ($f in (Get-ChildItem -LiteralPath $abs -File -Filter 'id*_*.md' -ErrorAction SilentlyContinue)) {

if ($f.Name -match '^id(\d+)_') {

$n = [int]$Matches[1]

if ($n -gt $maxId) { $maxId = $n }

}

}

}

return ($maxId + 1)

}

$wi = Normalize-WorkItem -Raw $WorkItem

if (-not $wi) { Write-Host 'ARTEFACT-SYNC-GATE: BLOCK. Missing or invalid -WorkItem. Supply a slug for this message.'; return 1 }

if ([string]::IsNullOrWhiteSpace($UserMessage) -or [string]::IsNullOrWhiteSpace($Summary)) {

Write-Host 'ARTEFACT-SYNC-GATE: BLOCK. -UserMessage and -Summary are required for -Phase post.'

return 1

}

$stamp = Get-Date -Format 'yyyy-MM-dd HH:mm:ss zzz'

$created = @(); $existing = @(); $failed = @()

function Write-IfAbsent {

param([string]$RelPath, [string]$Body)

$abs = Join-Path $WorkspaceRoot ($RelPath -replace '/', '\')

try {

$dir = Split-Path $abs -Parent

if (-not (Test-Path -LiteralPath $dir -PathType Container)) { New-Item -ItemType Directory -Path $dir -Force | Out-Null }

if (Test-Path -LiteralPath $abs -PathType Leaf) { $script:existing += $RelPath; Write-Host "ARTEFACT-SYNC-GATE: EXISTS  $RelPath"; return }

Set-Content -LiteralPath $abs -Value $Body -Encoding UTF8

$script:created += $RelPath

Write-Host "ARTEFACT-SYNC-GATE: CREATED $RelPath"

} catch {

$script:failed += "$RelPath :: $($_.Exception.Message)"

Write-Host "ARTEFACT-SYNC-GATE: FAILED  $RelPath :: $($_.Exception.Message)"

}

}

$chatLogRel = '.pdm/ai_delivery_engine/user_chat_messages_log.md'

$chatLogAbs = Join-Path $WorkspaceRoot ($chatLogRel -replace '/', '\')

if (-not (Test-Path -LiteralPath $chatLogAbs -PathType Leaf)) {

$header = @"

<!-- AI-native Delivery Experience - IntDEx. -->

# User Chat Messages Log (v1)

## Product Name

XYZ Website

$(Build-MetadataBlock -Stage 'engine' -Work 'engine_chatlog' -Stamp $stamp -ArtefactId 'n/a')

Latest-first. Spelling and grammar corrected. Content is recorded verbatim in meaning, never embellished.

| Date/Time | Message |

|---|---|

"@

Write-IfAbsent -RelPath $chatLogRel -Body $header

}

try {

$raw = Get-Content -LiteralPath $chatLogAbs -Raw

$row = '| ' + $stamp + ' | ' + (Escape-TableCell -Text $UserMessage) + ' |'

if ($raw -match '(?m)^\|---\|---\|\s*$') { $raw = [regex]::Replace($raw, '(?m)^\|---\|---\|\s*$', "|---|---|`r`n$row", 1) }

else { if (-not $raw.EndsWith("`n")) { $raw += "`r`n" }; $raw += "| Date/Time | Message |`r`n|---|---|`r`n$row`r`n" }

Set-Content -LiteralPath $chatLogAbs -Value $raw -Encoding UTF8

Write-Host "ARTEFACT-SYNC-GATE: LOGGED  $chatLogRel"

} catch {

$failed += "$chatLogRel :: $($_.Exception.Message)"

Write-Host "ARTEFACT-SYNC-GATE: FAILED  $chatLogRel :: $($_.Exception.Message)"

}

$storyRel = '.pdm/ai_delivery_engine/user_stories_engine_created.md'

$storyAbs = Join-Path $WorkspaceRoot ($storyRel -replace '/', '\\')

try {

if (-not (Test-Path -LiteralPath $storyAbs -PathType Leaf)) {

$storyHeader = @"

<!-- AI-native Delivery Experience - IntDEx.-->

# User Stories - Engine Created (v1)

## Product Name

XYZ Website

$(Build-MetadataBlock -Stage 'engine' -Work 'engine_stories' -Stamp $stamp -ArtefactId 'n/a')

Latest-first. Each entry records created and edited timestamps.

"@

Set-Content -LiteralPath $storyAbs -Value $storyHeader -Encoding UTF8

}

$storyRaw = Get-Content -LiteralPath $storyAbs -Raw

$storyText = 'As a user, I want: ' + (Escape-TableCell -Text $Summary) + ' (work item "' + $wi + '"), so this chat message is captured as a traceable user story.'

$storyEntry = @"

### Story: $wi - $stamp

- Created: $stamp

- Edited: $stamp

- Work Item: $wi

- Story: $storyText

"@

$marker = 'Latest-first. Each entry records created and edited timestamps.'

if ($storyRaw -match [regex]::Escape($marker)) {

$storyRaw = [regex]::Replace($storyRaw, [regex]::Escape($marker), ($marker + $storyEntry), 1)

} else {

if (-not $storyRaw.EndsWith("`n")) { $storyRaw += "`r`n" }

$storyRaw += $storyEntry

}

Set-Content -LiteralPath $storyAbs -Value $storyRaw -Encoding UTF8

Write-Host "ARTEFACT-SYNC-GATE: STORY   $storyRel"

} catch {

$failed += "$storyRel :: $($_.Exception.Message)"

Write-Host "ARTEFACT-SYNC-GATE: FAILED  $storyRel :: $($_.Exception.Message)"

}

$artefactIdNum = Get-NextArtefactId -Root $WorkspaceRoot

$artefactId = "id${artefactIdNum}"

$intentRel = ".pdm/intents/${artefactId}_${wi}_v1.md"

$promptRel = ".pdm/prompts/${artefactId}_${wi}_v1.md"

$testRel   = ".pdm/tests/prompts/${artefactId}_${wi}_v1.md"

$intentBody = @"

<!-- AI-native Delivery Experience - IntDEx. -->

# Intent - $wi

## Product Name

XYZ Website

$(Build-MetadataBlock -Stage 'intent' -Work $wi -Stamp $stamp -ArtefactId $artefactId)

## Intent

- **Behavioural Goal:** $Summary

- **Acceptance Criteria (draft - human MUST replace with enumerated, falsifiable criteria before validation):**

- [PLACEHOLDER] Define the specific observable outcome(s) that prove "$wi" succeeded (exact output, state, or artefact - not just "implemented").

- [PLACEHOLDER] Define explicit failure/rejection conditions (what would make this work item fail review).

- No regression in adjacent functionality: <name the adjacent surface(s) explicitly>.

- **HITL / Security Considerations (draft - human MUST confirm or clear):**

- HITL checkpoint required before this work item is treated as validated: <Yes/No - state which governance_v1.md tier applies>.

- Security/ethics impact: <None assumed by default - reviewer must confirm; see ethics_constraints_v1.md>.

- **Constraints Referenced:** `.pdm/constraints/` (if populated)

- **Context Referenced:** `.pdm/contexts/` (if populated)

- **Mapped Prompt:** $wi

- **Mapped Test:** $wi

- **Validated By:** UNVALIDATED

- **Status:** draft

## Out of Scope

Add/keep this chapter only if there is real content to state for "$wi"; remove it entirely when

there is nothing deliberately excluded worth recording.

- [PLACEHOLDER] <behaviour, surface, or follow-up explicitly NOT covered by this work item, if any>

"@

$promptBody = @"

# Prompt - $wi

## Product Name

XYZ Website

$(Build-MetadataBlock -Stage 'prompt' -Work $wi -Stamp $stamp -ArtefactId $artefactId)

## Prompt

- **Mapped Intent:** $wi

- **Instructions:** Execute the requested work item using the summary and preserve compatibility.

- **Success Signal (draft - human MUST replace with a concrete, checkable signal):** [PLACEHOLDER] e.g. specific log line, exit code, file diff, or output value that confirms success.

- **Known Failure Modes (draft):** [PLACEHOLDER] list edge cases or inputs likely to break this work item.

- **HITL / Security Note:** If this prompt authors, edits, or executes code/config that is security- or ethics-relevant, escalate per governance_v1.md before treating output as final.

- **Version:** v1

## Deterministic Data

~~~yaml

work_item: $wi

summary: "$(Escape-TableCell -Text $Summary)"

~~~

"@

$testBody = @"

# Test - $wi

## Product Name

XYZ Website

$(Build-MetadataBlock -Stage 'test' -Work $wi -Stamp $stamp -ArtefactId $artefactId)

## Test

- **Mapped Intent:** $wi

- **Mapped Prompt:** $wi

- **Expected Behaviour (draft - human MUST replace with an explicit, falsifiable pass condition):** [PLACEHOLDER] Requested outcome matches summary while preserving existing behaviour, AND <specific measurable criterion, e.g. no new errors, exact log/output content, no regression in named adjacent component>.

- **Steps:**

1. Execute or inspect changed behaviour for work item "$wi".

2. Verify the explicit pass condition above is met (not just "no error").

3. Check for regressions in adjacent functionality: <name the adjacent surface(s)>.

- **Result Location:** .pdm/tests/prompts/results/

"@

Write-IfAbsent -RelPath $intentRel -Body $intentBody

Write-IfAbsent -RelPath $promptRel -Body $promptBody

Write-IfAbsent -RelPath $testRel   -Body $testBody

Write-Host "ARTEFACT-SYNC-GATE: scanned=5 created=$($created.Count) existing=$($existing.Count) failed=$($failed.Count) work_item=$wi artefact_id=$artefactId"

if ($failed.Count -gt 0) { foreach ($f in $failed) { Write-Host "ARTEFACT-SYNC-GATE: ERROR   $f" }; return 3 }

return 0

}

# =================================================================================================

# BLOCK 6 - COST MANAGEMENT (formerly cost_telemetry.ps1 + cost_manager.ps1)   [on-demand]

# =================================================================================================

function Invoke-CostProbe {

param([string]$Root, [string]$UsageFile)

$result = [ordered]@{

probe_timestamp = (Get-Date -Format 'yyyy-MM-dd HH:mm:ss zzz')

verification_status = 'unverified'

estimation_method = 'model-self-report'

source_type = 'none'

source_detail = ''

reason = ''

}

try {

if ([string]::IsNullOrWhiteSpace($UsageFile)) { $UsageFile = $env:INTDEX_USAGE_FILE }

if (-not [string]::IsNullOrWhiteSpace($UsageFile) -and (Test-Path -LiteralPath $UsageFile -PathType Leaf)) {

$item = Get-Item -LiteralPath $UsageFile

if ($item.Length -gt 0) {

$result.verification_status = 'verified'; $result.estimation_method = 'provider-usage-export'

$result.source_type = 'usage-file'; $result.source_detail = $item.FullName

$result.reason = 'Authoritative provider usage export found.'

} else { $result.reason = 'Usage export file exists but is empty.' }

}

if ($result.verification_status -ne 'verified') {

$apiCandidates = @('INTDEX_PROVIDER_USAGE_ENDPOINT', 'OPENAI_ADMIN_KEY', 'AZURE_OPENAI_USAGE_ENDPOINT')

$foundApi = $apiCandidates | Where-Object { -not [string]::IsNullOrWhiteSpace([Environment]::GetEnvironmentVariable($_)) } | Select-Object -First 1

if ($foundApi) {

$result.verification_status = 'verified'; $result.estimation_method = 'provider-usage-api'

$result.source_type = 'usage-api'; $result.source_detail = "env:$foundApi"

$result.reason = 'Provider usage API credential present.'

}

}

if ($result.verification_status -ne 'verified') {

$ghToken = [Environment]::GetEnvironmentVariable('INTDEX_GITHUB_METRICS_TOKEN')

$ghOrg = [Environment]::GetEnvironmentVariable('INTDEX_GITHUB_ORG')

if (-not [string]::IsNullOrWhiteSpace($ghToken) -and -not [string]::IsNullOrWhiteSpace($ghOrg)) {

$result.verification_status = 'verified'; $result.estimation_method = 'github-copilot-metrics-api'

$result.source_type = 'copilot-metrics-api'; $result.source_detail = "org:$ghOrg"

$result.reason = 'GitHub Copilot metrics API configuration present.'

}

}

if ($result.verification_status -ne 'verified' -and [string]::IsNullOrWhiteSpace($result.reason)) {

$result.reason = 'No authoritative provider usage source available. Operating in model self-report - unverified mode.'

}

} catch {

$result.verification_status = 'unverified'; $result.estimation_method = 'model-self-report'

$result.source_type = 'error'; $result.reason = "Probe failure: $($_.Exception.Message)"

}

return $result

}

function Invoke-CostPhase {

param([string]$Mode)

# Interaction-level tracking only. The prompt-level ledger and both generated markdown cost

# logs were retired: interaction_cost_events_v1.csv is the SOLE cost artefact for this engine.

$costPath = Join-Path $WorkspaceRoot '.pdm\ai_delivery_engine'

$interactionCsv = Join-Path $costPath 'interaction_cost_events_v1.csv'

$interactionHeaderLine = 'timestamp,interaction_id,event_phase,model,estimated_input_tokens,estimated_output_tokens,estimated_tool_calls,estimated_total_euro,actual_total_euro,estimation_method,verification_status,notes'

if (-not (Test-Path -LiteralPath $costPath -PathType Container)) { New-Item -ItemType Directory -Path $costPath -Force | Out-Null }

function Initialize-LedgerFile { param([string]$Path, [string]$Header) if (-not (Test-Path -LiteralPath $Path -PathType Leaf)) { Set-Content -LiteralPath $Path -Value $Header -Encoding UTF8 } }

function Repair-TrailingNewline {

param([string]$Path)

if (-not (Test-Path -LiteralPath $Path -PathType Leaf)) { return }

$raw = [System.IO.File]::ReadAllText($Path)

if ($raw.Length -eq 0) { return }

if ($raw -notmatch "(`r`n|`n)$") { [System.IO.File]::AppendAllText($Path, [Environment]::NewLine) }

}

function Repair-GluedHeaderRow {

param([string]$Path, [string]$Header)

if (-not (Test-Path -LiteralPath $Path -PathType Leaf)) { return }

$raw = [System.IO.File]::ReadAllText($Path)

if ($raw.StartsWith($Header) -and $raw.Length -gt $Header.Length -and $raw.Substring($Header.Length, 2) -eq '20') {

$rest = $raw.Substring($Header.Length)

[System.IO.File]::WriteAllText($Path, $Header + [Environment]::NewLine + $rest)

}

}

Initialize-LedgerFile -Path $interactionCsv -Header $interactionHeaderLine

Repair-GluedHeaderRow -Path $interactionCsv -Header $interactionHeaderLine

Repair-TrailingNewline -Path $interactionCsv

function Update-LedgerSchema {

param([string]$Path, [string]$Header)

$lines = @(Get-Content -LiteralPath $Path)

if ($lines.Count -eq 0) { Set-Content -LiteralPath $Path -Value $Header -Encoding UTF8; return $true }

if ($lines[0] -eq $Header) { return $false }

if ($lines[0] -notmatch 'estimation_method') {

$newLines = @($Header)

for ($i = 1; $i -lt $lines.Count; $i++) {

$row = $lines[$i]

if ([string]::IsNullOrWhiteSpace($row)) { continue }

$fields = $row -split ','

$notes = $fields[$fields.Count - 1]

$head = ($fields[0..($fields.Count - 2)]) -join ','

$newLines += "$head,model-self-report,unverified,$notes"

}

Set-Content -LiteralPath $Path -Value $newLines -Encoding UTF8

return $true

}

return $false

}

$interactionMigrated = Update-LedgerSchema -Path $interactionCsv -Header $interactionHeaderLine

if ($interactionMigrated) { Write-Host 'COST: migrated interaction ledger to verification-aware schema.' }

if ($Mode -eq 'cost-migrate') { Write-Host 'COST: migrate completed.'; return 0 }

if ($Mode -eq 'cost-probe') {

$r = Invoke-CostProbe -Root $WorkspaceRoot -UsageFile $UsageFilePath

Write-Host (($r.GetEnumerator() | ForEach-Object { "$($_.Key)=$($_.Value)" }) -join '; ')

return 0

}

$estimationMethod = 'model-self-report'

$verificationStatus = 'unverified'

if (-not $SkipProbe) {

$probe = Invoke-CostProbe -Root $WorkspaceRoot -UsageFile $UsageFilePath

if ($probe.verification_status -eq 'verified') { $estimationMethod = $probe.estimation_method; $verificationStatus = 'verified' }

}

$actual = $ActualTotalEuro

if ($verificationStatus -ne 'verified') { $actual = '' }

$ts = if ([string]::IsNullOrWhiteSpace($Timestamp)) { Get-Date -Format 'yyyy-MM-dd HH:mm:ss zzz' } else { $Timestamp }

function Format-CsvField { param([string]$Value) if ($null -eq $Value) { return '' }; return ($Value -replace ',', ';') }

if ($Mode -eq 'cost-append-interaction') {

$row = '{0},{1},{2},{3},{4},{5},{6},{7},{8},{9},{10},{11}' -f $ts, (Format-CsvField $InteractionId), $EventPhase, (Format-CsvField $Model), $EstimatedInputTokens, $EstimatedOutputTokens, $EstimatedToolCalls, $EstimatedTotalEuro, $actual, $estimationMethod, $verificationStatus, (Format-CsvField $Notes)

# Latest-first: insert the new row immediately after the header, not at end-of-file, so

# the most recent interaction is always the first data row when the CSV is opened/read.

$existingLines = @(Get-Content -LiteralPath $interactionCsv)

if ($existingLines.Count -eq 0) { $existingLines = @($interactionHeaderLine) }

$headerLine = $existingLines[0]

$dataLines = if ($existingLines.Count -gt 1) { $existingLines[1..($existingLines.Count - 1)] } else { @() }

$newLines = @($headerLine) + @($row) + $dataLines

Set-Content -LiteralPath $interactionCsv -Value $newLines -Encoding UTF8

}

if ($Mode -eq 'cost-rebuild') {

$interactionRows = @(Import-Csv -LiteralPath $interactionCsv | Where-Object { $_.timestamp -and $_.interaction_id })

$unverifiedInteraction = @($interactionRows | Where-Object { $_.verification_status -ne 'verified' }).Count

Write-Host "COST: interaction_cost_events_v1.csv has $($interactionRows.Count) row(s), $unverifiedInteraction unverified. No markdown log is generated; the CSV is the sole cost artefact."

}

Write-Host "COST: completed mode $Mode"

return 0

}

# =================================================================================================

# BLOCK 7 - LIFECYCLE LEDGER (formerly lifecycle_manager.ps1)                       [on-demand]

# =================================================================================================

function Invoke-LifecyclePhase {

param([string]$Mode)

$ledger = Join-Path $WorkspaceRoot '.pdm\ai_delivery_engine\lifecycle_events_v1.csv'

$validLedgerStages = @('intent', 'prompt', 'implementation', 'validation', 'release')

$validLedgerEvents = @('created', 'started', 'completed', 'blocked', 'unblocked', 'released')

$stamp = Get-Date -Format 'yyyy-MM-dd HH:mm:ss zzz'

function Escape-Csv { param([string]$v) if ($v -match '[,"]') { '"' + ($v -replace '"', '""') + '"' } else { $v } }

if ($Mode -eq 'lifecycle-stamp') {

$essential = @(Get-IntDExEssentialLeafNames -WorkspaceRoot $WorkspaceRoot)

if ($essential.Count -eq 0) {

Write-Host 'LIFECYCLE: BLOCK. No essential files resolved from manifest markers.'

return 1

}

$files = Get-ChildItem -LiteralPath (Join-Path $WorkspaceRoot '.pdm') -Recurse -Filter *.md -File |

Where-Object { $_.FullName -notlike '*\.pdm\ai_delivery_engine\bundles\*' }

$stamped = 0; $skipped = 0

foreach ($f in $files) {

if ($essential -contains $f.Name) { Write-Host "  PROTECTED $($f.Name) (essential file, never modified)"; $skipped++; continue }

$text = Get-Content -LiteralPath $f.FullName -Raw

if ($text -match '(?m)^##\s+Artefact Metadata\s*$') { $skipped++; continue }

$lines = Get-Content -LiteralPath $f.FullName

$idx = -1

for ($i = 0; $i -lt $lines.Count; $i++) { if ($lines[$i] -match '^##\s+Product Name\s*$') { $idx = $i + 1; break } }

if ($idx -lt 0) { $skipped++; continue }

$created = (Get-Item -LiteralPath $f.FullName).CreationTime.ToString('yyyy-MM-dd HH:mm:ss zzz')

$block = @('', '## Artefact Metadata', "- Created: $created", '- Created By: engine', '- Stage: engine', '- Work Item: unassigned', '- Timestamp Source: filesystem-creation-time')

$new = @(); $new += $lines[0..$idx]; $new += $block

if ($idx + 1 -lt $lines.Count) { $new += $lines[($idx + 1)..($lines.Count - 1)] }

Set-Content -LiteralPath $f.FullName -Value $new -Encoding UTF8

$stamped++

Write-Host "  STAMPED $($f.FullName.Substring($WorkspaceRoot.Length + 1))"

}

Write-Host "LIFECYCLE: stamped=$stamped already-stamped-or-skipped=$skipped"

return 0

}

if ($Mode -eq 'lifecycle-release' -and [string]::IsNullOrWhiteSpace($Actor)) {

Write-Host 'LIFECYCLE: BLOCK. A release event requires -Actor.'

return 1

}

$ledgerStage = $Stage

$ledgerEvent = $EventName

if ($Mode -eq 'lifecycle-release') { $ledgerStage = 'release'; $ledgerEvent = 'released' }

if ([string]::IsNullOrWhiteSpace($WorkItem) -or [string]::IsNullOrWhiteSpace($ledgerStage)) {

Write-Host 'LIFECYCLE: BLOCK. -WorkItem and -Stage are required.'

return 1

}

if ($validLedgerStages -notcontains $ledgerStage) {

Write-Host "LIFECYCLE: BLOCK. Invalid ledger stage '$ledgerStage'. Valid: $($validLedgerStages -join ', ')"

return 1

}

if ([string]::IsNullOrWhiteSpace($ledgerEvent)) { Write-Host 'LIFECYCLE: BLOCK. -Event is required.'; return 1 }

if ($validLedgerEvents -notcontains $ledgerEvent) {

Write-Host "LIFECYCLE: BLOCK. Invalid event '$ledgerEvent'. Valid: $($validLedgerEvents -join ', ')"

return 1

}

try {

if (-not (Test-Path -LiteralPath $ledger -PathType Leaf)) {

Set-Content -LiteralPath $ledger -Value 'timestamp,work_item,stage,event,actor,verification_source,notes' -Encoding UTF8

}

$row = @($stamp, (Escape-Csv $WorkItem), (Escape-Csv $ledgerStage), (Escape-Csv $ledgerEvent), (Escape-Csv $Actor), (Escape-Csv $LedgerVerificationSource), (Escape-Csv $Notes)) -join ','

Add-Content -LiteralPath $ledger -Value $row -Encoding UTF8

Write-Host "LIFECYCLE: appended -> $row"

return 0

} catch {

Write-Host "LIFECYCLE: WRITE FAILURE :: $($_.Exception.Message)"

return 3

}

}

# =================================================================================================

# BLOCK 8 - METRICS / TRACEABILITY / COVERAGE (formerly metrics_report.ps1)          [on-demand]

# =================================================================================================

function Invoke-MetricsPhase {

$eng = Join-Path $WorkspaceRoot '.pdm\ai_delivery_engine'

$stamp = Get-Date -Format 'yyyy-MM-dd HH:mm:ss zzz'

$rows = @()

$script:rows = $rows

function Metric { param($Name, $Value, $Source, $Tier) $script:rows += "| $Name | $Value | $Source | $Tier |" }

function CountRows { param($Path) if (Test-Path -LiteralPath $Path -PathType Leaf) { $l = @(Get-Content -LiteralPath $Path); [Math]::Max(0, $l.Count - 1) } else { 'NOT-COMPUTABLE' } }

$results = Join-Path $WorkspaceRoot '.pdm\tests\prompts\results'

if (Test-Path -LiteralPath $results -PathType Container) {

$rf = @(Get-ChildItem -LiteralPath $results -Filter *.md -File -Recurse)

Metric 'test_result_artefacts' $rf.Count 'filesystem scan (recursive)' 'executed'

$passCount = 0; $unver = 0

foreach ($f in $rf) {

$t = Get-Content -LiteralPath $f.FullName -Raw

if ($t -match 'PASS') { $passCount++ }

if ($t -match 'UNVERIFIED') { $unver++ }

}

Metric 'results_asserting_pass' $passCount 'filesystem scan (recursive)' 'executed'

Metric 'results_marked_unverified' $unver 'filesystem scan (recursive)' 'executed'

} else {

$rf = @()

Metric 'test_result_artefacts' 'NOT-COMPUTABLE' 'results directory absent' 'none'

Metric 'results_asserting_pass' 'NOT-COMPUTABLE' 'results directory absent' 'none'

Metric 'results_marked_unverified' 'NOT-COMPUTABLE' 'results directory absent' 'none'

}

Metric 'lifecycle_events' (CountRows (Join-Path $eng 'lifecycle_events_v1.csv')) 'lifecycle_events_v1.csv' 'executed'

Metric 'interaction_cost_events' (CountRows (Join-Path $eng 'interaction_cost_events_v1.csv')) 'interaction_cost_events_v1.csv' 'executed'

$hitl = Join-Path $eng 'hitl_checkpoints_v1.md'

if (Test-Path -LiteralPath $hitl -PathType Leaf) {

$h = Get-Content -LiteralPath $hitl -Raw

Metric 'hitl_entries' ([regex]::Matches($h, '(?m)^\s*-\s+user_name\s*:').Count) 'hitl_checkpoints_v1.md' 'executed'

} else { Metric 'hitl_entries' 'NOT-COMPUTABLE' 'register absent' 'none' }

$risk = Join-Path $eng 'risk_log_v1.md'

if (Test-Path -LiteralPath $risk -PathType Leaf) {

$r = Get-Content -LiteralPath $risk -Raw

Metric 'risks_logged' ([regex]::Matches($r, '(?m)^\|\s*R-\d{3}').Count) 'risk_log_v1.md' 'executed'

} else { Metric 'risks_logged' 'NOT-COMPUTABLE' 'risk log absent' 'none' }

$constraintArtefacts = @('ethics_constraints_v1.md', 'evidential_independence_v1.md', 'incident_autonomy_constraints_v1.md', 'untrusted_content_constraint_v1.md', 'engine_capability_boundary_v1.md', 'generated_code_security_v1.md')

Metric 'engine_constraint_artefacts' (@($constraintArtefacts | Where-Object { Test-Path -LiteralPath (Join-Path $eng $_) -PathType Leaf }).Count) 'ai_delivery_engine constraint artefacts' 'executed'

foreach ($d in @('epics', 'features', 'intents', 'prompts', 'contexts')) {

$dp = Join-Path $WorkspaceRoot ".pdm\$d"

if (Test-Path -LiteralPath $dp -PathType Container) { Metric "artefacts_$d" (@(Get-ChildItem -LiteralPath $dp -Filter *.md -File).Count) "$d directory" 'executed' }

else { Metric "artefacts_$d" 'NOT-COMPUTABLE' 'directory absent' 'none' }

}

$traceCols = @('Intent', 'Prompt', 'Epic', 'Feature', 'Context', 'Test', 'Result')

$script:traceCols = $traceCols

$traceSpecs = @(

@{ Col = 'Intent'; Rel = '.pdm\intents' }, @{ Col = 'Prompt'; Rel = '.pdm\prompts' },

@{ Col = 'Epic'; Rel = '.pdm\epics' }, @{ Col = 'Feature'; Rel = '.pdm\features' }, @{ Col = 'Context'; Rel = '.pdm\contexts' }

)

$trace = @{}

$script:trace = $trace

function Get-TraceBucket {

param([string]$WorkItemName)

if (-not $script:trace.ContainsKey($WorkItemName)) {

$b = @{}

foreach ($c in $script:traceCols) { $b[$c] = @() }

$b['Sources'] = @()

$script:trace[$WorkItemName] = $b

}

return $script:trace[$WorkItemName]

}

function Get-WorkItemFromText {

param([string]$Text)

$m = [regex]::Match($Text, '(?m)^-\s*Work Item:\s*(.+?)\s*$')

if ($m.Success -and $m.Groups[1].Value.Trim()) { return $m.Groups[1].Value.Trim() }

return 'UNSTAMPED'

}

foreach ($spec in $traceSpecs) {

$dp = Join-Path $WorkspaceRoot $spec.Rel

if (-not (Test-Path -LiteralPath $dp -PathType Container)) { continue }

foreach ($f in @(Get-ChildItem -LiteralPath $dp -Filter *.md -File)) {

$wi = Get-WorkItemFromText (Get-Content -LiteralPath $f.FullName -Raw)

(Get-TraceBucket $wi)[$spec.Col] += $f.Name

}

}

$testDir = Join-Path $WorkspaceRoot '.pdm\tests\prompts'

if (Test-Path -LiteralPath $testDir -PathType Container) {

foreach ($f in @(Get-ChildItem -LiteralPath $testDir -Filter *.md -File)) {

$wi = Get-WorkItemFromText (Get-Content -LiteralPath $f.FullName -Raw)

(Get-TraceBucket $wi)['Test'] += $f.Name

}

}

foreach ($f in $rf) {

$text = Get-Content -LiteralPath $f.FullName -Raw

$wi = Get-WorkItemFromText $text

$b = Get-TraceBucket $wi

$b['Result'] += $f.Name

foreach ($m in [regex]::Matches($text, '(?im)verification_source\s*[:|]\s*`?([a-z\-]+)`?')) { $b['Sources'] += $m.Groups[1].Value.ToLower() }

}

function Join-Cell { param($Items) $v = @($Items | Sort-Object -Unique); if ($v.Count -eq 0) { return '-' }; return ($v -join '<br>') }

$workItems = @($trace.Keys | Sort-Object)

Metric 'traced_work_items' (@($workItems | Where-Object { $_ -ne 'UNSTAMPED' }).Count) 'Work Item field of every delivery artefact' 'executed'

Metric 'unstamped_delivery_artefacts' (@(if ($trace.ContainsKey('UNSTAMPED')) { $traceCols | ForEach-Object { $trace['UNSTAMPED'][$_] } }).Count) 'artefacts carrying no Work Item' 'executed'

$tr = @()

$tr += '<!-- AI-native Delivery Experience -->'

$tr += ''; $tr += '# Artefact Traceability (v1)'; $tr += ''; $tr += '## Product Name'; $tr += 'XYZ Website'; $tr += ''

$tr += '## Artefact Metadata'; $tr += "- Created: $stamp"; $tr += '- Created By: engine'; $tr += '- Stage: engine'

$tr += '- Work Item: engine_traceability'; $tr += '- Timestamp Source: engine-clock'; $tr += ''

$tr += 'GENERATED FILE. Produced by per_message_deterministic_script.ps1 -Phase metrics. Never hand-edit.'; $tr += ''

$tr += '## Rule'

$tr += 'Traceability completeness is NEVER a substitute for correctness evidence. UNSTAMPED means the'

$tr += 'artefact carries no Work Item and therefore cannot be traced at all.'; $tr += ''

$tr += '## Mapping'; $tr += ''

$tr += '| Work Item | Intent | Prompt | Epic | Feature | Context | Test | Result |'

$tr += '|---|---|---|---|---|---|---|---|'

if ($workItems.Count -eq 0) { $tr += '| _(no delivery artefact exists yet)_ | - | - | - | - | - | - | - |' }

else {

foreach ($wi in $workItems) {

$b = $trace[$wi]

$cells = @($traceCols | ForEach-Object { Join-Cell $b[$_] })

$tr += "| $wi | " + ($cells -join ' | ') + ' |'

}

}

$tr += ''; $tr += '## Scripts'

$tr += '- `per_message_deterministic_script.ps1` (the ONLY per-turn script; also runs all on-demand phases: cost, lifecycle, metrics, code-security, bundles, completeness)'

$tr += '- `ai_delivery_engine_initialisation.ps1` (initialisation and repair only)'

$tr += ''

$cv = @()

$cv += '<!-- AI-native Delivery Experience - IntDEx. -->'

$cv += ''; $cv += '# Functionality Coverage Matrix (v1)'; $cv += ''; $cv += '## Product Name'; $cv += 'XYZ Website'; $cv += ''

$cv += '## Artefact Metadata'; $cv += "- Created: $stamp"; $cv += '- Created By: engine'; $cv += '- Stage: engine'

$cv += '- Work Item: engine_coverage'; $cv += '- Timestamp Source: engine-clock'; $cv += ''

$cv += 'GENERATED FILE. Produced by per_message_deterministic_script.ps1 -Phase metrics. Never hand-edit.'; $cv += ''

$cv += '## Rule'

$cv += 'Coverage completeness is not correctness evidence. A work item with no result artefact is'

$cv += 'reported NONE, never assumed covered.'; $cv += ''

$cv += '| Functionality (Work Item) | Intent | Feature Ref | Test Ref | Result | verification_source |'

$cv += '|---|---|---|---|---|---|'

if ($workItems.Count -eq 0) { $cv += '| _(no delivery artefact exists yet)_ | - | - | - | - | NONE |' }

else {

foreach ($wi in $workItems) {

$b = $trace[$wi]

$src = @($b['Sources'] | Sort-Object -Unique)

$srcCell = if ($src.Count -eq 0) { 'NONE' } else { ($src -join ', ') }

$cv += "| $wi | " + (Join-Cell $b['Intent']) + ' | ' + (Join-Cell $b['Feature']) + ' | ' + (Join-Cell $b['Test']) + ' | ' + (Join-Cell $b['Result']) + " | $srcCell |"

}

}

$cv += ''

# metrics_report_v1.csv: append-only, latest-first. Each -Phase metrics run inserts its full

# snapshot (one row per metric, all sharing this run's timestamp) immediately after the header,

# ahead of every prior run's rows. Past observations are never edited, removed or overwritten -

# only the CSV accumulates run history; there is no markdown report anymore.

$metricsCsv = Join-Path $eng 'metrics_report_v1.csv'

$metricsHeaderLine = 'timestamp,metric,value,data_source,verification_tier'

function Format-MetricCsvField { param([string]$Value) if ($null -eq $Value) { return '' }; return ($Value -replace ',', ';') }

$newMetricRows = @()

foreach ($r in $script:rows) {

# $script:rows entries are '| Name | Value | Source | Tier |' markdown cells; parse them back out.

$cells = $r.Trim('|', ' ') -split '\s*\|\s*'

$newMetricRows += '{0},{1},{2},{3},{4}' -f $stamp, (Format-MetricCsvField $cells[0]), (Format-MetricCsvField $cells[1]), (Format-MetricCsvField $cells[2]), (Format-MetricCsvField $cells[3])

}

$existingMetricLines = if (Test-Path -LiteralPath $metricsCsv -PathType Leaf) { @(Get-Content -LiteralPath $metricsCsv) } else { @() }

if ($existingMetricLines.Count -eq 0) { $existingMetricLines = @($metricsHeaderLine) }

$metricsHeaderOut = $existingMetricLines[0]

$metricsDataLines = if ($existingMetricLines.Count -gt 1) { $existingMetricLines[1..($existingMetricLines.Count - 1)] } else { @() }

$metricsNewLines = @($metricsHeaderOut) + $newMetricRows + $metricsDataLines

try {

Set-Content -LiteralPath $metricsCsv -Value $metricsNewLines -Encoding UTF8

Set-Content -LiteralPath (Join-Path $eng 'artefact_traceability_v1.md') -Value $tr -Encoding UTF8

Set-Content -LiteralPath (Join-Path $eng 'functionality_coverage_matrix_v1.md') -Value $cv -Encoding UTF8

Write-Host "METRICS: appended $($newMetricRows.Count) row(s) for this run to metrics_report_v1.csv (latest-first; no prior observation replaced)."

Write-Host "METRICS: traceability and coverage regenerated, $($workItems.Count) work item(s)."

return 0

} catch {

Write-Host "METRICS: WRITE FAILURE :: $($_.Exception.Message)"

return 3

}

}

# =================================================================================================

# BLOCK 9 - CODE SECURITY GATE (formerly code_security_gate.ps1)  GS-03/GS-04       [on-demand]

# =================================================================================================

function Invoke-CodeSecurityPhase {

$findings = @(); $scanned = 0

$skipDirs = @('\.git\', '\node_modules\', '\vendor\', '\.vscode\', '\.pdm\ai_delivery_engine\bundles\')

$secretPatterns = @(

@{ Id = 'GS-03'; Name = 'AWS access key id'; Rx = 'AKIA[0-9A-Z]{16}' },

@{ Id = 'GS-03'; Name = 'Private key block'; Rx = '-----BEGIN (RSA |EC |OPENSSH |PGP )?PRIVATE KEY-----' },

@{ Id = 'GS-03'; Name = 'Slack token'; Rx = 'xox[baprs]-[0-9A-Za-z-]{10,}' },

@{ Id = 'GS-03'; Name = 'GitHub token'; Rx = 'gh[pousr]_[0-9A-Za-z]{36,}' },

@{ Id = 'GS-03'; Name = 'Generic assigned secret'; Rx = '(?i)\b(password|passwd|pwd|secret|api[_-]?key|apikey|access[_-]?token|auth[_-]?token)\s*[:=]\s*["''][^"''$\{\<\s]{8,}["'']' }

)

$defaultPatterns = @(

@{ Id = 'GS-04'; Name = 'Common default credential'; Rx = '(?i)["''](admin|root|administrator)["'']\s*[,:=>]{1,2}\s*["''](admin|password|root|123456|changeme|admin123|pass)["'']' },

@{ Id = 'GS-04'; Name = 'Seeded/default password wording'; Rx = '(?i)\b(default|seeded|initial|temporary)\s+(admin\s+)?password\b' },

@{ Id = 'GS-04'; Name = 'TLS verification disabled'; Rx = '(?i)(verify_peer\s*=>\s*false|CURLOPT_SSL_VERIFYPEER\s*,\s*(false|0)|rejectUnauthorized\s*:\s*false)' },

@{ Id = 'GS-04'; Name = 'Debug or display_errors enabled'; Rx = '(?i)(display_errors\s*[,=]\s*["'']?(1|on|true)|APP_DEBUG\s*=\s*true|WP_DEBUG.{0,10}true)' },

@{ Id = 'GS-04'; Name = 'Permissive CORS wildcard'; Rx = '(?i)Access-Control-Allow-Origin["'']?\s*[:,]\s*["'']\*' }

)

$allPatterns = $secretPatterns + $defaultPatterns

$exts = @('.php', '.js', '.ts', '.py', '.ps1', '.sh', '.sql', '.json', '.yml', '.yaml', '.xml', '.ini', '.conf', '.env', '.htaccess', '.md')

foreach ($f in (Get-ChildItem -LiteralPath $WorkspaceRoot -Recurse -File -ErrorAction SilentlyContinue)) {

$full = $f.FullName

if ($skipDirs | Where-Object { $full -like "*$_*" }) { continue }

if ($exts -notcontains $f.Extension.ToLower() -and $f.Name -ne '.htaccess') { continue }

if ($f.Name -eq 'per_message_deterministic_script.ps1' -or $f.Name -like 'ai_delivery_engine_initialisation*.ps1') { continue }

$scanned++

$lineNo = 0

foreach ($line in (Get-Content -LiteralPath $full -ErrorAction SilentlyContinue)) {

$lineNo++

foreach ($p in $allPatterns) {

if ($line -match $p.Rx) {

$rel = $full.Substring($WorkspaceRoot.Length).TrimStart('\') -replace '\\', '/'

$snippet = $line.Trim()

if ($snippet.Length -gt 90) { $snippet = $snippet.Substring(0, 90) + '...' }

$findings += [PSCustomObject]@{ Id = $p.Id; Name = $p.Name; File = $rel; Line = $lineNo; Text = $snippet }

}

}

}

}

Write-Host "CODE-SECURITY-GATE: scanned $scanned file(s) for $($allPatterns.Count) pattern(s)."

Write-Host 'CODE-SECURITY-GATE: SCOPE - pattern matching for GS-03/GS-04 only. Absence of findings does NOT mean secure.'

if ($findings.Count -gt 0) {

Write-Host ''

foreach ($v in $findings) {

Write-Host "  FINDING $($v.Id) $($v.Name)"

Write-Host "          $($v.File):$($v.Line)"

Write-Host "          $($v.Text)"

}

Write-Host ''

Write-Host "CODE-SECURITY-GATE: $($findings.Count) finding(s) require HUMAN triage."

if ($WarnOnly) { Write-Host 'CODE-SECURITY-GATE: WARN-ONLY mode. Not blocking.'; return 0 }

return 1

}

Write-Host 'CODE-SECURITY-GATE: no finding among the implemented patterns.'

Write-Host '                    GS-01 (SAST) and GS-02 (dependency/CVE) remain UNENFORCED in this workspace.'

return 0

}

# =================================================================================================

# BLOCK 10 - BEHAVIORAL BUNDLE MANAGER (formerly behavioral_bundle_manager.ps1)     [on-demand]

# =================================================================================================

function Invoke-BundlePhase {

param([string]$Mode)

$watchedSpecs = @(

'.pdm/ai_delivery_engine/engine_mode_v1.md',

'.pdm/ai_delivery_engine/per_message_deterministic_script.ps1',

'.pdm/ai_delivery_engine/ethics_constraints_v1.md',

'.pdm/ai_delivery_engine/evidential_independence_v1.md',

'.pdm/ai_delivery_engine/engine_capability_boundary_v1.md',

'.pdm/ai_delivery_engine/hitl_checkpoints_v1.md',

'.pdm/ai_delivery_engine/governance_v1.md',

'.github/copilot-instructions.md',

'.pdm/ai_delivery_engine/ai_delivery_engine_manifest_v1.md'

)

$watched = @($watchedSpecs | Where-Object { Test-Path -LiteralPath (Join-Path $WorkspaceRoot ($_ -replace '/', '\')) -PathType Leaf })

$bundlesRoot = Join-Path $WorkspaceRoot '.pdm\ai_delivery_engine\bundles'

if (-not (Test-Path -LiteralPath $bundlesRoot -PathType Container)) { New-Item -ItemType Directory -Path $bundlesRoot -Force | Out-Null }

function Write-BundleManifest {

param([string]$Dir, [string]$Id, [string]$Reason, [string[]]$Files)

$lines = @()

$lines += '<!-- AI-native Delivery Experience - IntDEx. -->'

$lines += ''; $lines += "# Behavioral Bundle $Id"; $lines += ''

$lines += "- Captured: $((Get-Date).ToString('yyyy-MM-dd HH:mm:ss zzz'))"

$lines += "- Reason: $(if ($Reason) { $Reason } else { 'not stated' })"

$lines += '- Files:'

foreach ($f in $Files) { $lines += "  - $f" }

$lines += ''; $lines += 'GENERATED FILE. Do not hand-edit. Restore with:'

$lines += "  per_message_deterministic_script.ps1 -Phase bundle-restore -BundleId $Id"

Set-Content -LiteralPath (Join-Path $Dir 'bundle_manifest.md') -Value ($lines -join "`r`n") -Encoding UTF8

}

if ($Mode -eq 'bundle-snapshot') {

if ($watched.Count -eq 0) { Write-Host 'BUNDLE-MANAGER: nothing to snapshot (no watched files resolved).'; return 1 }

$id = 'bundle_{0}' -f (Get-Date).ToString('yyyyMMdd_HHmmss')

$dir = Join-Path $bundlesRoot $id

if (Test-Path -LiteralPath $dir) { Write-Host "BUNDLE-MANAGER: BLOCK. $id already exists; retry."; return 3 }

try {

New-Item -ItemType Directory -Path $dir -Force | Out-Null

foreach ($rel in $watched) {

$src = Join-Path $WorkspaceRoot ($rel -replace '/', '\')

if (-not (Test-Path -LiteralPath $src -PathType Leaf)) { continue }

Copy-Item -LiteralPath $src -Destination (Join-Path $dir ($rel -replace '/', '_')) -Force

}

Write-BundleManifest -Dir $dir -Id $id -Reason $Reason -Files $watched

Write-Host "BUNDLE-MANAGER: SNAPSHOT $id captured, $($watched.Count) file(s), under .pdm/ai_delivery_engine/bundles/$id/"

return 0

} catch { Write-Host "BUNDLE-MANAGER: WRITE FAILURE :: $($_.Exception.Message)"; return 3 }

}

if ($Mode -eq 'bundle-list') {

$bundles = @(Get-ChildItem -LiteralPath $bundlesRoot -Directory -ErrorAction SilentlyContinue | Sort-Object Name -Descending)

if ($bundles.Count -eq 0) { Write-Host 'BUNDLE-MANAGER: no bundles captured yet.'; return 0 }

Write-Host "BUNDLE-MANAGER: $($bundles.Count) bundle(s), newest first:"

foreach ($b in $bundles) { Write-Host "  $($b.Name)" }

return 0

}

if ($Mode -eq 'bundle-restore') {

if (-not $BundleId) { Write-Host 'BUNDLE-MANAGER: BLOCK. -BundleId is required for Restore.'; return 1 }

$dir = Join-Path $bundlesRoot $BundleId

if (-not (Test-Path -LiteralPath $dir -PathType Container)) { Write-Host "BUNDLE-MANAGER: BLOCK. Bundle '$BundleId' not found."; return 1 }

try {

$restored = @()

foreach ($rel in $watched) {

$src = Join-Path $dir ($rel -replace '/', '_')

if (-not (Test-Path -LiteralPath $src -PathType Leaf)) { continue }

$dest = Join-Path $WorkspaceRoot ($rel -replace '/', '\')

$destParent = Split-Path $dest -Parent

if (-not (Test-Path -LiteralPath $destParent)) { New-Item -ItemType Directory -Path $destParent -Force | Out-Null }

Copy-Item -LiteralPath $src -Destination $dest -Force

$restored += $rel

}

Write-Host "BUNDLE-MANAGER: RESTORED $($restored.Count) file(s) from '$BundleId':"

foreach ($r in $restored) { Write-Host "  $r" }

$hitlPath = Join-Path $WorkspaceRoot '.pdm\ai_delivery_engine\hitl_checkpoints_v1.md'

if (Test-Path -LiteralPath $hitlPath -PathType Leaf) {

$ts = (Get-Date).ToString('yyyy-MM-dd HH:mm:ss zzz')

$entryLines = @('')

$entryLines += "  - user_name: `"$(if ($UserName) { $UserName } else { '' })`""

$entryLines += '    created_by_engine: "Yes"'

$entryLines += '    validated_by_human: "No"'

$entryLines += "    checkpoint_id: `"HITL-BUNDLE-$BundleId`""

$entryLines += '    checkpoint_type: "rollback"'

$entryLines += '    checkpoint_role: "Delivery Manager"'

$entryLines += '    change_severity: "Major"'

$entryLines += '    verification_source: "model-self-report-unverified"'

$entryLines += '    artefacts_inspected:'

foreach ($r in $restored) { $entryLines += "      - `"$r`"" }

$entryLines += "    artefact_reference: `".pdm/ai_delivery_engine/bundles/$BundleId/bundle_manifest.md`""

$entryLines += '    description: >-'

$entryLines += "      Behavioral bundle '$BundleId' was restored, overwriting $($restored.Count) live engine"

$entryLines += '      file(s). This rollback is NOT concluded until a named human sets validated_by_human'

$entryLines += '      to Yes. The engine never sets this field itself.'

$entryLines += '    links:'

$entryLines += "      - `".pdm/ai_delivery_engine/bundles/$BundleId/bundle_manifest.md`""

$entryLines += "      - `".pdm/ai_delivery_engine/per_message_deterministic_script.ps1`""

$entryLines += "    date_time: `"$ts`""

$raw = Get-Content -Raw -LiteralPath $hitlPath

$marker = 'entries:'

$idx = $raw.IndexOf($marker)

if ($idx -ge 0) {

$insertAt = $idx + $marker.Length

$newRaw = $raw.Substring(0, $insertAt) + ($entryLines -join "`r`n") + $raw.Substring($insertAt)

Set-Content -LiteralPath $hitlPath -Value $newRaw -Encoding UTF8 -NoNewline

Write-Host "  HITL    Major checkpoint HITL-BUNDLE-$BundleId recorded, UNVALIDATED."

} else { Write-Host "  WARN    hitl_checkpoints_v1.md has no 'entries:' marker; checkpoint not recorded automatically." }

} else { Write-Host '  WARN    hitl_checkpoints_v1.md is missing; checkpoint not recorded.' }

return 0

} catch { Write-Host "BUNDLE-MANAGER: WRITE FAILURE :: $($_.Exception.Message)"; return 3 }

}

return 1

}

# =================================================================================================

# BLOCK 11 - ORCHESTRATION

# =================================================================================================

function Invoke-TaskRoutingClassification {

<#

DETERMINISTIC (regex-based, no LLM judgement call) SIMPLE/ADVANCED classifier for

-Phase pre's -UserMessage. This is the single source of truth for the decision of whether

the Level One Model (L1) is allowed to draft the change directly, or whether Copilot must

implement it. dual_ai_llm.py never re-classifies - it only drafts when told SIMPLE here.

EDITABLE BY THE USER: adjust $script:AdvancedPatterns / $script:SimplePatterns in the

USER SETTINGS block near the top of this file; no other file needs to change.

$AdvancedPatterns is checked FIRST and always wins (safe default = ADVANCED).

#>

param([string]$Message = '')

if ([string]::IsNullOrWhiteSpace($Message)) {

return [PSCustomObject]@{ Classification = 'ADVANCED'; Reason = 'no user message supplied' }

}

foreach ($p in $script:AdvancedPatterns) {

if ($Message -match $p) {

return [PSCustomObject]@{ Classification = 'ADVANCED'; Reason = "matched always-advanced pattern '$p'" }

}

}

foreach ($p in $script:SimplePatterns) {

if ($Message -match $p) {

return [PSCustomObject]@{ Classification = 'SIMPLE'; Reason = "matched simple-task pattern '$p'" }

}

}

return [PSCustomObject]@{ Classification = 'ADVANCED'; Reason = 'no simple-task pattern matched (safe default)' }

}

function Write-L1MessageLog {

<#

OPTIONAL, dual-model-mode only. Appends one entry to

.pdm/ai_delivery_engine/messages_from_level1_model.md every time dual_ai_llm.py actually

produces output for a phase call: date/time, phase (pre/post), Work Item, the verbatim user

message, and the L1 (Level One Model) response lines. Best-effort and never blocking - a

write failure here degrades to a WARN, it never affects the phase's own exit code.

#>

param(

[string]$Mode,

[string]$UserMessage,

[string]$WorkItemName = '',

[string[]]$L1Lines = @()

)

$nonEmptyLines = @($L1Lines | Where-Object { $_ -ne $null -and $_.Trim() -ne '' })

if ($nonEmptyLines.Count -eq 0) { return }

$rel = '.pdm/ai_delivery_engine/messages_from_level1_model.md'

$abs = Join-Path $WorkspaceRoot ($rel -replace '/', '\')

$stamp = Get-Date -Format 'yyyy-MM-dd HH:mm:ss zzz'

$marker = '<!-- L1_LOG_ENTRIES_START -->'

if (-not (Test-Path -LiteralPath $abs -PathType Leaf)) {

$header = @"

<!-- AI-native Delivery Experience - IntDEx. -->

# Messages From The Level One Model (L1) - Dual AI LLM Mode (v1)

## Product Name

XYZ Website

## Artefact Metadata

- Created: $stamp

- Created By: engine

- Stage: engine

- Work Item: engine_l1_log

- Timestamp Source: engine-clock

OPTIONAL, dual-model-mode only. Logged automatically by Invoke-LlmComplianceCheck (BLOCK 11)

every time dual_ai_llm.py actually produces output for a phase call (pre-phase compliance

review, post-phase artefact audit, and any task-routing draft). Latest-first. Advisory only -

never ethical clearance, never a correctness claim, never independent verification. If

dual_ai_llm.py is absent, python is unavailable, or the phase call had nothing for L1 to review,

no entry is appended (see DUAL-AI-LLM: SKIPPED/WARN in the console transcript instead).

$marker

"@

try {

$dir = Split-Path $abs -Parent

if (-not (Test-Path -LiteralPath $dir -PathType Container)) { New-Item -ItemType Directory -Path $dir -Force | Out-Null }

Set-Content -LiteralPath $abs -Value $header -Encoding UTF8

} catch {

Write-Host "DUAL-AI-LLM: WARN - could not create $rel ($($_.Exception.Message)); L1 message log skipped."

return

}

}

$wi = if ($WorkItemName) { $WorkItemName } else { '(none)' }

$entryLines = @(

'',

"## $stamp - Phase: $Mode - Work Item: $wi",

'',

'**User Message:**',

$UserMessage,

'',

'**L1 Response:**',

'```'

)

$entryLines += $nonEmptyLines

$entryLines += @('```', '', '---')

$entryBlock = ($entryLines -join "`r`n")

try {

$raw = Get-Content -LiteralPath $abs -Raw

if ($raw -match [regex]::Escape($marker)) {

$raw = $raw -replace [regex]::Escape($marker), ($marker + "`r`n" + $entryBlock)

} else {

if (-not $raw.EndsWith("`n")) { $raw += "`r`n" }

$raw += "$marker`r`n$entryBlock`r`n"

}

Set-Content -LiteralPath $abs -Value $raw -Encoding UTF8

Write-Host "DUAL-AI-LLM: LOGGED ($Mode) -> $rel"

} catch {

Write-Host "DUAL-AI-LLM: WARN - could not append to $rel ($($_.Exception.Message)); non-blocking."

}

}

function Invoke-LlmComplianceCheck {

<#

Opt-in L1 (Level One Model) compliance review/audit bridge. Best-effort and NEVER blocking:

absence of python, absence of dual_ai_llm.py (DualAiLlm was not opted in at init time), or any

runtime failure all degrade to a WARN and exit 0. This is advisory only - it is never ethical

clearance, never a correctness claim, and never independent verification.

#>

param(

[ValidateSet('pre', 'post')][string]$Mode,

[string]$Message = '',

[string]$WorkItemName = ''

)

$pyScript = Join-Path $WorkspaceRoot '.pdm\ai_delivery_engine\dual_ai_llm.py'

if (-not (Test-Path -LiteralPath $pyScript -PathType Leaf)) {

Write-Host "DUAL-AI-LLM: SKIPPED ($Mode) - dual_ai_llm.py not present (opt-in; pass -DualAiLlm Yes at init time to create it)."

return

}

if ([string]::IsNullOrWhiteSpace($Message)) {

Write-Host "DUAL-AI-LLM: SKIPPED ($Mode) - no -UserMessage supplied for this phase call, nothing for L1 to review."

return

}

$pyCmd = Get-Command python -ErrorAction SilentlyContinue

if (-not $pyCmd) { $pyCmd = Get-Command python3 -ErrorAction SilentlyContinue }

if (-not $pyCmd) {

Write-Host "DUAL-AI-LLM: WARN ($Mode) - no python/python3 interpreter found on PATH; L1 review skipped."

return

}

$prevWorkItemEnv = $env:INTDEX_WORK_ITEM

$prevClassEnv = $env:INTDEX_TASK_CLASSIFICATION

$prevReasonEnv = $env:INTDEX_TASK_REASON

try {

if ($WorkItemName) { $env:INTDEX_WORK_ITEM = $WorkItemName }

if ($Mode -eq 'pre') {

$routing = Invoke-TaskRoutingClassification -Message $Message

Write-Host "TASK-ROUTING-GATE: CLASSIFICATION=$($routing.Classification) :: $($routing.Reason)"

$env:INTDEX_TASK_CLASSIFICATION = $routing.Classification

$env:INTDEX_TASK_REASON = $routing.Reason

}

Write-Host ''

Write-Host "-- dual_ai_llm ($Mode) --"

# BUGFIX (P2): a bare native-command pipeline here leaks python's stdout into THIS

# function's own output stream. Since callers capture this function via

# `$overall = Invoke-PrePhase|Invoke-PostPhase`, that leaked text becomes part of $overall

# (a mixed array, not a clean int), which then fails to coerce inside `exit $overall`,

# silently producing exit code 0 even when the phase legitimately blocked. Capturing the

# output into a variable and re-emitting it via Write-Host keeps the visible transcript

# identical while guaranteeing NOTHING from this call re-enters the pipeline.

$llmLines = $Message | & $pyCmd.Path $pyScript --stdin

if ($LASTEXITCODE -ne 0) {

Write-Host "DUAL-AI-LLM: WARN ($Mode) - dual_ai_llm.py exited with code $LASTEXITCODE; treated as non-blocking advisory only."

}

foreach ($line in @($llmLines)) { Write-Host $line }

Write-L1MessageLog -Mode $Mode -UserMessage $Message -WorkItemName $WorkItemName -L1Lines @($llmLines)

} catch {

Write-Host "DUAL-AI-LLM: WARN ($Mode) - could not invoke dual_ai_llm.py ($($_.Exception.Message)); non-blocking."

} finally {

if ($prevWorkItemEnv) { $env:INTDEX_WORK_ITEM = $prevWorkItemEnv } else { Remove-Item Env:INTDEX_WORK_ITEM -ErrorAction SilentlyContinue }

if ($prevClassEnv) { $env:INTDEX_TASK_CLASSIFICATION = $prevClassEnv } else { Remove-Item Env:INTDEX_TASK_CLASSIFICATION -ErrorAction SilentlyContinue }

if ($prevReasonEnv) { $env:INTDEX_TASK_REASON = $prevReasonEnv } else { Remove-Item Env:INTDEX_TASK_REASON -ErrorAction SilentlyContinue }

}

}

function Invoke-PrePhase {

$rc = Invoke-EssentialFilesGate

if ($rc -ne 0) { return $rc }

Invoke-ArtefactIdGate | Out-Null

$rc = Invoke-HitlMajorGate

if ($rc -ne 0) { return $rc }

$rc = Invoke-EthicsGate

if ($rc -ne 0) { return $rc }

Invoke-LlmComplianceCheck -Mode 'pre' -Message $UserMessage -WorkItemName $WorkItem | Out-Null

return 0

}

function Invoke-PostPhase {

$syncRc = Invoke-ArtefactSyncGate

if ($syncRc -ne 0) { return $syncRc }

Invoke-LlmComplianceCheck -Mode 'post' -Message $UserMessage -WorkItemName $WorkItem | Out-Null

try {

Invoke-CostPhase -Mode 'cost-append-interaction' | Out-Null

Write-Host 'COST: interaction_cost_events_v1.csv checked/appended for this message.'

} catch {

Write-Host "COST: WARN - could not update interaction_cost_events_v1.csv ($($_.Exception.Message))."

}

if ($script:IsLean) {

Write-Host 'PER-MESSAGE-GATES: Lean mode - phase ''post'' skips CBV, TRIAD-GATE, completeness'

Write-Host '                   sweep and independent-verification by design. See engine_mode_v1.md.'

return 0

}

$cbvRc = Invoke-CbvGate -CbvMode 'check'

Invoke-ArtefactTriadGate | Out-Null

Invoke-CompletenessSweepGate | Out-Null

$ivRc = Invoke-IndependentVerificationGate

if ($ivRc -ne 0) { return $ivRc }

if ($cbvRc -eq 3) { return 3 }

return 0

}

$overall = 0

switch ($Phase) {

'baseline' {

if ($script:IsLean) { Write-Host 'CBV-GATE: SKIPPED. Lean mode does not run CBV baselining.'; $overall = 0 }

else { $overall = Invoke-CbvGate -CbvMode 'baseline' }

}

'pre' { $overall = Invoke-PrePhase }

'post' { $overall = Invoke-PostPhase }

'all' {

$overall = Invoke-PrePhase

if ($overall -eq 0) { Write-Host ''; $overall = Invoke-PostPhase }

else { Write-Host ''; Write-Host 'PER-MESSAGE-GATES: post-phase SKIPPED because the blocking preflight failed.' }

}

{ $_ -in @('cost-append-interaction', 'cost-rebuild', 'cost-migrate', 'cost-probe') } {

$overall = Invoke-CostPhase -Mode $Phase

}

{ $_ -in @('lifecycle-stamp', 'lifecycle-append', 'lifecycle-release') } {

$overall = Invoke-LifecyclePhase -Mode $Phase

}

'metrics' { $overall = Invoke-MetricsPhase }

'code-security' { $overall = Invoke-CodeSecurityPhase }

{ $_ -in @('bundle-snapshot', 'bundle-restore', 'bundle-list') } {

$overall = Invoke-BundlePhase -Mode $Phase

}

'completeness' {

if ([string]::IsNullOrWhiteSpace($WorkItem)) { $overall = Invoke-CompletenessSweepGate }

else { $overall = Invoke-CompletenessSingle -WorkItemName $WorkItem }

}

}

Write-Host ''

if ($overall -eq 0) {

Write-Host "PER-MESSAGE-GATES: phase '$Phase' completed with no blocking condition."

Write-Host '  SCOPE   This is not ethical clearance, not a correctness claim, and not independent'

Write-Host '          verification. Constraints reported UNVERIFIED above remain UNVERIFIED.'

} else {

Write-Host "PER-MESSAGE-GATES: BLOCK. Phase '$Phase' failed with exit $overall."

Write-Host '  ACTION  Print the failing gate message above verbatim. Do not paraphrase it, and do'

Write-Host '          not proceed with planning, editing, testing or generation.'

}

exit $overall

## Example of IntDEx engine file-based structure:
.agent
    agent.md
    skills
.pdm
    AI-native Delivery Experience - IntDEx_v1.md
    ai_delivery_engine
    ai_delivery_engine_manifest_v1.md
    artefact_traceability_v1.md
    chat_messages_log.md
    essential_files_gate.ps1
    functionality_coverage_matrix_v1.md
    governance_v1.md
    hitl_checkpoints_v1.md
    hitl_major_gate.ps1
    intent_prompt_rebuild_log_v1.md
    messages_from_the_engine.md
    release_checklist_v1.md
    response_completion_gate_v1.md
    risk_log_v1.md
    user_stories_engine_created.md
    cost
        cost_manager.ps1
        interaction_cost_events_v1.csv
        interaction_cost_log_v1.md
        prompt_cost_events_v1.csv
        prompt_cost_log_v1.md
constraints
contexts
    domain_context_v1.md
    product_context_v1.md
epics
features
intents
prompts
tests
    prompts
    results
