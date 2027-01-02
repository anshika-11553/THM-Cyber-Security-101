# Task 1 · Introduction

[Room index](README.md) · [Next → Hybrid encryption](02-hybrid.md)

I want to send my marksheet to the college office. I need to answer two separate questions. Who can read the file? How can the office tell who signed it?

| My goal | Key used first | Key used afterwards |
| --- | --- | --- |
| Keep the file private for the office | I encrypt for the office using its public encryption key | The office decrypts with its private key |
| Let the office check my signature | I sign with my private signing key | The office verifies with my public verification key |

A **key pair** contains two mathematically related keys. I can share the public part. I keep the private part under my control. Different algorithms and key settings support different operations.

## How do I know whose key I have?

A public key can travel openly, but someone could send me a different key labelled “College Office”. A fingerprint is a compact identifier derived from the key. I compare the complete fingerprint against one the office provides through a separate trusted channel.

**Quick check** · If I encrypt a document for the office, does that identify me?

<details><summary>My answer</summary>

Anyone with the office’s public key can do that. The office needs separate evidence of the sender, such as a signature checked against a key it already associates with me.

</details>
