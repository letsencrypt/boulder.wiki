## Standards documents

* Internet Public Key Infrastructure (Web PKI): [RFC 5280](https://datatracker.ietf.org/doc/html/rfc5280)
* Certificate Path Building: [RFC 4158](https://datatracker.ietf.org/doc/html/rfc4158)
* Online Certificate Status Protocol (OCSP): [RFC 6960](https://datatracker.ietf.org/doc/html/rfc6960)
  * Lightweight OCSP Profile: [RFC 5019](https://datatracker.ietf.org/doc/html/rfc5019)
* Certificate Authority Authorization (CAA) DNS Record: [RFC 8659](https://datatracker.ietf.org/doc/html/rfc8659)
* Certificate Transparency (CT): [RFC 6962](https://datatracker.ietf.org/doc/html/rfc6962)
  * And [Cloudflare's readable introduction to CT](https://blog.cloudflare.com/introducing-certificate-transparency-and-nimbus/)
* JSON Web Signatures (JWS): [RFC 7515](https://datatracker.ietf.org/doc/html/rfc7515)
* Automatic Certificate Management Environment (ACME): [RFC 8555](https://datatracker.ietf.org/doc/html/rfc8555)
  * ACME TLS ALPN Challenge: [RFC 8737](https://datatracker.ietf.org/doc/html/rfc8737)
  * ACME IP Validation: [RFC 8738](https://datatracker.ietf.org/doc/html/rfc8738)
  * ACME Renewal Information (ARI): [working group proposal](https://mailarchive.ietf.org/arch/msg/acme/b-RddSX8TdGYvO3f9c7Lzg6I2I4/)
* How to structure a CP and/or CPS: [RFC 3647](https://datatracker.ietf.org/doc/html/rfc3647)

## Legal / Policy documents

* CA/Browser Forum Baseline Requirements: https://cabforum.org/baseline-requirements-documents/
* CA/Browser Forum Network Security Requirements: https://cabforum.org/network-security-requirements/
* Let's Encrypt Policy and Legal Repository (CP, CPS, Subscriber Agreement, Privacy Policy): https://letsencrypt.org/repository/
* IdenTrust Policy documents (LE's CP/CPS have to be compatible with IdenTrust CP): https://secure.identrust.com/certificates/policy/ts/
* WebTrust for CAs: https://www.cpacanada.ca/en/business-and-accounting-resources/audit-and-assurance/overview-of-webtrust-services/principles-and-criteria

## Root programs

* Chrome Root Program: https://www.chromium.org/Home/chromium-security/root-ca-policy
* Mozilla Root Store Policy: http://www.mozilla.org/projects/security/certs/policy/
* Microsoft Trusted Root Program: https://docs.microsoft.com/en-us/security/trusted-root/program-requirements
* Apple Root Certificate Program: http://www.apple.com/certificateauthority/ca_program.html
* Android: https://issuetracker.google.com/issues?q=componentid:190923%20status:open

Additional relevant information not incorporated directly into root program requirements:
 
* The [Common CA Database](https://www.ccadb.org/resources). 
* [Required or Recommended Practices](https://wiki.mozilla.org/CA/Required_or_Recommended_Practices)
* [Responding to an Incident](https://wiki.mozilla.org/CA/Responding_To_An_Incident)

## Mailing lists

Critical lists for keeping up with the Web PKI and ACME:

* CA/Browser Forum Public: https://lists.cabforum.org/mailman/listinfo/public
* CA/B Forum Server Certificate Working Group: https://lists.cabforum.org/mailman/listinfo/servercert-wg
* Mozilla Dev Security Policy (MDSP): https://groups.google.com/a/mozilla.org/g/dev-security-policy
  * Previous archive: https://groups.google.com/g/mozilla.dev.security.policy
* Public list for CCADB (Common CA DataBase): https://groups.google.com/a/ccadb.org/g/public
* IETF ACME Working Group: https://mailarchive.ietf.org/arch/browse/acme/
* IETF CT Working Group: https://www.ietf.org/mail-archive/web/trans/current/maillist.html
* Certificate Transparency Policy: https://groups.google.com/a/chromium.org/g/ct-policy
* The CA Compliance Bugzilla Component: [click "Watch"](https://bugzilla.mozilla.org/describecomponents.cgi?product=NSS&component=CA%20Certificate%20Compliance)

Informational lists for tools Let's Encrypt uses:

* The Let's Encrypt Community Forum: https://community.letsencrypt.org/
* Golang: https://groups.google.com/g/golang-announce
* Zlint: https://groups.google.com/g/zlint-announcements
* Bulletproof TLS Newsletter: https://www.feistyduck.com/bulletproof-tls-newsletter/
* The [Boulder](https://github.com/letsencrypt/boulder/) and [Pebble](https://github.com/letsencrypt/pebble/) GitHub repos (click "Watch")

## Misc

A collection of articles that provide greater depth and nuance on a variety of topics:

* Let's Encrypt's [public documentation](https://letsencrypt.org/docs/)
  * Especially [the Glossary](https://letsencrypt.org/docs/glossary/)
* [A Warm Welcome to ASN.1 and DER](https://letsencrypt.org/docs/a-warm-welcome-to-asn1-and-der/)
* [A Warm Welcome to DNS](https://powerdns.org/hello-dns/)
* [Let's Encrypt: An Automated Certificate Authority to Encrypt the Entire Web](https://dl.acm.org/doi/10.1145/3319535.3363192), academic paper, 2019
* [Experiences Deploying Multi-Vantage-Point Domain Validation at Let’s Encrypt](https://www.usenix.org/system/files/sec21fall-birge-lee.pdf), academic paper 2021
* Why and how to develop [Blameless Postmortems Culture](https://sre.google/sre-book/postmortem-culture/)
* Fixing the [AddTrust Root Expiration](https://www.agwa.name/blog/post/fixing_the_addtrust_root_expiration)
* MD5 hash collision to [create a rogue CA](http://www.phreedom.org/research/rogue-ca/)
* Report on the [2011 DigiNotar breach](https://www.researchgate.net/publication/269333601_Black_Tulip_Report_of_the_investigation_into_the_DigiNotar_Certificate_Authority_breach)
* Removal of [TurkTrust mis-issued MITM intermediates](https://blog.mozilla.org/security/2013/01/03/revoking-trust-in-two-turktrust-certficates/)
* Post about how [strict browser behavior benefits the whole ecosystem](https://daniel.haxx.se/blog/2017/01/10/lesser-https-for-non-browsers/)
* An explanation of [DNS hijacking attacks](https://krebsonsecurity.com/2019/02/a-deep-dive-on-the-recent-widespread-dns-hijacking-attacks/)
* Discussions about the difficulties of revocation checking:
  * Adam Langley's [three](https://www.imperialviolet.org/2012/02/05/crlsets.html) [posts](https://www.imperialviolet.org/2014/04/19/revchecking.html) on the [topic](https://www.imperialviolet.org/2014/04/29/revocationagain.html)
  * Mozilla's [plans for Firefox](https://wiki.mozilla.org/CA/Revocation_Checking_in_Firefox)
  * [Cloudflare's](https://blog.cloudflare.com/high-reliability-ocsp-stapling/) and [Ryan Sleevi's](https://gist.github.com/sleevi/5efe9ef98961ecfb4da8) posts about OCSP Stapling 
* How TLS clients [build certification paths](https://medium.com/@sleevi_/path-building-vs-path-verifying-the-chain-of-pain-9fbab861d7d6), and what mistakes have been made

## Past Incidents

A collection of past CA Compliance incidents that are valuable learning material:

* [All Let's Encrypt CA Compliance issues](https://bugzilla.mozilla.org/buglist.cgi?component=CA%20Certificate%20Compliance&component=CA%20Certificate%20Root%20Program&short_desc=Let%27s%20Encrypt&short_desc_type=allwordssubstr)
  * We also [post them to our community forum](https://community.letsencrypt.org/c/incidents)
* [Issues leading to Symantec distrust](https://wiki.mozilla.org/CA:Symantec_Issues)
* [Issues leading to WoSign distrust](https://wiki.mozilla.org/CA:WoSign_Issues)
* [Issues leading to PROCERT distrust](https://wiki.mozilla.org/CA:PROCERT_Issues)
* [Issues leading to Certinomis distrust](https://wiki.mozilla.org/CA/Certinomis_Issues)
* [Bug 1640805](https://bugzilla.mozilla.org/show_bug.cgi?id=1640805): Delayed publication of revocation information
  * Clarifies that a certificate is not considered revoked until updated OCSP responses are globally visible
* [Bug 1598390](https://bugzilla.mozilla.org/show_bug.cgi?id=1598390): Null character in root CA URLs
  * Requires multiple layers (technical, social) of root cause analysis; shows importance of automated ceremony tooling
* [Unicode Normalization Incident](https://groups.google.com/g/mozilla.dev.security.policy/c/nMxaxhYb_iY/m/AmjCI3_ZBwAJY)
  * Rapid remediation and revocation; led to integration of pre-issuance linting at Let's Encrypt
* [Bug 1619047](https://bugzilla.mozilla.org/show_bug.cgi?id=1619047): CAA Rechecking Bug
  * Root-caused by Go loop variable aliasing; led to many remediations at Let's Encrypt
  * Also accompanied by [Bug 1619179](https://bugzilla.mozilla.org/show_bug.cgi?id=1619179): Incomplete revocation