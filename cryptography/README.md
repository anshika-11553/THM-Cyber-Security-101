# Cryptography Basics

[← Cyber Security 101](../README.md) · [TryHackMe room](https://tryhackme.com/room/cryptographybasics)

| Task | Question I want to answer |
| --- | --- |
| [1. Introduction](#task-1-introduction) | What does a secure connection protect? |
| [2. Importance of Cryptography](#task-2-importance-of-cryptography) | What happens to a file during upload and storage? |
| [3. Plaintext to Ciphertext](#task-3-plaintext-to-ciphertext) | What changes when I encrypt a file? |
| [4. Historical Ciphers](#task-4-historical-ciphers) | How does a Caesar shift work? |
| [5. Types of Encryption](#task-5-types-of-encryption) | Who needs which key? |
| [6. Basic Math](#task-6-basic-math) | How do XOR and modulo work? |
| [7. Summary](#task-7-summary) | Can I explain the whole upload? |

**Next room · [Public Key Cryptography Basics](public-key-cryptography-basics/README.md)** — Follow the marksheet through key agreement, encryption and receipt verification across eight tasks.

## Task 1 Introduction

Imagine I upload my marksheet to a college portal over campus Wi-Fi. Three questions come up before I click **Submit**.

| Question | Security goal | How HTTPS helps |
| --- | --- | --- |
| Can someone on the network read my marks? | Confidentiality | TLS encrypts the file contents in transit. |
| Could someone change a grade on the way? | Integrity | TLS detects changes to protected data and rejects altered records. |
| Am I connected to the domain I intended to visit? | Authentication | My browser checks the server’s certificate against the domain and verifies proof of key possession. |

I still need to check the spelling of the domain. A different site can have a valid certificate for its own name.

### Quick check · What went wrong?

1. Someone on the network can read the marksheet during upload.
2. The portal receives an altered file and accepts it without detecting the change.
3. The browser cannot verify that the certificate belongs to the requested domain.

<details>
<summary>Match each observation to a security goal</summary>

1. **Confidentiality** — Someone outside the intended audience could read the file.
2. **Integrity** — The change went undetected.
3. **Authentication** — The server’s identity remains unverified. I would pause the upload and check the official portal address.

</details>

## Task 2 Importance of Cryptography

The same document needs protection in several places.

- **In transit** — HTTPS protects the upload between my browser and the server where TLS ends.
- **At rest** — Storage encryption protects the saved file on disk. I also need to account for backups.
- **When someone opens it** — The portal checks whether the signed-in user has permission to view that document.

**Cloud example** — Suppose a storage service decrypts files automatically for authorised reads. If the access policy grants the whole class read access, everyone in the class may receive a readable copy. I would check the access policy even if the encryption setting is enabled.

## Task 3 Plaintext to Ciphertext

A PDF counts as plaintext before encryption, even though it contains binary data. Here is the vocabulary I use when describing the upload.

| Term | Meaning in this example |
| --- | --- |
| Plaintext | The original PDF bytes |
| Cipher | The algorithm used to transform the data |
| Key | A value that controls the transformation |
| Ciphertext | The encrypted bytes |
| Decryption | Recovering the original bytes with the appropriate key |

For example, **AES-GCM** also uses a nonce and produces an authentication tag. The nonce must be unique for each encryption under the same key. The receiving application checks the tag before accepting the recovered document.

**What about Base64?** It converts bytes into text for transport. Anyone who has that text can decode it without a secret key.

### Three ways to represent the same PDF

| My goal | Operation | What I can do with the result |
| --- | --- | --- |
| Send the bytes through a text-only field | Base64 encoding | Decode the text to recover the PDF. |
| Keep a saved copy private | Authenticated encryption | Use the correct key and accompanying metadata to verify and recover the file. |
| Check a downloaded copy against a trusted reference | SHA-256 hashing | Hash the download and compare the two digests. |

**Practice** — My classmate sends a SHA-256 digest. Can I open it as a marksheet?

<details>
<summary>Check my answer</summary>

No. I still need the PDF. A digest helps me compare files. To trust the comparison, I also need to know where the reference digest came from.

</details>

## Task 4 Historical Ciphers

The Caesar cipher uses a fixed shift. With a shift of three, each letter moves three positions forward. After Z, counting continues from A.

| Original | C | L | O | U | D |
| --- | --- | --- | --- | --- | --- |
| Shifted | F | O | R | X | G |

The rule is the same for every letter. The shift amount is the key. This historical example makes the vocabulary concrete. For real documents I would use a maintained encryption library.

## Task 5 Types of Encryption

| Question | Symmetric encryption | Asymmetric encryption |
| --- | --- | --- |
| Which keys are involved? | One shared secret key for encryption and decryption | A public key and its matching private key |
| How would I send a private message? | Encrypt with a secret the recipient also has | Encrypt for the recipient using their public key |
| Who can decrypt it? | Anyone holding the shared key | The holder of the matching private key |
| Example | AES-GCM | RSA-OAEP |

**How they work together** — In a typical TLS 1.3 web connection, the browser verifies the server’s identity using its certificate and a signature. The two sides use key agreement to derive shared secrets. They then use symmetric encryption with authentication to protect the actual upload.

A **digital signature** serves a separate purpose. The signer uses a private key and others verify the signature with the corresponding public key. A signed document can still be readable.

### Who signs and who verifies?

Suppose the registrar issues a digitally signed marksheet and I send it to a recruiter.

1. The registrar signs the document using the college’s private signing key.
2. The recruiter obtains the corresponding public key from a trusted college source or a validated certificate.
3. The recruiter verifies the signature against the received document. A successful check links the signed content to that key.

**Can the recruiter correct a spelling mistake and keep the original signature valid for the edited content?**

<details>
<summary>Check my answer</summary>

No. The original signature covers the original content. I would ask the registrar to issue and sign a corrected copy. Verification also cannot tell me whether the registrar entered the right name in the first place.

</details>

## Task 6 Basic Math

### XOR

For each pair of bits, XOR gives 1 when the bits differ and 0 when they match.

| A | B | A XOR B |
| --- | --- | --- |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

For `1010 XOR 1100`, compare one column at a time. The middle two columns differ, so the result is `0110`. The leading zero keeps the answer four bits wide.

### Modulo

Modulo gives the remainder after division. For `31 mod 26`, one full group of 26 fits into 31, leaving **5**.

I can use this to explain alphabet wraparound. If A is 0 and Z is 25, shifting Z by three gives `(25 + 3) mod 26 = 2`. Position 2 is **C**.

<details>
<summary>Try it first — What are 1110 XOR 0101 and 55 mod 26?</summary>

- `1110 XOR 0101 = 1011`. Only the second pair from the left matches.
- `55 mod 26 = 3`. Two groups of 26 use 52, leaving 3.

</details>

### Check my arithmetic in Python

Before running this example in Python 3, I predict the four output bits and the remainder.

```python
left = 0b1010
right = 0b1100
result = left ^ right
groups, remainder = divmod(31, 26)

assert result == 0b0110
assert groups * 26 + remainder == 31
assert remainder == 31 % 26 == 5

print(f"{result:04b}")
print(groups, remainder)
```

<details>
<summary>See the output and how to read it</summary>

```text
0110
1 5
```

The format `04b` displays the integer 6 in binary with a leading zero. The second line means that 31 contains one complete group of 26 with five left over.

</details>

## Task 7 Summary

**Practice scenario** — The marksheet arrived over HTTPS and the portal encrypted it in storage. A classmate signed in with their own account and could still open my file. Which control would I check first?

<details>
<summary>Check my reasoning</summary>

I would start with **authorisation**. Signing in establishes who the classmate is. The application must also check whether that account can read this particular file. I would review the file’s sharing permissions and access log to see which account received access and when.

The upload could have stayed confidential in transit and encrypted on disk throughout this incident.

</details>
