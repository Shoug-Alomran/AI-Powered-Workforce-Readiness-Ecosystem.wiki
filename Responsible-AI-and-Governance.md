# Responsible AI and Governance

Responsible AI is treated as a system requirement within Fursah rather than an optional policy statement.

The platform combines technical controls, deterministic scoring, human oversight, auditability, privacy safeguards, appeals, and monitoring to reduce the risks associated with AI-assisted workforce systems.

---

## Governance Principles

Fursah is designed around the following principles:

- Human oversight.
- Explainability.
- Auditability.
- Data minimization.
- Purpose limitation.
- Evidence verification.
- Contestability.
- Rule transparency.
- Proxy-risk review.
- Continuous monitoring.

---

## Separation of AI and Consequential Decisions

Generative AI is not used to independently determine:

- Career readiness scores.
- Candidate rankings.
- Candidate-job match scores.
- Evidence approval.
- Hiring decisions.

Consequential calculations use deterministic, version-controlled rules.

Generative AI is limited to appropriate supporting tasks such as:

- Document interpretation.
- Structured evidence extraction.
- Grounded explanations.

---

## Human Oversight

Important processes retain human involvement.

Examples include:

- Evidence verification.
- Employer hiring decisions.
- Governance review.
- Appeals.
- Overrides.
- Curriculum decisions.

Where a human overrides a recommendation, the platform can preserve information about the decision for accountability.

---

## Explainability

Important outputs should be understandable.

Fursah aims to explain:

- Why a readiness score was produced.
- Which evidence contributed.
- Which requirements are satisfied.
- Which requirements remain missing.
- Why a candidate matches an opportunity.
- Which rules were applied.

The purpose of explainability is to allow users and reviewers to inspect an outcome rather than simply receiving a number.

---

## Version Control

Consequential scoring rules are versioned.

This allows Fursah to preserve which rules were used when a decision was produced.

Versioning supports:

- Reproducibility.
- Auditing.
- Appeals.
- Change management.
- Governance review.

---

## Appeals and Contestability

Users should be able to challenge important outcomes.

Fursah includes mechanisms for appeals related to areas such as:

- Readiness.
- Matching.
- Evidence.
- Data decisions.

An appeal creates a formal path for human review.

---

## Monitoring

Governance does not end when a rule is deployed.

Fursah supports monitoring of important system behavior.

Monitoring can result in:

- Continued operation.
- Investigation.
- Corrective action.
- Rule revision.
- Human intervention.
- Pausing a process.

---

## Proxy-Risk Review

Fursah deliberately minimizes collection of protected demographic attributes.

This reduces unnecessary collection of sensitive information, but it also creates a governance limitation.

Without protected attributes, Fursah cannot independently calculate demographic disparate impact across characteristics it does not possess.

The platform therefore focuses on:

- Rule-level review.
- Proxy-risk assessment.
- Transparent weighting.
- Human oversight.
- Monitoring of consequential rules.

Where demographic fairness evaluation is legally and ethically appropriate, it would require separately governed data and a lawful basis for that analysis.

---

## Small-Cohort Protection

Aggregated university analytics can create privacy risks when a group is very small.

Fursah therefore suppresses reporting groups below the configured minimum cohort size.

The current governance design uses a minimum cohort threshold of five students.

Suppression is applied to reporting groups rather than only checking the total cohort.

Secondary suppression may also be required where publishing the remaining groups would allow a hidden value to be reconstructed through subtraction.

---

## Blind Review

Employer opportunities may support blind-review controls that withhold identifying information during screening.

The purpose is to reduce unnecessary identity information at the stage where employers should be evaluating job-relevant evidence.

---

## Governance Framework

Fursah's governance approach is designed with reference to relevant frameworks and principles including:

- Saudi Data & AI Authority AI ethics and adoption principles.
- Personal Data Protection Law requirements.
- Applicable National Cybersecurity Authority controls.
- ISO/IEC 42001 AI management principles.

These references inform the governance design.

They should not be interpreted as a claim that the prototype has received formal regulatory approval or ISO certification.

---

## Known Limitations

Fursah is currently a prototype.

Important limitations include:

- Prototype infrastructure is not currently pinned to a Saudi hosting region.
- No independent accessibility certification has been completed.
- Direct demographic fairness measurement is limited because protected attributes are intentionally not collected.
- Some demonstration information is synthetic rather than measured operational data.
- Production deployment would require additional legal, security, privacy, accessibility, and infrastructure review.

---

## Core Principle

> Fursah treats AI governance as an operational control system involving rules, people, evidence, monitoring, and accountability rather than relying only on ethical statements.