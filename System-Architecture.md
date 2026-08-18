# System Architecture

Fursah is structured as a multi-user workforce-readiness platform connecting students, employers, universities, administrators, and AI-supported services.

The architecture separates data collection, processing, AI analysis, human decision-making, analytics, and user-facing interfaces so that each part of the system has a clear responsibility.

## Architecture Overview

At a high level, Fursah follows this flow:

**Data Sources**

↓

**Connectivity & Integration**

↓

**Pre-processing**

↓

**AI Models & Analysis**

↓

**Human Oversight**

↓

**Data & Analytics**

↓

**User Interfaces**

This architecture is aligned with the machine-learning pipeline used in Fursah's AI Readiness Hackathon submission.

## 1. Sources (SRC)

The Sources layer contains the information required by Fursah's workforce-readiness features.

Sources can include:

- Student profiles
- Academic information
- Skills
- Certifications
- Experience
- Portfolio projects
- Career interests
- Employer job descriptions
- Job requirements
- University courses and certifications
- Application and employment outcomes

The type of information used depends on the feature being performed.

## 2. Connectivity (C)

The Connectivity layer moves information between Fursah's different components and user portals.

It supports communication between:

- Student Portal
- Employer Portal
- University Portal
- Admin Portal
- Platform database
- AI-supported services

As the platform develops, this layer can also support approved integrations with external university or employer systems.

Connections should use authenticated and secure interfaces.

## 3. Pre-processing (PP)

Before information is used for AI analysis, it is prepared for the relevant task.

Pre-processing can include:

- Cleaning information
- Standardizing skill names
- Identifying relevant skills
- Identifying certifications
- Identifying experience
- Identifying portfolio evidence
- Removing unnecessary personal information
- Preparing structured information for matching and analysis

The objective is to provide the AI layer with consistent and relevant information.

## 4. Models (M)

The Models layer provides Fursah's AI-supported capabilities.

These include:

- Skill extraction
- Career-readiness scoring
- Skill-gap analysis
- Candidate-job matching
- Career recommendations
- Learning recommendations
- Roadmap recommendations
- Workforce-demand analysis
- Explainable recommendation generation

The models provide decision support rather than making final high-impact decisions.

## 5. People (P)

Human involvement is a core part of Fursah's architecture.

Different users remain responsible for different decisions.

### Students

Students decide which careers, opportunities, and recommendations to pursue.

### Employers

Employers review candidates and make final recruitment decisions.

### Universities

University representatives decide whether workforce insights should result in curriculum changes.

### Administrators

Administrators oversee verification, governance, configuration, and sensitive platform actions.

This creates a human-in-the-loop architecture around AI-supported features.

## 6. Data & Analytics Platform (D)

The Data & Analytics layer combines appropriate information to produce platform and workforce insights.

It supports:

- Workforce-demand analysis
- Skill-demand trends
- Aggregated student readiness
- Curriculum alignment
- Employment outcomes
- Platform monitoring
- Governance metrics

Individual information should only be used where required.

University and workforce-intelligence views should primarily use aggregated information where individual identity is unnecessary.

## 7. Interfaces (SINK)

The Interfaces layer delivers information to Fursah users.

Fursah currently provides four primary interfaces:

### Student Interface

Provides:

- Dashboard
- Jobs
- Applications
- Career interests
- Skills Passport
- Living Roadmap

### Employer Interface

Provides:

- Employer dashboard
- Job management
- Job creation
- Candidate and application review
- Company management

### University Interface

Provides:

- University dashboard
- Courses and certifications
- Job-demand intelligence
- Curriculum Action Plan

### Administration Interface

Provides:

- Verification administration
- Career-track configuration
- AI Governance
- Workforce Intelligence
- Platform oversight

## End-to-End Example

A simplified job-matching request demonstrates how the architecture works.

### Step 1 — Source

A student has skills, certifications, experience, and project evidence in their profile.

An employer publishes a job with required skills and experience.

### Step 2 — Connectivity

The relevant student and job information is provided to the matching process.

### Step 3 — Pre-processing

The information is cleaned and standardized so that comparable skills and requirements can be identified.

### Step 4 — Model

The matching system compares the available student evidence with the job requirements.

### Step 5 — Explanation

Fursah produces a result containing information such as:

- Match score
- Matching skills
- Missing skills
- Experience alignment
- Recommended improvements

### Step 6 — Human Decision

The student decides whether to apply.

If they apply, the employer reviews the candidate and makes the recruitment decision.

### Step 7 — Analytics

Appropriate aggregated outcomes can contribute to workforce-demand and education-alignment insights.

## Architecture and the Feedback Loop

The architecture supports Fursah's central feedback loop:

**Student Evidence**

↓

**AI Readiness Analysis**

↓

**Job Matching**

↓

**Employer Decisions**

↓

**Aggregated Workforce Demand**

↓

**University Insights**

↓

**Curriculum Actions**

↓

**Student Development**

↓

**Updated Student Evidence**

The cycle can then repeat as students, employers, and universities interact with the platform.

## Governance Layer

Responsible AI and governance apply across the architecture rather than existing as a separate final step.

Governance controls include:

- Human oversight
- Explainability
- Role-based access
- Verification
- Privacy controls
- Scenario testing
- Audit records
- Fairness monitoring
- Model and rule review

This allows Fursah to monitor both the technical operation of AI and how its outputs are used by people.

## Architecture Principles

Fursah's architecture is based on several principles:

- Explainable AI
- Human-controlled decisions
- Skills-based analysis
- Privacy by design
- Role-based access
- Separation of responsibilities
- Aggregated workforce intelligence
- Continuous monitoring
- Education-employment feedback

## Related Documentation

- [[System Overview]]
- [[AI & Matching System]]
- [[Workforce Intelligence]]
- [[Responsible AI & Governance]]
- [[Privacy & Security]]
- [[Technology Stack]]