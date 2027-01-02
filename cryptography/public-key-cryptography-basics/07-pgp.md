# Task 7 · PGP and GPG

[Room index](README.md) · [Next → Conclusion](08-conclusion.md) · [Local practice](practice.md)

**PGP** stands for Pretty Good Privacy. **OpenPGP** is the standard for interoperable message and key formats. **GnuPG** is an implementation I can use through the **gpg** command.

## Sending a private document

I ask the office for its public key and confirm the full fingerprint separately. Before using a real document, I practise with a sample file.

```bash
gpg --show-keys --fingerprint office-public.asc
gpg --import office-public.asc
gpg --list-keys
```

Once I verify the fingerprint, I replace OFFICE_FINGERPRINT below with the actual value. GPG uses a symmetric session key for the file and protects that key for the recipient.

```bash
gpg --output marksheet.pdf.gpg --encrypt --recipient OFFICE_FINGERPRINT marksheet.pdf
```

The office uses its corresponding secret key to decrypt the file.

```bash
gpg --output received.pdf --decrypt marksheet.pdf.gpg
```

If I encrypt only to the office, my own secret key cannot open that copy. I can add my own public encryption key as a second recipient if I need access later.

## Checking a detached signature

A detached signature is a separate file. I keep the original bytes unchanged and give GPG both filenames, signature first.

```bash
gpg --verify receipt.pdf.sig receipt.pdf
```

A **good signature** tells me the bytes verify under the displayed key. I still check the signer’s fingerprint. A **bad signature** means the check failed. A **missing public key** means I lack the key needed to check it.

[Reference · GnuPG commands](https://gnupg.org/documentation/manuals/gnupg/Operational-GPG-Commands.html)
