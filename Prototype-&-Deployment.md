# Prototype & Deployment

Fursah has been developed as a functional web prototype demonstrating the complete workforce-readiness ecosystem across student, employer, university, and administrator experiences.

The prototype demonstrates how the different parts of Fursah connect rather than presenting each user portal as an isolated system.

## Live Prototype

The current Fursah prototype is available at:

https://fursah.org/

The prototype can be used to explore the platform from the perspectives of:

- Students
- Employers
- Universities
- Administrators

## Prototype Scope

The prototype demonstrates the core Fursah concept:

**Student development → Career readiness → Job matching → Employer demand → Workforce intelligence → University improvement**

The objective is to demonstrate both the user experience and the interaction between education and employment data.

## Student Experience

The Student Portal demonstrates:

- Student dashboard
- AI Skills Passport
- Career interests
- Job discovery
- Explainable job matching
- Application tracking
- Skill-gap identification
- Career-readiness information
- Personalized roadmap
- Learning and certification recommendations

The student experience demonstrates how Fursah moves beyond simply showing available jobs by helping students understand how prepared they are and what they can do next.

## Employer Experience

The Employer Portal demonstrates:

- Employer dashboard
- Organization information
- Job creation
- Structured skill requirements
- Candidate applications
- Candidate-role matching
- Recruitment activity

Employer requirements also contribute to the workforce-demand signals used elsewhere in Fursah.

## University Experience

The University Portal demonstrates:

- University dashboard
- Courses and certifications
- Job-demand analysis
- Skill-demand information
- Curriculum gaps
- Curriculum Action Plan

The university experience demonstrates how aggregated employer demand can be translated into information that supports curriculum planning.

## Administration Experience

The Admin Portal demonstrates:

- Employer verification
- Certificate verification
- User administration
- Career-track management
- Skill-weight configuration
- AI Governance
- Scenario testing
- Human review
- Workforce Intelligence

The administration experience provides oversight of both platform operations and AI-supported functionality.

## AI Governance Demonstration

The prototype includes a dedicated AI Governance experience.

It demonstrates concepts including:

- Human oversight
- AI scenario testing
- Decision review
- Pipeline monitoring
- Explainability
- Auditability
- Responsible AI controls

This is particularly important because Fursah applies AI to education, career readiness, and recruitment, where recommendations can have significant effects on users.

## Workforce Intelligence Demonstration

The Workforce Intelligence experience demonstrates how Fursah can combine platform activity into aggregated insights.

Examples include:

- Workforce-readiness trends
- Skill demand
- Employer demand
- Education-to-employment outcomes
- Curriculum alignment
- Career-track demand

Individual student information should not be exposed through these aggregated workforce views.

## Deployment Architecture

The prototype follows a web-based deployment structure:

**User**

↓

**Fursah Web Application**

↓

**Authentication & Application Services**

↓

**Persistent Platform Data**

↓

**AI-Supported Analysis**

↓

**Role-Specific Interfaces**

The application is deployed through Vercel and connected to the Fursah domain.

## Production Deployment

Fursah uses:

- **Vercel** for application hosting and deployment
- **Cloudflare** for domain and DNS management
- **Firebase** for authentication and persistent application data
- **GitHub** for version control and project documentation

The production domain is:

**fursah.org**

## Development and Deployment Flow

The development process follows:

**Plan**

↓

**Design**

↓

**Implement**

↓

**Review**

↓

**Test**

↓

**Debug**

↓

**Verify**

↓

**Deploy**

↓

**Evaluate**

AI-assisted development tools can support implementation and debugging, but generated code is reviewed and tested before being treated as complete.

## Current Prototype vs. Future Development

The current version of Fursah is a hackathon prototype intended to demonstrate the platform's architecture, workflows, AI-readiness concept, and potential value.

A full production implementation would require additional work in areas such as:

- Production-scale AI model development and validation
- External system integrations
- Expanded security testing
- Performance and scalability testing
- Formal accessibility testing
- Expanded Arabic localization
- Production monitoring
- Legal and regulatory review
- Institutional integration
- Large-scale user testing

These areas represent future implementation requirements rather than capabilities that should be assumed from the current prototype.

## Future Integrations

The architecture can support future approved integrations with systems such as:

- University student information systems
- Employer recruitment systems
- Learning platforms
- Certification providers
- Career services
- Workforce-data systems

Any integration involving personal information would need to follow Fursah's privacy, security, and governance requirements.

## Prototype Objective

The prototype is designed to demonstrate that workforce readiness can operate as a connected system rather than a collection of separate services.

Fursah connects:

**What students can demonstrate**

with

**What employers currently need**

and

**What universities can improve**

The result is a continuous AI-supported feedback loop between education and employment.

## Related Documentation

- [[Home]]
- [[System Overview]]
- [[Student Portal]]
- [[Employer Portal]]
- [[University Portal]]
- [[Admin Portal]]
- [[AI & Matching System]]
- [[Workforce Intelligence]]
- [[Responsible AI & Governance]]
- [[Privacy & Security]]
- [[System Architecture]]
- [[Technology Stack]]