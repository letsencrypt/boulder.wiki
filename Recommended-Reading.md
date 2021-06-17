## Standards documents

* Internet Public Key Infrastructure (Web PKI): [RFC 5280](https://datatracker.ietf.org/doc/html/rfc5280)
* Online Certificate Status Protocol (OCSP): [RFC 6960](https://datatracker.ietf.org/doc/html/rfc6960)
  * Lightweight OCSP Profile: [RFC 5019](https://datatracker.ietf.org/doc/html/rfc5019)
* Certificate Authority Authorization (CAA) DNS Record: [RFC 8659](https://datatracker.ietf.org/doc/html/rfc8659)
* Certificate Transparency (CT): [RFC 6962](https://datatracker.ietf.org/doc/html/rfc6962)
* JSON Web Signatures (JWS): [RFC 7515](https://datatracker.ietf.org/doc/html/rfc7515)
* Automatic Certificate Management Environment (ACME): [RFC 8555](https://datatracker.ietf.org/doc/html/rfc8555)
  * ACME TLS ALPN Challenge: [RFC 8737](https://datatracker.ietf.org/doc/html/rfc8737)
  * ACME IP Validation: [RFC 8738](https://datatracker.ietf.org/doc/html/rfc8738)
  * ACME Renewal Information (ARI): [working group proposal](https://mailarchive.ietf.org/arch/msg/acme/b-RddSX8TdGYvO3f9c7Lzg6I2I4/)

## Legal / Policy documents

* CA/B Forum Baseline Requirements: https://cabforum.org/baseline-requirements-documents/
* Let's Encrypt Policy and Legal Repository (CP, CPS, Subscriber Agreement, Privacy Policy): https://letsencrypt.org/repository/
* IdenTrust Policy documents (LE's CP/CPS have to be compatible with IdenTrust CP): https://secure.identrust.com/certificates/policy/ts/
* WebTrust for CAs: https://www.cpacanada.ca/en/business-and-accounting-resources/audit-and-assurance/overview-of-webtrust-services/principles-and-criteria

## Root programs

* Chrome Root Program: https://www.chromium.org/Home/chromium-security/root-ca-policy
* Mozilla Root Store Policy: http://www.mozilla.org/projects/security/certs/policy/
* Microsoft Trusted Root Program: https://docs.microsoft.com/en-us/security/trusted-root/program-requirements
* Apple Root Certificate Program: http://www.apple.com/certificateauthority/ca_program.html
* Android: https://issuetracker.google.com/issues?q=componentid:190923%20status:open

## Mailing lists

* CA/Browser Forum Public: https://lists.cabforum.org/mailman/listinfo/public
* CA/B Forum Server Certificate Working Group: https://lists.cabforum.org/mailman/listinfo/servercert-wg
* Mozilla Dev Security Policy: https://groups.google.com/a/mozilla.org/g/dev-security-policy
  * Previous archive: https://groups.google.com/g/mozilla.dev.security.policy
* IETF ACME Working Group: https://mailarchive.ietf.org/arch/browse/acme/
* IETF CT Working Group: https://www.ietf.org/mail-archive/web/trans/current/maillist.html
* Certificate Transparency Policy: https://groups.google.com/a/chromium.org/g/ct-policy
* Bulletproof TLS Newsletter: https://www.feistyduck.com/bulletproof-tls-newsletter/

## Misc

A collection of sites and blogs that provide greater depth and nuance on a variety of topics.

* Let's Encrypt Glossary: https://letsencrypt.org/docs/glossary/
* A Warm Welcome to ASN.1 and DER: https://letsencrypt.org/docs/a-warm-welcome-to-asn1-and-der/
* Blameless Postmortems: https://sre.google/sre-book/postmortem-culture/
* Responding to an Incident: https://wiki.mozilla.org/CA/Responding_To_An_Incident
* Fixing the AddTrust Root Expiration: https://www.agwa.name/blog/post/fixing_the_addtrust_root_expiration

## Past Incidents

A collection of past CA Compliance incidents that are valuable learning material.

* [Issues leading to Symantec distrust](https://wiki.mozilla.org/CA:Symantec_Issues)
* [Issues leading to WoSign distrust](https://wiki.mozilla.org/CA:WoSign_Issues)
* [Issues leading to PROCERT distrust](https://wiki.mozilla.org/CA:PROCERT_Issues)
* [Bug 1640805](https://bugzilla.mozilla.org/show_bug.cgi?id=1640805): Delayed publication of revocation information
  * Clarifies that a certificate is not considered revoked until updated OCSP responses are globally visible
* [Bug 1598390](https://bugzilla.mozilla.org/show_bug.cgi?id=1598390): Null character in root CA URLs
  * Requires multiple layers (technical, social) of root cause analysis; shows importance of automated ceremony tooling
* [Unicode Normalization Incident](https://groups.google.com/g/mozilla.dev.security.policy/c/nMxaxhYb_iY/m/AmjCI3_ZBwAJY)
  * Rapid remediation and revocation; led to integration of pre-issuance linting at Let's Encrypt
* [Bug 1619047](https://bugzilla.mozilla.org/show_bug.cgi?id=1619047): CAA Rechecking Bug
  * Root-caused by Go loop variable aliasing; led to many remediations at Let's Encrypt
  * Also accompanied by [Bug 1619179](https://bugzilla.mozilla.org/show_bug.cgi?id=1619179): Incomplete revocation