# Security Policy

## Coordinated Vulnerability Disclosure

We take security issues seriously and welcome responsible disclosure.

If you believe you have found a security vulnerability in any Famedly system, product, or repository, please report it through **one** of the following channels:

* **Email:** `security@famedly.com`.
* **GitHub:** Use the **Security → Report a vulnerability** feature for public repositories where available

Do **not** disclose the issue publicly before we have completed our investigation and remediation.

## Reporting Requirements

A report must include:

* A clear description of the vulnerability and its security impact.
* The affected product, service, repository, or component.
* Reproduction steps or a proof of concept, where applicable.
* Preconditions or assumptions required to exploit the issue.
* Any mitigations you are aware of.

Reports must describe a concrete and realistic security impact. Findings that only identify missing controls, configuration deviations, or best-practice recommendations without demonstrating an exploitable weakness are not considered valid vulnerability reports.

Reports that are out of scope, lacking sufficient detail, or duplicate reports may be closed without further action.

## Ground Rules for Researchers

While investigating and reporting vulnerabilities, you must:

* Avoid unnecessary access to systems, data, or accounts.
* Not intentionally access, modify, or delete user data beyond what is required to demonstrate the issue.
* Minimise impact on availability, confidentiality, and integrity.
* Stop testing once the vulnerability has been confirmed.

## In Scope

We consider security vulnerabilities in Famedly-owned applications, libraries, services, APIs, and infrastructure to be in scope when they have a meaningful impact on confidentiality, integrity, authentication, or authorization.

## Out of Scope

The following are not considered security vulnerabilities on their own:

* Missing, incomplete, or non-optimal security controls or configurations without a demonstrated exploit or security impact, such as missing HTTP security headers.
* Findings based solely on automated scanners, linters, or compliance tools.
* Reports framed purely as security best-practice or compliance issues.
* Denial-of-service (DoS / DDoS) attacks.
* Social engineering or phishing attacks.
* Physical security issues.
* Attacks requiring compromised client devices or user accounts.
* Vulnerabilities in third-party services not operated by Famedly.

We reserve the right to determine whether a reported issue is in scope.

## Our Commitments

When a report meets this policy, we commit to:

* Acknowledge receipt in a timely manner.
* Provide status updates during investigation.
* Work toward a fix or mitigation as quickly as reasonably possible.
* Coordinate a disclosure timeline with the reporter.
* Publish a transparent disclosure once remediation is complete, where appropriate.

## Legal Safe Harbor

If you act in good faith and in accordance with this policy, we will not pursue legal action against you.

This does not apply to actions that are malicious, reckless, or outside the scope defined above.

## Attribution

Please indicate in your report whether you would like public attribution of your report or not.

If no preference is stated, we will assume no attribution.
