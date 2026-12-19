BlaqBooks — Security & Data Protection

1. Purpose

This document defines the security and data protection requirements for BlaqBooks.

Its purpose is to protect user accounts, personal information, payment records, publishing content and digital ebook assets while maintaining the reliability and integrity of the platform.

2. Security Objectives

BlaqBooks aims to:

- Prevent unauthorised access to user accounts and administrative functions.
- Protect personal and sensitive information.
- Secure payment processing and transaction verification.
- Protect copyrighted ebooks and publishing assets.
- Maintain reliable backups and recovery procedures.
- Reduce the risk of data loss, misuse and unauthorised disclosure.

3. Authentication and Account Security

Existing security controls include:

- Password strength enforcement.
- Protection against repeated failed login attempts.
- Two-factor authentication.
- Administrative route restrictions.

Ongoing requirements:

- Review authentication controls periodically.
- Verify account recovery processes.
- Monitor suspicious account activity.
- Ensure users can securely manage their accounts.

4. User Roles and Access Control

BlaqBooks has four principal user groups:

1. Readers.
2. Creators and Authors.
3. Publishers.
4. Administrators.

Each group must have access only to the functions and information required for its responsibilities.

Development requirement: Implement and verify distinct Reader, Creator and Publisher permissions.

Administrative access must remain restricted to authorised personnel.

5. Personal Data Protection

The platform handles information associated with:

- User registration and account profiles.
- Reader preferences and reading activity.
- Creator and publisher profiles.
- Purchase and subscription history.
- Payment transaction references.
- Customer support communications.

Protection requirements:

- Collect only information necessary for platform operations.
- Restrict access to authorised personnel.
- Protect information during transmission and storage.
- Establish appropriate data retention and deletion procedures.
- Prevent unauthorised disclosure or misuse.

6. Payment Security

Paystack is used for payment processing.

Security requirements include:

- Server-side payment verification.
- Verification of payment status before granting purchased content access.
- Protection against duplicate payment processing.
- Secure handling of payment references.
- Appropriate refund and transaction records.
- Protection against unauthorised subscription access.

BlaqBooks should not store raw card numbers or CVV information.

7. Ebook and Digital Asset Protection

Ebook protection is essential to the platform's publishing model.

Existing content protection measures include:

- In-browser reading.
- Restrictions on direct ebook downloads.
- Restrictions on sharing protected ebook files.

Additional requirements:

- Secure ebook asset storage.
- Restrict access to authorised readers.
- Validate access entitlements before serving content.
- Prevent unauthorised access to protected file locations.
- Review content delivery and asset access controls periodically.

8. Database Security

Database protection requirements include:

- Restricted database access.
- Secure credential management.
- Appropriate user permissions.
- Protection against unauthorised data modification.
- Monitoring of relevant system activity.
- Secure management of database connections.

An independent database and ebook asset protection strategy must be implemented.

Supabase has been considered as a possible external database option but is not currently confirmed as connected.

9. Backup and Disaster Recovery

Independent backup and recovery capabilities are a critical development requirement.

The planned approach should include:

- Scheduled database backups.
- Secure storage of backup copies outside the primary application environment.
- Protection of backup credentials and access.
- Appropriate backup retention periods.
- Recovery procedures for database and ebook assets.
- Periodic restoration testing.
- Documented recovery responsibilities.

Backup frequency, retention periods and recovery objectives must be established before implementation.

10. Security Monitoring

Existing platform monitoring includes:

- Uptime notifications.
- Error logging.
- Monitoring of platform availability.
- HTTPS and SSL protection.

Further security monitoring should cover suspicious account activity, unauthorised access attempts, payment anomalies and unusual administrative actions.

11. Incident Response

BlaqBooks should maintain a documented process for responding to security incidents.

The process should include:

1. Identify and report the incident.
2. Assess the potential impact.
3. Contain the affected system or access point.
4. Investigate the incident.
5. Restore affected services where necessary.
6. Document the incident and corrective actions.
7. Review controls to reduce recurrence.

12. Security Development Roadmap

The GitHub roadmap tracks these outstanding requirements:

Critical — Launch Readiness
- Fix Local and International Card Payment Compatibility.
- Implement Independent Backup and Disaster Recovery.
- Implement Secure Database and Ebook Asset Protection.

Core Platform Development
- Implement Role-Based Access for Readers, Creators and Publishers.
- Implement Reader Self-Service Account Deletion.

Ongoing Security Responsibilities
- Review authentication and access controls.
- Maintain secure payment verification.
- Protect personal information and ebook assets.
- Test backup and recovery procedures.

13. Document Maintenance

This document must be reviewed whenever significant changes occur to:

- Authentication.
- User permissions.
- Payment processing.
- Database infrastructure.
- Ebook storage and access.
- Backup and recovery arrangements.
- Data protection practices.

All implementation work must be tracked through GitHub Issues and the BlaqBooks development project.

---

Document:Security & Data Protection  
Project: BlaqBooks  
Website: https://blaqbooks.net
