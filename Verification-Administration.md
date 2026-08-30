# Verification Administration

Verification Administration defines how Fursah reviews and validates information that should not automatically be trusted simply because it was submitted by a user.

Verification is used to protect the reliability of employer, student, and evidence-related information before it is used in restricted or consequential platform processes.

---

## Purpose

The verification process is designed to:

- Reduce fraudulent or misleading information.
- Protect students from unverified employers.
- Improve the reliability of evidence used by the platform.
- Create an auditable review process.
- Ensure that AI-generated interpretations do not become trusted facts automatically.
- Maintain human oversight over important verification decisions.

---

# Employer Verification

Employer accounts may require verification before they can access restricted recruitment functionality.

An employer profile may contain information such as:

- Company name.
- Industry.
- Company description.
- Location.
- Website.
- Organization details.

Verification allows an administrator to confirm that the organization is sufficiently credible before enabling sensitive recruitment capabilities.

---

## Employer Verification Status

An employer may have a verification status such as:

### Pending

The employer has not yet completed administrative verification.

Restricted functionality may remain unavailable while the review is pending.

### Verified

The organization has successfully completed the required verification process.

Verified employers may access the recruitment capabilities permitted by their account and role.

### Rejected

The submitted information could not be verified or did not satisfy the platform's requirements.

The organization may need to provide corrected or additional information before another review.

---

## Verification Review

An administrator may review information including:

- Organization name.
- Website.
- Industry.
- Organization profile.
- Submitted supporting information.
- Previous verification status.
- Review notes.
- Reviewer identity.
- Decision timestamp.

The administrator records the final verification decision.

---

# Evidence Verification

Evidence verification is separate from employer verification.

Students may submit evidence demonstrating capabilities such as:

- Certifications.
- Projects.
- Professional experience.
- Skills.
- Academic or practical achievements.

Artificial intelligence may assist in reading submitted evidence and extracting structured information.

However:

> AI extraction is not verification.

AI may propose what a document appears to demonstrate, but the proposal remains advisory until the appropriate human review has occurred.

---

## Evidence Verification Flow

The general evidence process is:

**Evidence submitted → AI-assisted extraction → Human review → Approval or rejection → Trusted evidence**

Only evidence that satisfies the platform's verification rules may contribute to trusted consequential calculations.

---

## Evidence Review Information

An authorized reviewer may inspect:

- Evidence type.
- Uploaded document.
- Evidence owner.
- Associated context.
- Extracted skills.
- Supporting text.
- AI analysis.
- AI analysis status.
- Review status.
- Review notes.
- Previous decisions.
- Reviewer.
- Review timestamp.

---

## Approved Evidence

Approved evidence may contribute to platform functions such as:

- Career readiness assessment.
- Skill-gap analysis.
- Candidate-job matching.
- Skills Passport information.
- Evidence-backed recommendations.

Approval indicates that the evidence passed the appropriate review process.

It does not mean that Fursah guarantees every statement contained in the original document.

---

## Pending Evidence

Pending evidence remains visible where appropriate but should not automatically be treated as trusted evidence for consequential scoring.

This distinction prevents unreviewed information from affecting important results.

---

## Rejected Evidence

Rejected evidence does not contribute to trusted readiness or matching calculations.

The rejection record may include:

- Reason for rejection.
- Reviewer.
- Review notes.
- Timestamp.

Maintaining this history supports transparency and auditability.

---

# Human Review

Verification decisions remain under human control.

Artificial intelligence may assist reviewers by organizing or interpreting information, but AI does not independently approve:

- Employer accounts.
- Student evidence.
- Certifications.
- Projects.
- Experience claims.

The authorized reviewer makes the verification decision.

---

# Audit Trail

Verification activity should remain auditable.

Relevant records may include:

- Original submission.
- Review status.
- Previous status.
- Reviewer.
- Decision.
- Review notes.
- Timestamp.
- Related rules or system version where applicable.

This allows important verification decisions to be reconstructed later.

---

# Appeals and Reconsideration

Where supported, users may challenge or request reconsideration of a verification decision.

An appeal should allow an authorized reviewer to examine:

- The original submission.
- The original verification decision.
- Supporting evidence.
- Review notes.
- New information provided by the user.

The reconsideration process should not silently overwrite the original history.

The original decision and subsequent review should remain auditable.

---

# Access Control

Verification functionality is restricted to authorized administrative users.

Students and employers should not be able to:

- Approve their own verification.
- Modify administrative verification decisions.
- Impersonate reviewers.
- Access unrelated private verification records.

---

# Security and Privacy

Verification records can contain sensitive organizational or personal information.

Reviewers should only access information necessary for legitimate verification purposes.

Verification information should not be:

- Publicly exposed without purpose.
- Shared with unrelated users.
- Exported unnecessarily.
- Used for unrelated decision-making.

---

# Relationship to Readiness and Matching

Verification establishes the trust level of information.

The relationship is:

**Submitted information → Verification → Trusted evidence → Deterministic scoring**

Verification itself does not calculate readiness or matching scores.

Fursah's readiness and matching engine uses deterministic, version-controlled rules after the relevant evidence has satisfied the required trust conditions.

---

# Key Principle

> Information is not considered trustworthy merely because it was submitted or interpreted by AI.

Fursah separates submission, AI-assisted interpretation, human verification, and consequential scoring so that each stage can be inspected and governed independently.