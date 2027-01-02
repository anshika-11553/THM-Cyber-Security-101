# Task 2 · Common Use of Asymmetric Encryption

[Room index](README.md) · [Next → RSA](03-rsa.md)

How do I send a large PDF if the office and I have never agreed on a password?

## Sending an encrypted file

1. My software generates a fresh random symmetric key for the file.
2. It uses authenticated encryption to protect the PDF. This produces ciphertext and an authentication tag. The software also records the nonce needed for decryption.
3. It protects the file key for the office using the office’s verified public key.
4. I send the protected key, nonce, ciphertext and tag. The office recovers the file key with its private key and checks the tag during decryption.

This combination is called **hybrid encryption**. Symmetric encryption handles large amounts of data efficiently. Public-key cryptography handles getting the small secret to the intended recipient.

## What changes in a browser?

In a typical full TLS 1.3 handshake, the browser and server exchange temporary key shares, derive shared secrets and authenticate the server using its certificate and signature. They derive separate symmetric keys for each direction. The browser uses these to protect the upload.

The portal can read the PDF after TLS terminates. If I need only the office to read it even after storage, I need separate file protection.

**Revision question** · Would I send my private key along with the encrypted file? No. The office already has the private key it needs.

[Reference · TLS 1.3 handshake overview](https://www.rfc-editor.org/rfc/rfc8446#section-2)
