# Task 8 · Conclusion

[Room index](README.md) · [Local practice →](practice.md)

## My marksheet from upload to receipt

I check the college domain before opening the upload page. My browser validates the certificate and verifies the server’s handshake signature. In a typical fresh ECDHE handshake, both sides derive traffic keys from a shared secret. Symmetric encryption protects the PDF in transit.

If the upload service should store only an encrypted copy, I encrypt the file for the office first. The office can then decrypt it and sign a receipt. I verify that signature using the office’s trusted public key.

When an administrator logs in to maintain the portal, SSH checks the VM’s host identity and authenticates the administrator separately.

## Can I diagnose the problem?

| Observation | My first check |
| --- | --- |
| A portal has a valid certificate but the URL looks odd | Compare the exact domain with the college’s official address. |
| A VM asks me to accept a changed host key | Verify the new host fingerprint with the administrator. |
| GPG says the signature is good but the key is unfamiliar | Confirm the signer’s fingerprint independently. |
| I cannot decrypt a file I sent | Check which recipients I selected. |
| A classmate can download my PDF after signing in | Review the portal’s per-file access controls. |

<details><summary>Which keys can leave my laptop?</summary>

I can publish my public key and fingerprint. I keep my private keys and passphrases out of chats, screenshots and Git. For a signed document, I can share the signature with the intended verifier. The document itself still needs appropriate privacy controls.

</details>
