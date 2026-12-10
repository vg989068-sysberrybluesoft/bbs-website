# BBS Cybersecurity & Data Protection Policy

**Company:** Berry Blue Soft Solution Private Limited  
**Version:** 1.1  
**Policy owner:** Company Management  
**Effective:** 10 December 2026  
**Review cycle:** Every six months and after a significant incident or material legal/technology change.

> This is a company policy baseline, not a certification, legal opinion, or guarantee that any system is secure. Controls must be implemented, evidenced, and reviewed. Project-specific contracts and applicable law take precedence where they impose stricter requirements.

## 1. Purpose and scope
Protect BBS systems, source code, business information, client information, and personal data against unauthorized access, loss, alteration, disclosure, and disruption. This policy applies to employees, directors, contractors, vendors, systems, repositories, websites, applications, hosting accounts, and client projects operated or managed by BBS.

## 2. Security ownership
Management must designate a person responsible for coordinating information security and privacy for each project. The project record must identify system owners, data owners, hosting provider, data-processing roles, escalation contacts, and approved administrators. Until a person is formally designated, management retains responsibility for ensuring these duties are assigned.

## 3. Identity and access
- Require MFA on GitHub, email, domain registrar, hosting, cloud, payment, and other administrative accounts wherever supported.
- Use unique passwords stored in an approved password manager; never share personal credentials.
- Apply least privilege; grant only the access needed for the assigned work.
- Review access at onboarding, role changes, offboarding, and at least quarterly for active production projects.
- Revoke access promptly when no longer required; rotate credentials if compromise is suspected.
- Use separate named accounts; avoid shared administrator accounts.

## 4. Repository and source-code controls
- Keep client repositories private unless the client has expressly approved public publication in writing.
- The BBS marketing/portfolio repository may remain public only for intentionally public website source and demo content. Treat every commit, file, issue, and configuration in it as public.
- Never commit passwords, API keys, tokens, private keys, database connection strings, personal data, client documents, backups, or confidential business information.
- Use protected secret storage and environment-specific credentials for applications that need secrets.
- Review changes before production deployment; limit write access; maintain a recovery copy.
- If a secret is committed, revoke/rotate it immediately. Deleting it from the latest commit does not invalidate copies in Git history, forks, caches, or clones.

## 5. Secure development and deployment
- Use HTTPS for all production sites and administrative interfaces.
- Validate and encode untrusted input; apply appropriate protections against common web vulnerabilities, including injection, cross-site scripting, access-control failures, and request forgery where relevant.
- Keep frameworks, packages, plugins, and server software supported and patched.
- Remove unused accounts, plugins, services, sample files, and default credentials.
- Use separate development, staging, and production environments for applications where practical.
- Review dependencies and security advisories before releases; test changes before deployment.
- For static sites, minimize third-party scripts and collect no personal data unless there is a documented need and approved design.

## 6. Data protection
- Determine what personal data is collected, why it is needed, where it is stored, who can access it, and how long it is retained before launch.
- Collect the minimum data necessary and provide appropriate privacy information and lawful notices/consents where required.
- Define whether BBS acts as a data fiduciary, processor, or another role for each processing activity; do not assume the role from the website-development contract alone.
- Restrict access, protect transfers and storage, and securely delete data when retention is no longer justified, subject to legal holds and contractual duties.
- Do not use client data for demos, testing, AI training, or marketing without documented authorization and a lawful basis.
- Maintain a record of data categories, processing purposes, systems, vendors, retention, and cross-border transfers where relevant.

## 7. Backups and continuity
For each managed production project, the contract or service schedule must specify backup scope, frequency, retention, storage location, encryption where appropriate, restoration responsibility, and recovery objectives. Backups must be access-restricted and periodically restore-tested. A backup that has never been restore-tested is not a verified recovery control.

## 8. Third-party providers
Document hosting, DNS, email, analytics, payment, API, and other providers used by a project. Assess their access and data handling, enable available security controls, minimize shared data, and clarify provider responsibilities in the client agreement. Do not promise security outcomes controlled by a third party.

## 9. Security incidents
Suspected incidents must be escalated to the designated security contact and management immediately. The response process is:
1. Record discovery time, reporter, affected assets, and initial observations.
2. Triage severity and identify affected data, systems, clients, and providers.
3. Contain the incident safely (for example, revoke compromised credentials, isolate affected services, or disable a vulnerable feature).
4. Preserve relevant logs, evidence, and a timeline; avoid unnecessary destruction or alteration.
5. Investigate scope, cause, exposure, and continuing risk.
6. Notify affected clients and individuals as required by law and contract, with accurate information and appropriate updates.
7. Make regulatory and law-enforcement reports within applicable deadlines.
8. Recover from known-good backups or clean deployments; rotate credentials and patch the root cause.
9. Document decisions, notifications, remediation, and lessons learned; conduct a post-incident review.

Do not conceal an incident, make unsupported assurances, or delay a legally required notification. Reporting clocks and thresholds must be checked against the law in force and the specific facts of the incident.

## 10. Client agreements
Before work begins, the statement of work or data-processing terms must define ownership, authorized processing, hosting and domain control, access, security responsibilities, backup and recovery, maintenance, vulnerability handling, incident escalation/notification, subcontractors, retention/deletion, handover, and liability allocation. Contracts cannot waive statutory duties or excuse negligence.

## 11. Awareness and personnel
Personnel must receive role-appropriate security guidance before access to client systems. They must report suspicious emails, credential exposure, lost devices, unexpected access, and suspected malware promptly. Confidentiality and acceptable-use obligations must survive project completion and employment/contract termination.

## 12. Compliance
BBS will assess applicable requirements for each project, including the Information Technology Act, 2000, applicable CERT-In directions, the Digital Personal Data Protection Act, 2023 and rules/notifications as they commence, and other applicable sectoral, contractual, and foreign-jurisdiction requirements. Legal applicability, deadlines, and roles must be verified for the facts and effective date; this policy does not replace legal advice.

## 13. Review and exceptions
Review this policy at least every six months. Any exception must be documented, risk-assessed, approved by management, time-limited, and supported by compensating controls.

## 14. Approval
**For Berry Blue Soft Solution Private Limited**  
Authorized signatory: ____________________  
Designation: ____________________  
Date: ____________________
