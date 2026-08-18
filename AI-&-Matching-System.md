# AI & Matching System

Fursah uses AI-supported analysis to connect student skills, career goals, employer requirements, and learning opportunities.

The system is designed around explainable matching. Instead of simply telling a student whether they are a good or bad match, Fursah shows what contributed to the result and what the student can improve.

## Purpose

The AI and matching system supports:

- Career readiness scoring
- Skill-gap analysis
- Student-to-job matching
- Career-track matching
- Learning recommendations
- Certification recommendations
- Personalized student roadmaps
- Workforce-demand analysis

AI-generated recommendations support users rather than replacing human decisions.

## Inputs

Fursah can use relevant information such as:

- Student skills and skill levels
- Verified certifications
- Academic information
- Experience
- Portfolio projects
- Career interests
- Job requirements
- Required skills
- Minimum experience
- Career-track requirements
- University courses and certifications

Only information relevant to the specific analysis should be used.

## Skill Extraction and Standardization

Information from student profiles, job descriptions, and other approved sources is converted into structured skills.

For example, different descriptions referring to the same skill should be mapped consistently so that they can be compared.

This allows Fursah to compare:

**Student capabilities → Career requirements → Employer demand → Learning opportunities**

## Career Readiness

A student's readiness score estimates how closely their current profile aligns with the requirements of a selected career track.

The calculation considers factors such as:

- Required skills
- Current skill levels
- Skill importance
- Relevant experience
- Relevant certifications

The score is intended to show progress and identify development areas rather than act as a hiring decision.

## Job Matching

Fursah compares a student's profile with the requirements of an available opportunity.

Instead of displaying only a match percentage, the system explains the result.

A match can show:

- Overall match score
- Skills already matched
- Missing skills
- Experience alignment
- Relevant certifications
- Gaps that could improve the match

This makes the result actionable for the student.

## Gap Analysis

When Fursah identifies a difference between a student's current capabilities and a target role, it creates a skill-gap analysis.

For example:

**Target role:** Junior Software Engineer

**Required skills:** JavaScript, Python, Git, SQL

**Student skills:** JavaScript, Git, SQL

**Identified gap:** Python

The system can then search for an appropriate learning opportunity that addresses the missing skill.

## Recommendations

Recommendations can include:

- University courses
- Certifications
- Skill-development activities
- Practical experience
- Portfolio projects

Recommendations should be connected to an identified readiness or career gap.

The system should be able to explain why an item was recommended.

## Adaptive Roadmap

Gap analysis also feeds the student's living roadmap.

The roadmap converts identified gaps into milestones that can be completed over time.

If a student marks an action as difficult, skipped, or completed, Fursah can adjust future recommendations while keeping the same career objective.

This creates the cycle:

**Career goal → Readiness analysis → Skill gaps → Recommendations → Actions → Updated profile → Updated readiness**

## Explainability

Explainability is a core requirement of the matching system.

Users should be able to understand:

- What information was considered
- Which skills matched
- Which skills are missing
- Why a recommendation appeared
- How the match score was calculated
- What actions could improve readiness

Fursah should avoid unexplained black-box outcomes.

## Human Decision-Making

Fursah provides recommendations and decision support.

It does not replace the people responsible for high-impact decisions.

For example:

- Employers make final hiring decisions.
- Students decide whether to follow recommendations.
- Universities decide whether to change curricula.
- Administrators make verification and governance decisions.

A match score should therefore be treated as supporting evidence rather than an automatic acceptance or rejection decision.

## Continuous Feedback Loop

The matching system connects the major parts of the Fursah ecosystem.

**Employers publish requirements**

↓

**Fursah identifies workforce-demand signals**

↓

**Student skills are compared with those requirements**

↓

**Skill gaps are identified**

↓

**Learning and development actions are recommended**

↓

**Students build new capabilities**

↓

**Readiness and matching are recalculated**

This creates a continuous connection between education, skills development, and employment.