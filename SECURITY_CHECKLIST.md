# BBS Website & Project Security Checklist

Use this checklist for each website before launch and during maintenance. Record evidence and the responsible person; do not mark an item complete without verification.

## A. BBS GitHub / corporate website
- [ ] MFA enabled on GitHub account and recovery methods safely stored.
- [ ] MFA enabled on company email and other account owners.
- [ ] Review repository collaborators and remove unknown/unneeded access.
- [ ] Confirm repository visibility is intentional; public repositories expose all committed source and history.
- [ ] Scan current files and Git history for secrets; rotate any exposed credentials.
- [ ] Enable available GitHub secret scanning / push protection where eligible.
- [ ] Enable Dependabot security updates and review alerts if dependencies are introduced.
- [ ] Keep a separate offline or independently controlled backup of website source.
- [ ] Verify GitHub Pages HTTPS is enforced.
- [ ] Confirm no forms, analytics, trackers, or third-party scripts collect data without an approved privacy notice.
- [ ] Test mobile/desktop pages and links after changes.
- [ ] Record date, reviewer, findings, and remediation.

## B. Every client project — before development
- [ ] Identify client owner, business purpose, data types, and data-processing roles.
- [ ] Decide whether the project is static, dynamic, e-commerce, or handles accounts/sensitive data.
- [ ] Complete risk assessment and define security requirements.
- [ ] Document domain, hosting, DNS, repository, and administrator ownership.
- [ ] Sign scope, maintenance, privacy/data-processing, incident, backup, and liability terms as applicable.
- [ ] Approve third-party services and subcontractors.

## C. Before production launch
- [ ] HTTPS and secure configuration verified.
- [ ] MFA and least-privilege access enabled.
- [ ] No default credentials, test accounts, debug endpoints, or unnecessary services.
- [ ] Input validation, output encoding, authorization, and session controls tested where relevant.
- [ ] Dependencies/plugins patched and security advisories reviewed.
- [ ] Secrets stored outside source control.
- [ ] Backups configured and restoration tested.
- [ ] Privacy notice, consent, retention, and deletion processes reviewed where applicable.
- [ ] Vulnerability scan and appropriate independent testing completed for higher-risk systems.
- [ ] Client accepts scope, limitations, and handover.

## D. Ongoing operations
- [ ] Review access at least quarterly and on personnel changes.
- [ ] Apply critical security updates promptly under the agreed service level.
- [ ] Review dependency/security alerts.
- [ ] Verify backups and perform restoration tests on the agreed schedule.
- [ ] Monitor service availability and relevant security logs.
- [ ] Review third-party provider changes.
- [ ] Reassess risks after significant changes.
- [ ] Record incidents, decisions, notifications, and corrective actions.

## E. Incident quick response
1. Contact the designated BBS security lead and management immediately.
2. Record the time discovered and preserve evidence/logs.
3. Contain the issue and revoke/rotate compromised credentials.
4. Determine affected systems, data, clients, and providers.
5. Check contractual and legal notification requirements and deadlines immediately.
6. Notify affected parties and authorities where required.
7. Restore safely, fix root cause, and document lessons learned.

**Important:** This checklist is a control tracker, not proof of certification or compliance.