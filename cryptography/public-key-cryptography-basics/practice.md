# Practice · Does one digit change the result?

[Room index](README.md) · [RSA](03-rsa.md) · [Digital signatures](06-signatures.md)

I sign a sample receipt once and try the same signature against two files. The only difference is the last digit of the receipt number.

**Requirements** · Bash and OpenSSL 3. I run the whole block together. It creates a temporary folder with a disposable, unencrypted practice key and removes that folder on exit. I never use this key for real data.

```bash
(
  set -eu
  work=$(mktemp -d)
  trap 'rm -rf -- "$work"' EXIT
  cd "$work"
  openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out private.pem
  openssl pkey -in private.pem -pubout -out public.pem
  printf 'Receipt 104\n' > receipt.txt
  openssl dgst -sha256 -sign private.pem -sigopt rsa_padding_mode:pss \
    -out receipt.sig receipt.txt
  verify_receipt() {
    openssl dgst -sha256 -verify public.pem -sigopt rsa_padding_mode:pss \
      -signature receipt.sig "$1"
  }
  verify_receipt receipt.txt
  printf 'Receipt 105\n' > edited.txt
  if verify_receipt edited.txt; then
    echo 'Unexpected verification success'
    exit 1
  else
    echo 'The edited receipt failed verification.'
  fi
)
```

| Input | Expected output | Why |
| --- | --- | --- |
| Receipt 104 | Verified OK | The original bytes match the signature. |
| Receipt 105 | Verification failure | The signature was made for a different message. |

OpenSSL may print key generation progress and diagnostic lines for the second check. I look for both results in order. A missing file or unsupported option would be a setup error.

**What I learned** · Both files are readable. The signature protects integrity and ties the original to the key. I generated the key myself, so this exercise cannot establish the identity of a real college office.
