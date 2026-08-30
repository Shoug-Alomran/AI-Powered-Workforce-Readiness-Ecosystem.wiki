# AI and Matching System

Fursah separates artificial intelligence from consequential scoring.

This separation is one of the most important architectural and governance decisions in the platform.

Fursah contains two distinct intelligence layers:

1. Deterministic intelligence for consequential calculations.
2. Generative AI for document interpretation and grounded explanations.

---

## Deterministic Intelligence

Readiness and matching scores are calculated using deterministic, version-controlled rules.

A generative AI model does not decide a student's readiness score or candidate-job match score.

The deterministic layer handles areas such as:

- Career readiness scoring.
- Skill-gap analysis.
- Candidate-job matching.
- Requirement satisfaction.
- Readiness projections.

Because the calculations are rule-based, important results can be reconstructed and inspected.

---

## Career Readiness

Career readiness evaluates verified evidence against the requirements associated with a student's target career.

The calculation considers defined components such as:

- Technical skills.
- Certifications.
- Relevant experience.
- Soft skills.
- Projects.

The platform uses published weighting rules rather than asking a language model to estimate whether a student is "ready."

Readiness represents the evidence currently available to the platform. It should not be interpreted as a permanent judgement of a person's ability or potential.

---

## Candidate-Job Matching

Fursah compares a candidate's verified capabilities against the requirements defined for an opportunity.

Matching may consider:

- Required skills.
- Preferred skills.
- Required certifications.
- Relevant experience.

The calculation produces an explainable match result based on the requirements that are satisfied or missing.

When a matching component does not apply to a particular job, the applicable weighting can be normalized rather than penalizing a candidate for a requirement that does not exist.

---

## Evidence Trust

Not all submitted information automatically contributes to consequential scoring.

Evidence may be:

- Self-reported.
- Pending review.
- Approved.
- Rejected.

Evidence requiring verification contributes to trusted scoring only after the appropriate human approval.

Rejected evidence does not contribute to readiness or matching.

This creates a clear trust boundary:

**Submission → AI-assisted extraction → Human review → Approved evidence → Scoring**

---

## Generative AI

Generative AI is used on the explanatory side of the system.

It can assist with:

### Document Analysis

AI can analyze submitted evidence and propose structured information such as:

- Skills demonstrated.
- Supporting text.
- Evidence context.
- Confidence information.

The AI proposal remains advisory until verified where human verification is required.

### Grounded Assistant

Fursah also provides a role-aware assistant.

The assistant receives controlled platform context and helps users understand information already available to them.

It may explain:

- Readiness results.
- Skill gaps.
- Roadmap actions.
- Job matches.
- Workforce information.
- Applicant information available to an employer.
- Aggregated university insights.

The assistant does not calculate or modify consequential scores.

---

## Role-Based Grounding

Assistant context is restricted according to the authenticated user's role.

### Student

A student can receive information related to their own:

- Profile.
- Readiness.
- Skill gaps.
- Roadmap.
- Job matches.
- Applications.
- Offers.
- Relevant workforce demand.

A student should not receive another student's private information.

### Employer

An employer can receive information related to:

- Their own jobs.
- Their own applicant pipeline.
- Applicants to opportunities they control.

An employer should not receive private information about unrelated students.

### University

A university receives aggregated workforce and cohort information.

Individual student identities should not be exposed through university analytics or assistant context.

---

## Why Fursah Does Not Use an LLM for Scoring

Language models are useful for interpreting language and explaining information.

They are not appropriate as the sole authority for decisions affecting access to employment opportunities.

Using deterministic rules for consequential calculations provides:

- Reconstructibility.
- Version control.
- Consistency.
- Inspectable weighting.
- Clearer appeals.
- Reduced dependence on historical hiring patterns.

---

## Human Decisions

Fursah provides decision support.

It does not remove human responsibility.

Employers remain responsible for hiring decisions.

Reviewers remain responsible for evidence verification.

Administrators remain responsible for governance decisions.

Universities remain responsible for curriculum decisions.

---

## Core Principle

> AI may help interpret and explain evidence, but consequential readiness and matching results remain governed by deterministic rules and human oversight.