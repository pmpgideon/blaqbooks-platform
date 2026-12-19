BlaqBooks — System Architecture

 1. Overview

BlaqBooks is a digital publishing and ebook marketplace developed using Base44.

The platform connects readers, independent authors, creators, publishers and administrators through a central digital publishing environment.

This document describes the known platform components, integrations, security requirements and planned infrastructure improvements.

2. Application Environment

Primary development platform: Base44

Production website: https://blaqbooks.net

Source code and project management: GitHub

Base44 provides the application development environment. GitHub is used for source code management, issue tracking, project planning and technical documentation.

3. User Groups and Access

BlaqBooks serves four principal user groups:

Readers
- Register and manage accounts.
- Discover and purchase ebooks.
- Access eligible subscription content.
- Manage reading libraries and preferences.

Creators and Authors
- Apply for creator access.
- Submit ebooks for review.
- Manage creator profiles.
- Access sales and earnings information.

Publishers
- Apply for publisher access.
- Submit and manage publishing content.
- Access relevant publishing and performance information.

Administrators
- Manage platform users and content.
- Review creator and publisher applications.
- Oversee payments and subscriptions.
- Manage customer support and platform settings.

**Development requirement:** Distinct Reader, Creator and Publisher permissions must be implemented and verified. This is tracked under the Core Platform Development milestone.

## 4. Core Platform Components

The platform is organised around the following functional components:

1. User registration and authentication.
2. Account and role management.
3. Ebook discovery and catalogue management.
4. Ebook submission and publishing workflows.
5. Digital reading and reader libraries.
6. Individual ebook purchases.
7. Subscription management.
8. Payment processing and verification.
9. BlaqReader rewards.
10. Customer support.
11. Administrative management and reporting.

5. Payment Architecture

Payment provider:Paystack

Payment functionality includes:

- Individual ebook purchases.
- Subscription payments.
- Mobile Money support.
- Card payment support.
- Payment verification.
- Refund management.
- Subscription renewal and cancellation.

Supported payment methods include:
- MTN Mobile Money.
- Telecel Cash.
- AT Money.
- Local and international Visa and Mastercard payments.

Outstanding development requirement: Resolve local and international card compatibility. This is tracked under Launch Readiness.

6. Database and Ebook Asset Management

The application requires secure management of:

- User accounts and profiles.
- Reader libraries and reading activity.
- Ebook metadata and publishing records.
- Payment and subscription records.
- Creator and publisher information.
- Customer support records.
- Platform configuration.

Ebook files and related digital assets must be protected against unauthorised access, copying and distribution.

Infrastructure requirement: Implement independent database backups, disaster recovery procedures and secure ebook asset protection.

External database consideration: Supabase has been identified as a possible external database option. A connection has not yet been confirmed.

7. Security Architecture

Security requirements include:

- Secure user authentication.
- Password strength enforcement.
- Protection against repeated failed login attempts.
- Two-factor authentication.
- Administrative route restrictions.
- Role-based access control.
- Secure payment verification.
- Protection of ebook assets and user information.

Security controls must be reviewed as the platform develops.

8. Hosting and Platform Reliability

Existing platform infrastructure includes:

- Custom domain configuration.
- HTTPS protection.
- SSL renewal.
- Uptime notifications.
- Error logging and monitoring.

Further work is required to strengthen independent backup and recovery capabilities.

9. External Integrations

| Service | Purpose | Status |
|---|---|---|
| Base44 | Application development | In use |
| GitHub | Source control and project management | Connected |
| Paystack | Payment processing | Integrated |
| Supabase | Possible external database | Not connected |

Additional integrations must be documented as they are introduced.

10. Architecture Improvement Roadmap

 Launch Readiness
- Resolve card payment compatibility.
- Implement independent backups and disaster recovery.
- Strengthen database and ebook asset protection.

Core Platform Development
- Implement distinct user roles and permissions.
- Complete reader self-service account deletion.
- Implement creator earnings and sales analytics.

Customer Support & Communication
- Improve support ticket management.
