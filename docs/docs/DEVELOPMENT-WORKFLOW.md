BlaqBooks — Development Workflow

1. Purpose

This document defines the workflow for planning, tracking, reviewing and delivering BlaqBooks development work.

GitHub is the central project management and documentation environment, while Base44 is the primary application development environment.

2. Project Management Structure

BlaqBooks uses:

- GitHub Repository: Source code and project documentation.
- GitHub Issues: Development tasks, bugs, improvements and technical requirements.
- GitHub Projects: Central development board and progress tracking.
- GitHub Milestones: Grouping work into development phases.
- GitHub Labels: Categorising issues by priority and type.

3. Development Milestones

The project is organised into four milestones:

Milestone 1 — Launch Readiness
Focus:
- Local and international card payment compatibility.
- Independent backups and disaster recovery.
- Secure database and ebook asset protection.

Milestone 2 — Core Platform Development
Focus:
- Role-based access for Readers, Creators and Publishers.
- Reader self-service account deletion.
- Creator earnings and sales analytics.

Milestone 3 — Customer Support & Communication
Focus:
- Customer support ticket status tracking.
- Administrator ticket assignment.
- Support ticket file attachments.
- Subscription expiry reminders.
- Marketing email unsubscribe management.
- Marketing email consent during registration.

Milestone 4 — Marketplace Growth & Reader Experience
Focus:
- Five-chapter free ebook previews.
- Advanced creator performance analytics.

4. GitHub Project Board

The development board uses the following workflow statuses:

| Status | Meaning |
|---|---|
| Backlog | Identified work not yet prepared for execution. |
| Ready | Work prepared and awaiting implementation. |
| In Progress | Work currently being implemented. |
| In Review | Completed work awaiting review or verification. |
| Done | Work completed and accepted. |

5. Project Views

The GitHub Project includes dedicated views:

Priority Overview
Organises issues by their priority and type labels.

Milestone Tracker
Displays development progress grouped by milestone.

My Work
Displays tasks assigned to the responsible project owner.

6. Issue Management Standards

Every development issue should contain:

- A clear and descriptive title.
- A problem statement or feature description.
- The intended outcome.
- Acceptance criteria.
- Relevant priority and type labels.
- An appropriate milestone.
- An assignee.
- Dependencies where applicable.

Issues should be updated when requirements change or implementation reveals additional work.

7. Priorities and Labels

Priority Labels

- Critical: Urgent work affecting essential functionality, payments, security, data protection or launch readiness.
- High: Important work that significantly improves platform functionality or operational readiness.
- Medium: Planned improvements that provide value without immediately affecting essential operations.

Issue Type Labels

- Feature: New functionality or enhancement.
- Bug: Unexpected behaviour requiring correction.
- Infrastructure: Hosting, databases, backups, integrations and reliability.
- Security: Authentication, permissions, privacy and data protection.

8. Dependencies

Issues with dependencies must be linked using GitHub issue relationships.

Where one task cannot reasonably proceed until another is completed, the dependent issue should be marked as blocked by the prerequisite issue.

Dependencies must be considered when prioritising and scheduling implementation.

9. Development Process

The standard development process is:

1. Identify a requirement or problem.
2. Create or update the relevant GitHub Issue.
3. Assign priority, type and milestone.
4. Confirm dependencies.
5. Move the issue to Ready.
6. Begin implementation and move it to In Progress.
7. Test the completed change.
8. Move it to In Review.
9. Address review findings.
10. Move the issue to Done when acceptance criteria are satisfied.

10. Testing and Quality Assurance

Before a development issue is marked Done, the relevant functionality should be tested.

Testing should consider:

- Expected functionality.
- User permissions.
- Payment and subscription behaviour where applicable.
- Security and access restrictions.
- Error handling.
- Mobile and desktop usability.
- Regression risks affecting existing features.

Testing evidence or relevant notes should be recorded in the issue.

11. Release Management

Releases should be organised around completed and verified development work.

Each release should document:

- Changes introduced.
- Issues completed.
- Known limitations.
- Testing performed.
- Outstanding defects.
- Rollback or recovery considerations where appropriate.

12. Project Ownership

The project is currently managed by a single project owner.

All issues are assigned to the project owner for coordination, planning and tracking.

Additional contributors may be assigned responsibilities as the project grows.

13. Workflow Maintenance

This workflow should be updated when project management processes, development responsibilities or release practices change.

GitHub Issues and GitHub Projects remain the primary sources of truth for development progress.

---

Document: Development Workflow  
Project: BlaqBooks  
Website: https://blaqbooks.net
