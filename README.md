# Phishing Email Investigation
**Role:** SOC Analyst (Tier 1)
## Objective

Investigate a suspicious Microsoft 365 password expiration email to determine whether it represents a legitimate notification or a phishing attempt.

## Scenario
A Finance employee reported receiving an email claiming that their Microsoft 365 password would expire within 30 minutes unless immediate action was taken.

The employee **did not** interact with the email and requested verification from the Security Operations Center (SOC).

The objective was to determine the legitimacy of the message, identify any Indicators of Compromise (IOCs), assess business impact, and recommend appropriate containment actions.

## Skills Demonstrated
- Email Header Analysis
- Phishing Investigation
- Social Engineering Identification
- Email Authentication (SPF, DKIM, DMARC)
- IOC Identification
- Incident Documentation
- Risk Assessment
- MITRE ATT&CK Mapping

## Tools Used
- Manual Header Analysis
- VirusTotal 
- URLScan

## Investigation Summary

### During the investigation, several indicators confirmed that the email was a phishing attempt:

- Typosquatted sender domain (micr0soft-support.com)
- Failed SPF validation
- Failed DMARC validation
- Missing DKIM signature
- Credential harvesting URL
- Urgency-based social engineering

### No user interaction occurred, preventing compromise.

## Final Assessment

**Severity:** Medium

**Recommendation:** 
- Quarantine the email
- Block the sender domain
- Block the malicious URL
- Search for additional recipients
- Escalate to Tier 2 for enterprise-wide IOC validation.
