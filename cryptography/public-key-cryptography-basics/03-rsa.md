# Task 3 · RSA

[Room index](README.md) · [Next → Diffie-Hellman](04-dh.md)

RSA takes its name from Rivest, Shamir and Adleman. I keep track of the key owner before choosing an operation.

| Component | Meaning |
| --- | --- |
| p and q | Secret primes generated during standard two-prime RSA key creation |
| n | Modulus, the product of p and q |
| e | Public exponent, shared with n as the public key |
| d | Private exponent, kept secret along with other private key material |

## Two uses of RSA

**Encryption with RSA-OAEP** · My software can protect a short random file key using the recipient’s public key. OAEP uses randomness, so encrypting the same key twice can produce different ciphertexts. The recipient uses their private key to recover the original file key.

**Signing with RSA-PSS** · The office signs a receipt with its private signing key. I verify the signature using its trusted public key and the exact receipt bytes. Changing the amount on the receipt invalidates the signature.

I use established libraries for these schemes. Raw RSA arithmetic leaves out the encoding and checks that the schemes require.

## Where I might see RSA

An HTTPS certificate can contain an RSA public key. In TLS 1.3 the server can use RSA-PSS to sign handshake data while ephemeral Diffie-Hellman establishes the shared secret. Seeing RSA on the certificate alone tells me very little about how the session keys were established.

[Reference · RSA schemes in RFC 8017](https://www.rfc-editor.org/rfc/rfc8017)
