
# 2. Enterprise Security Policies

## Purpose
Describe the purpose of these enterprise-wide security policies.

## Scope
Applies to all employees, contractors, and systems owned or operated by the organization.

## 2.1 Password & Access Control Policy
* **Password Complexity:** Passwords must be at least 12 characters long and include upper/lowercase letters, numbers, and special symbols.
* **Multi-Factor Authentication (MFA):** Mandatory for all core systems, including Google Workspace, AWS Console, and VPN access.
* **Account Lockout:** Accounts will be locked for 30 minutes after 5 consecutive failed login attempts.
* **Role-Based Access Control (RBAC):** Users are granted access strictly based on the Principle of Least Privilege (PoLP).

---

## 2.2 Acceptable Use Policy (AUP)
* **Device Usage:** Company-issued laptops must be used strictly for business operations. Unapproved personal software is prohibited.
* **Software Download:** Torrents, peer-to-peer (P2P) file sharing, and unauthorized executable files are blocked.
* **Phishing Awareness:** Employees must report suspicious emails to the IT Security team immediately without clicking links or opening attachments.

---

## 2.3 Data Protection & Encryption Policy
* **Data at Rest:** All sensitive databases and customer PII stored in AWS must use AES-256 encryption.
* **Data in Transit:** All web traffic and internal communication must be encrypted using TLS 1.3/HTTPS.
* **Backup Strategy (3-2-1 Rule):** Maintain 3 copies of data across 2 different media types, with 1 copy stored securely off-site in cloud storage with daily automated backups.

---

## Roles and Responsibilities
- **CISO:** Policy owner and approver of changes.
- **IT Security Team:** Implementation, monitoring, and incident response support.
- **Managers:** Ensure team compliance and reporting.
- **All Employees:** Follow policies and report incidents.

## Enforcement
Non-compliance may result in disciplinary action up to and including termination, and may include access removal or legal action where appropriate.

## Revision History
- 2026-08-14 — Initial standardization and templates added — Automation