# Privacy and Security

Fursah handles information related to students, employers, universities, evidence, applications, and workforce analytics.

Privacy and security controls are therefore fundamental to the platform architecture.

---

## Data Minimization

Fursah aims to collect information required for workforce-readiness functionality while avoiding unnecessary personal information.

The platform deliberately does not use protected attributes such as gender, nationality, or age as readiness or matching inputs.

GPA is also excluded from consequential scoring.

---

## Role-Based Access

Access to information depends on the authenticated user's role.

The primary roles are:

- Student.
- Employer.
- University.
- Administrator.

Each role receives access appropriate to its purpose.

---

## Student Privacy

Students should primarily access their own information, including:

- Profile.
- Evidence.
- Readiness.
- Skills.
- Roadmap.
- Applications.
- Offers.
- Job matches.

One student should not be able to retrieve another student's private profile or evidence.

---

## Employer Privacy

Employers can access information associated with their own recruitment activity.

This may include:

- Jobs they control.
- Applicants to those jobs.
- Relevant candidate evidence available through the recruitment process.
- Hiring decisions.

An employer should not receive unrestricted access to unrelated student records.

---

## University Privacy

University intelligence is designed around aggregated information.

Universities may analyze areas such as:

- Cohort readiness.
- Skill gaps.
- Certification gaps.
- Workforce demand.
- Curriculum alignment.

Individual student identities should not be exposed unnecessarily through aggregated analytics.

---

## Cohort Suppression

Small groups create re-identification risks.

Fursah suppresses reporting groups below the configured minimum cohort threshold.

The current minimum is:

**5 students**

Suppression applies across reporting dimensions such as:

- Readiness bands.
- Career tracks.
- Skill gaps.
- Certification gaps.

Secondary suppression may also be applied where necessary to prevent reconstruction of a hidden value.

---

## Evidence Storage

Evidence documents may contain private or sensitive information.

Evidence should therefore:

- Be stored in controlled private storage.
- Be accessed through authorized application flows.
- Not be exposed through unrestricted public URLs.
- Be associated with an authorized owner and context.
- Remain subject to review and access controls.

---

## Authentication and Sessions

Fursah uses authenticated sessions to identify users and enforce role-specific access.

Session integrity is protected so that possession of a user identifier alone should not be sufficient to impersonate that user.

The demonstration login system is restricted to prepared demo accounts and should not be interpreted as the production authentication model.

---

## Secrets

Sensitive configuration values must not be committed to the repository.

Examples include:

- Database credentials.
- Storage credentials.
- API secrets.
- Worker authentication secrets.
- Access tokens.
- Session secrets.

Secrets should be stored using appropriate environment-variable and deployment-secret mechanisms.

If a secret is accidentally exposed, it should be considered compromised and rotated.

---

## AI Privacy

The Fursah assistant receives role-scoped context.

It should receive only information required to answer the authenticated user's request.

The assistant should not be provided unrestricted access to the entire database.

Role boundaries are particularly important for:

- Student-to-student isolation.
- Employer applicant access.
- University aggregate access.

---

## Auditability

Important actions can be recorded for governance and security review.

Audit information can support investigation of:

- Consequential decisions.
- Evidence review.
- Human overrides.
- Governance actions.
- Rule versions.

Audit records should themselves be protected from unauthorized modification.

---

## Data Rights

The platform supports privacy-related requests including:

- Access.
- Correction.
- Portability.
- Deletion.

These mechanisms support user control and future alignment with applicable privacy requirements.

---

## Infrastructure

The prototype currently uses cloud infrastructure for:

- Application hosting.
- Database services.
- Private evidence storage.
- AI inference.

Prototype infrastructure is not currently guaranteed to be hosted exclusively within Saudi Arabia.

A production deployment would require a formal assessment of:

- Data residency.
- Cross-border transfers.
- Processor relationships.
- Encryption.
- Retention.
- Backups.
- Incident response.
- Regulatory requirements.

---

## Vulnerability Reporting

Security vulnerabilities should be reported privately rather than disclosed through a public issue before remediation is possible.

Reports should include:

- Description.
- Affected component.
- Reproduction steps.
- Potential impact.
- Supporting evidence where appropriate.

Do not include real credentials, API keys, personal data, or other secrets in vulnerability reports.

---

## Prototype Status

Fursah is a hackathon prototype.

The security controls described in this Wiki represent the current architecture and intended governance direction.

They do not constitute a claim of:

- Formal security certification.
- Regulatory approval.
- Penetration-test certification.
- Production security accreditation.

Additional security testing and infrastructure hardening would be required before production deployment.