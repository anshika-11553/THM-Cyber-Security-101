# Public Key Cryptography Basics

[← Cryptography Basics](../README.md) · [Cyber Security 101](../../README.md) · [TryHackMe room](https://tryhackme.com/room/publickeycrypto)

I follow one marksheet from my laptop to the college office, then check the signed receipt. These are my study notes and worked examples.

| Task | Question I want to answer |
| --- | --- |
| [1. Introduction](01-introduction.md) | Whose public key do I need? |
| [2. Common Use of Asymmetric Encryption](02-hybrid.md) | How can I send a large PDF privately? |
| [3. RSA](03-rsa.md) | When do I use OAEP or PSS? |
| [4. Diffie-Hellman Key Exchange](04-dh.md) | How do two devices agree on a secret? |
| [5. SSH](05-ssh.md) | Why are there two different fingerprints? |
| [6. Digital Signatures and Certificates](06-signatures.md) | How do I check a receipt or website identity? |
| [7. PGP and GPG](07-pgp.md) | How do I protect a file and verify a signature? |
| [8. Conclusion](08-conclusion.md) | Which check should I make when something goes wrong? |

## My key selection guide

| I want to… | I use… |
| --- | --- |
| Encrypt for someone | Their verified public encryption key |
| Open a file encrypted for me | My private decryption key |
| Sign a receipt | My private signing key |
| Check a receipt | The signer’s trusted public verification key |

[**Try the local signature exercise →**](practice.md) Change one digit in a receipt and compare the two OpenSSL verification results.
