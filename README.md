# Symmetric Cryptography with AES-256-CBC

<p align="center">
  <strong>AES-256 Key Generation, Out-of-Band Transfer via SCP, NTFS Access Controls, and OpenSSL Operations</strong>
</p>

---

## Objective

The objective of this lab was to implement the full lifecycle of **symmetric cryptography** using **AES-256-CBC** and **OpenSSL** across two Windows Server 2022 systems.

The workflow included generating a cryptographically random 256-bit key, hardening local access controls, transferring the key out-of-band via SCP/SSH, encrypting a plaintext file, transmitting the ciphertext over email, and decrypting and verifying the recovered message on the recipient's system.

## Skills Demonstrated

- Symmetric cryptography (AES-256-CBC)
- Cryptographically random key generation with OpenSSL (`rand`)
- Hexadecimal inspection of binary keys and ciphertext (`Format-Hex`)
- Windows NTFS access control hardening using `icacls` (disabling inheritance and least-privilege permissions)
- Out-of-band key transfer using SSH and SCP
- Secure email attachment transmission in Mozilla Thunderbird
- OpenSSL file encryption, decryption, and size/content verification

## Lab Environment

| Component | Details |
|---|---|
| Sender Workstation | `ZYWIN01` (Windows Server 2022 — Bob) |
| Recipient Workstation | `ZYWIN02` (Windows Server 2022 — Alice, `Alice@mycompany.com`) |
| Encryption Algorithm | AES-256-CBC |
| Key File | `C:\ProgramData\EncryptionKeys\secret.key` (32 bytes / 256-bit) |
| Target File | `plaintext.txt` → `encrypted.enc` → `decrypted.txt` |

## Tools Used

| Tool | Purpose |
|---|---|
| **OpenSSL** | Generated the 32-byte random key and performed AES-256-CBC encryption and decryption |
| **Windows PowerShell** | Navigated directories, ran OpenSSL/SSH/SCP/`icacls` commands, and inspected hex output |
| **SSH / SCP** | Created the remote key directory, transferred `secret.key` out-of-band, and set remote ACLs |
| **`icacls`** | Disabled permission inheritance and configured read-only (`R`) access for Bob and Alice |
| **Mozilla Thunderbird** | Transmitted and received the encrypted file (`encrypted.enc`) |

## Scenario

In this lab, two users—**Bob** and **Alice**—implemented symmetric cryptographic controls to securely transfer a file between `ZYWIN01` and `ZYWIN02`. To protect the shared key from interception, key exchange was performed out-of-band via SCP rather than over email.

My responsibilities were to:

1. Generate a 256-bit AES key (`secret.key`) on `ZYWIN01` and restrict access permissions.
2. Transfer `secret.key` securely to `ZYWIN02` using SCP and set remote permissions via SSH.
3. Encrypt `plaintext.txt` using AES-256 in CBC mode and verify the ciphertext.
4. Email `encrypted.enc` from Bob to Alice using Thunderbird.
5. Decrypt `encrypted.enc` on `ZYWIN02` using the shared key and verify the recovered message.

---

## Hands-On Walkthrough

### Part 1: Generate a 256-Bit AES Key Using OpenSSL

On `ZYWIN01`, I opened PowerShell, created a system-controlled directory at `C:\ProgramData\EncryptionKeys`, and generated a 32-byte (256-bit) random binary key named `secret.key`:

```powershell
cd C:\ProgramData
mkdir EncryptionKeys
cd C:\ProgramData\EncryptionKeys
openssl rand -out secret.key 32
```

I inspected the key in hexadecimal format, disabled permission inheritance from the parent directory, and granted **Bob** read-only (`R`) access:

```powershell
Get-Content -Encoding Byte secret.key | Format-Hex
icacls secret.key /inheritance:d
icacls secret.key /grant:r "Bob:(R)"
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/5c53af39-a501-4ced-b270-fe25f0861e04" width="350" alt="image" />
  <img src="https://github.com/user-attachments/assets/1f89637d-06d3-41ea-9e00-8b4104ecca2d" width="350" alt="image" />
</p>

---

### Part 2: Securely Transfer the AES Key Using Out-of-Band Communication

To avoid sending the shared key over the same email channel as the encrypted file, I created the destination folder on `ZYWIN02` over SSH, transferred `secret.key` with SCP, and granted **Alice** read-only (`R`) permissions remotely:

```powershell
ssh administrator@zywin02 "powershell -Command New-Item -Path 'C:\ProgramData\EncryptionKeys' -ItemType Directory"
scp C:\ProgramData\EncryptionKeys\secret.key administrator@zywin02:C:\ProgramData\EncryptionKeys\
ssh administrator@zywin02 "icacls C:\\ProgramData\\EncryptionKeys\\secret.key /grant:r Alice:(R)"
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/2dd63d27-305b-49b1-b768-db6e577c10a3" width="550" alt="image" />
</p>

---

### Part 3: Encrypt a File Using AES-256 in CBC Mode

In `C:\Users\Bob\Documents`, I created `plaintext.txt` and encrypted it with `secret.key` using AES-256-CBC:

```powershell
echo "This is a secret message" > plaintext.txt
openssl enc -aes-256-cbc -in plaintext.txt -out encrypted.enc -kfile C:\ProgramData\EncryptionKeys\secret.key
```

I compared file sizes (`encrypted.enc` is larger due to the 128-bit IV and block padding) and inspected the ciphertext in hex to confirm it was unreadable:

```powershell
dir plaintext.txt, encrypted.enc
Get-Content -Encoding Byte encrypted.enc | Format-Hex
```

<p align="center">
  <img src="https://github.com/user-attachments/assets/dbfa135e-a86e-448a-b7c2-2b7d4a60f179" width="350" alt="image" />
  <img src="https://github.com/user-attachments/assets/8b7db8ef-9773-4b47-ad6b-aa7e392118db" width="350" alt="image" />
</p>

---

### Part 4: Email the Encrypted File to the Recipient

I opened Thunderbird on `ZYWIN01`, composed a message to `Alice@mycompany.com`, attached `C:\Users\Bob\Documents\encrypted.enc`, and sent it.

<p align="center">
  <img src="https://github.com/user-attachments/assets/36f12320-e5ed-4708-bab1-d8a032c6aca1" width="550" alt="image" />
</p>

---

### Part 5: Decrypt the File on the Recipient's System

On `ZYWIN02`, I opened Thunderbird, opened Bob's email, and saved the `encrypted.enc` attachment into `C:\Users\Alice\Documents`.

<p align="center">
  <img src="https://github.com/user-attachments/assets/8417acda-d37a-4c6a-a6ad-15693cf4d4f1" width="550" alt="image" />
</p>

In PowerShell on `ZYWIN02`, I navigated to `C:\Users\Alice\Documents`, decrypted `encrypted.enc` using the transferred `secret.key`, and viewed the recovered plaintext:

```powershell
cd C:\Users\Alice\Documents
openssl enc -d -aes-256-cbc -in encrypted.enc -out decrypted.txt -kfile C:\ProgramData\EncryptionKeys\secret.key
type decrypted.txt
```

<img width="932" height="798" alt="image" src="https://github.com/user-attachments/assets/090f2238-cb06-415b-b979-9513e49b523e" />

## Key Takeaways

- Storing symmetric keys in a system-controlled directory (`C:\ProgramData\EncryptionKeys`), disabling permission inheritance, and granting least-privilege read-only (`R`) access protects key confidentiality and integrity.
- Transferring the shared key out-of-band via SCP separates key distribution from email transmission, reducing the risk of both the key and ciphertext being intercepted together.
- AES-256-CBC increases output file size because of the initialization vector (IV) and block padding, ensuring identical plaintext blocks do not produce identical ciphertext.

## Conclusion

This lab demonstrated the complete symmetric encryption lifecycle using OpenSSL, SSH/SCP, and Windows NTFS permissions. Combining strong AES-256-CBC encryption with out-of-band key transfer and restricted key access ensures file confidentiality even when transmitted over an untrusted channel such as email.

---

> **Note:** This repository documents work completed in an authorized educational lab environment. All usernames, email addresses, and sample files shown are fictional and used strictly for cybersecurity training.
