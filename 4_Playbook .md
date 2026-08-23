# Security Incident Response Playbook

## Playbook 1: Phishing Incident Response

### 1. Detection & Identification
- Report received via user flag or email security gateway.
- Extract email headers, sender domain, and malicious URLs/attachments.

### 2. Containment
- Block sender domain and malicious IP address on the firewall.
- Quarantining/deleting the phishing email from all user inboxes.
- Temporarily disable affected user credentials if link was clicked.

### 3. Eradication & Recovery
- Run an Endpoint Detection and Response (EDR) full system scan.
- Reset user passwords and revoke active sessions.
- Re-enable account with mandatory MFA.

---

## Playbook 2: Malware / Ransomware Response

### 1. Detection
- High CPU usage alerts, file encryption warnings, or EDR alerts.

### 2. Containment
- Instantly isolate affected machine from local network and Wi-Fi.
- Disable network ports and block C2 (Command & Control) IPs.

### 3. Eradication & Recovery
- Wipe infected system drive completely.
- Restore verified clean data from offline backups.
-