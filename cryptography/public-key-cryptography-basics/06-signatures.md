# Task 6 · Digital Signatures and Certificates

[Room index](README.md) · [Next → PGP and GPG](07-pgp.md)

The college emails me a signed receipt. Anyone with a copy can read it. I want to know whether the office signed these exact bytes.

1. The office’s signing software processes the receipt using a signature scheme and its private signing key.
2. I obtain the receipt, its signature and the office’s public verification key.
3. I check that the key belongs to the office and verify the signature against the original file.

A valid result ties the data to the signing key. If someone edits the receipt or my PDF editor saves a new version, verification against the original signature should fail. Even a visually identical PDF can have different bytes.

**Why a hash alone is insufficient** · A checksum helps detect accidental changes. If someone replaces both the file and the checksum on the same page, I need an independent reason to trust the checksum. A signature gives me a check tied to a trusted key.

## How my browser checks a certificate

A website certificate binds a public key to names such as a domain. A certificate authority (CA) signs that information.

| Check | What the browser looks for |
| --- | --- |
| Identity | The requested hostname matches a permitted name in the certificate’s Subject Alternative Name extension. |
| Time | The certificate is within its validity period. |
| Chain | Signatures and constraints lead through any intermediate CAs to a trusted root. |
| Possession | In a full certificate-based TLS 1.3 handshake, the server proves control of the matching private key by signing handshake data. |

**Try it** · Open the certificate viewer for a site you use. Find the issuer, validity dates and DNS names. Compare the exact hostname in your address bar with the covered names. A lookalike domain can have its own valid certificate.

[Certificate paths · RFC 5280](https://www.rfc-editor.org/rfc/rfc5280#section-6) · [TLS CertificateVerify](https://www.rfc-editor.org/rfc/rfc8446#section-4.4.3)
