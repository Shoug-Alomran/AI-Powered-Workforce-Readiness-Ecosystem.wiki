# Technology Stack

Fursah is built as a modern web-based platform that connects students, employers, universities, and administrators through a shared workforce-readiness ecosystem.

The technology stack supports the platform's user interfaces, authentication, data storage, AI-assisted features, deployment, security, and development workflow.

## Frontend

### React

Fursah uses React to build its interactive user interfaces.

React supports the different platform experiences, including:

- Student Portal
- Employer Portal
- University Portal
- Admin Portal
- Interactive dashboards
- Forms and application workflows
- Career roadmaps
- Workforce analytics

### TypeScript

TypeScript is used to provide structured and maintainable application code.

It helps improve:

- Type safety
- Code reliability
- Development efficiency
- Maintainability
- Detection of development errors

### Vite

Vite provides the frontend development and build environment.

It supports:

- Fast local development
- Application builds
- Module handling
- Optimized production deployment

## Backend & Data

### Firebase

Firebase supports backend services used by Fursah.

It is used for areas such as:

- User authentication
- Persistent platform data
- User profiles
- Application information
- Platform records

Authentication also helps separate access between the different Fursah user roles.

## User Roles

Fursah supports multiple types of users:

- Students
- Employers
- Universities
- Administrators

Role-based functionality ensures that each type of user receives the appropriate platform experience and access.

For example:

- Students manage their own career profiles and applications.
- Employers manage opportunities and applicants.
- Universities access curriculum and workforce insights.
- Administrators access verification and governance tools.

## AI Layer

AI-supported functionality is used throughout Fursah to provide workforce-readiness intelligence.

The AI layer supports features such as:

- Skill analysis
- Career-readiness scoring
- Skill-gap identification
- Job matching
- Career recommendations
- Learning recommendations
- Adaptive roadmaps
- Workforce-demand analysis
- Explainable recommendations

AI outputs are designed to support human decisions rather than replace them.

For more information, see [[AI & Matching System]].

## Deployment

### Vercel

Fursah is deployed using Vercel.

Vercel provides:

- Production deployment
- Application hosting
- Build automation
- Custom domain support
- Deployment management

The live Fursah prototype is available at:

https://fursah.org/

## Domain & DNS

### Cloudflare

Cloudflare is used for domain and DNS management.

It supports the connection between the Fursah domain and the deployed application.

## Version Control

### GitHub

GitHub is used for source-code management and project documentation.

It supports:

- Version control
- Repository management
- Development history
- Collaboration
- Project documentation
- GitHub Wiki

This Wiki forms part of Fursah's technical and product documentation.

## Development Environment

### Visual Studio Code

Visual Studio Code is used as the primary development environment.

It provides the workspace for:

- Frontend development
- Application logic
- Debugging
- Git integration
- Project management

## AI-Assisted Development

AI engineering assistants are used during development to improve development speed and support technical problem-solving.

### Codex

Codex can assist with:

- Generating code
- Implementing features
- Explaining code
- Debugging
- Refactoring
- Reviewing implementations
- Investigating technical problems

### Claude Code

Claude Code can also support:

- Code generation
- Implementation
- Debugging
- Refactoring
- Code review
- Technical investigation

AI-generated code is not assumed to be correct automatically.

The development workflow follows:

**Describe the task → Generate or modify code → Review → Run → Test → Debug → Verify**

Human review and testing remain part of the development process.

## Planning & Design

### Excalidraw

Excalidraw is used for:

- Functional planning
- System interaction diagrams
- Architecture planning
- Workflow visualization

### Variant

Variant is used to support UI/UX design and interface exploration.

It helps create and refine the visual direction for Fursah's different portals and dashboards.

## Development Workflow

The overall Fursah development workflow follows:

**Planning**

↓

**UI/UX Design**

↓

**Implementation**

↓

**AI-Assisted Development**

↓

**Code Review**

↓

**Testing & Debugging**

↓

**Version Control**

↓

**Deployment**

↓

**Verification**

## Technology Overview

| Area | Technology |
| --- | --- |
| Frontend | React |
| Language | TypeScript |
| Build Tool | Vite |
| Authentication | Firebase |
| Data Storage | Firebase |
| Hosting & Deployment | Vercel |
| Domain & DNS | Cloudflare |
| Version Control | GitHub |
| Development Environment | Visual Studio Code |
| AI Development | Codex & Claude Code |
| Planning | Excalidraw |
| UI/UX Design | Variant |

## Architecture Principles

The technology stack was selected to support:

- Modular development
- Multiple user roles
- Responsive web interfaces
- Persistent data
- Secure authentication
- AI-supported functionality
- Explainable recommendations
- Scalable deployment
- Maintainable source code
- Continuous development and testing

## Related Documentation

- [[System Architecture]]
- [[AI & Matching System]]
- [[Privacy & Security]]
- [[Responsible AI & Governance]]
- [[Prototype & Deployment]]