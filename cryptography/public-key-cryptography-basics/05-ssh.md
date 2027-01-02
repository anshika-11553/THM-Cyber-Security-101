# Task 5 · SSH

[Room index](README.md) · [Next → Signatures and certificates](06-signatures.md)

When I connect to a cloud VM over Secure Shell, two identity checks happen in opposite directions.

| Question | What I check |
| --- | --- |
| Is this my VM? | The server proves possession of its host key. My client checks that key against a trusted record. |
| Am I allowed to sign in as this user? | My client signs session-specific data. The server checks the signature against a public key authorised for that account. |

## My first connection

I get the expected host fingerprint from the VM console or administrator through a trusted channel. I compare it with the first connection prompt before accepting. OpenSSH usually stores the host key in `~/.ssh/known_hosts`.

If the host key changes later, I pause and confirm whether the VM was rebuilt or the key was rotated. I verify the replacement fingerprint before updating the saved record.

## My user key pair

In Bash with OpenSSH, I can create a dedicated key under a fresh filename. I choose a passphrase and decline any overwrite prompt.

```bash
mkdir -p ~/.ssh
ssh-keygen -t ed25519 -f ~/.ssh/thm_study -C "study-vm"
ssh-keygen -lf ~/.ssh/thm_study.pub
```

- **thm_study** stays private on my device. A passphrase protects the saved key.
- **thm_study.pub** is the public key I can register for my account on the VM, commonly in the remote user's `~/.ssh/authorized_keys`.
- **ssh -i ~/.ssh/thm_study student@vm.example** selects my identity. I replace the example account and host with my own.

The fingerprint printed above identifies **my user key**. The first connection prompt shows the **server host key**. I expect those fingerprints to differ.

[Reference · OpenSSH manual](https://man.openbsd.org/ssh)
