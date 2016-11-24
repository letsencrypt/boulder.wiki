(draft)

Goal:

- Implement embedded SCTs as defined by https://tools.ietf.org/html/rfc6962.
- Satisfy the Chrome CT policy:
https://sites.google.com/a/chromium.org/dev/Home/chromium-security/certificate-transparency.
- Be robust to slow or downed logs.

Plan:

Add a new table, preCertificates. Columns:

id (primary autoincrement int)
serial (string, unique constraint)
registrationID (int)
preCertificate (bytes)
createdAt (date, indexed)
finalized (bool)

Add new RPCs to the CA:
MakePreCert(CSR, regID) (PreCert, logGroups)
IssueCertificateFromPreCert(PreCert, SCTs, regID)

Add a new RPC to the Publisher:
SubmitPreCert(PreCert, logURL, logKey)

Add CT log config to CA. This should be similar to the current log config in
cmd/ocsp-updater/main.go and cmd/publisher/main.go, and should be expected to
replace those eventually. It will be slightly different in that logs will be
organized into log groups, where the CA will require one SCT from a log in each
log group before issuing a final certificate.

Issuance process:

In RA.NewCertificate, after all checks are done, call CA.MakePreCert(...).
Assuming that is successful, the RA calls SubmitPreCert for each of the logs in
the logGroups it received from the CA. RA waits until its received an SCT
from at least one log in each log group, then cancels all Publisher RPCs
(canceling a completed RPC is fine). RA calls SA.AddSCTReceipt to save the
results, then calls CA.IssueCertificateFromPreCert.

In CA.IssueCertificateFromPreCert, the CA:
 - Validates the signature on the precert.
 - Validates the signatures on the SCTs as belonging to, and satisfying, the
   currently-configured log groups.
 - Signs a certificate containing the contents of the precert, plus the SCTs.
 - Writes that certificate with SA.AddCertificate.
   - AddCertificate is responsible for setting "finalized" bit on
     preCertificates table.
