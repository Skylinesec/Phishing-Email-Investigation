## Incident Report 
**Incident Number:**
PS-001
## Incident Type
Phishing Email
## Date Investigated
July 2026
## Analyst
Jetro G.

## Executive Summary
- A suspicious email impersonating Microsoft Security was reported by a Finance employee.
- The message instructed the recipient to verify their Microsoft 365 account within 30 minutes or risk mailbox suspension.
- Analysis confirmed multiple phishing indicators including domain impersonation, failed authentication checks, and social engineering techniques designed to harvest user credentials.
- No interaction with the malicious content occurred.

### Suspicious Email
<img width="807" height="790" alt="Screenshot 2026-07-26 at 18 33 11" src="https://github.com/user-attachments/assets/29a5b050-b7fd-421c-a01b-7a7e4f5e7592" />


### Investigation Findings
**Sender:**
security@micr0soft-support.com

**Observed:** 
- Typosquatted domain
- Impersonation of Microsoft

### Subject
**URGENT:** 
Your Microsoft 365 Password Expires Today

**Observed:** 
- Urgency
- Fear
- Authority

### Email Authentication
<img width="763" height="538" alt="Screenshot 2026-07-26 at 18 42 35" src="https://github.com/user-attachments/assets/57bddbd9-988a-4238-ac13-a66d5f40a1c1" />

**SPF:**
❌ Failed
- _What is SPF?_ A DNS-based email authentication mechanism specifying which mail servers are authorized to send email for a domain.

**DKIM:**
❌ Not Present
- _What is DKIM?_ An email authentication method that adds a cryptographic signature to emails, allowing receivers to verify the sender domain.

**DMARC:**
❌ Failed
- _What is DMARC?_ An email policy framework building on SPF and DKIM to specify what to do with emails that fail authentication.

### Embedded URL
- https://login-microsoft365secure.com/login

**Observed:**
- Not an official Microsoft domain
- Potential credential harvesting page

## Severity Assessment
Medium

Although no user interaction occured, the email represents a confirmed phshing attempt designed to steal MIcrosoft 365 credentials through domain impersonation and credential harvesting.

**Recommendations**

- Quarantine the email
- Block sender domain
- Block malicious URL
- Search mailboxes for additional recipients
- Notify impacted users (if additional recipients are identified)
- Escalate to Tier 2 for enterprise IOC validation
