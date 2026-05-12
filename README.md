# 🔐 Encrypted Password Security Project

This project demonstrates secure password handling using industry-standard tools on macOS. It includes strong password generation, hashing, encryption, and secure file management — all skills used by IT Security Administrators.

---

## 1. Generate a Strong Password

I created a high-entropy password using OpenSSL:

openssl rand -base64 16

This produces a random, secure password suitable for encryption or credential storage.

---

## 2. Hash the Password (One-Way Protection)

I hashed the password using SHA-256:

echo -n "MyPassword123!" | shasum -a 256

Hashing is one-way — it cannot be reversed. This is how systems store passwords securely.

---

## 3. Save the Password to a File

echo "MyPassword123!" > password.txt

This creates a plain-text file that will be encrypted in the next step.

---

## 4. Encrypt the Password File (Two-Way Protection)

I encrypted the file using GPG symmetric encryption:

gpg -c password.txt

This creates:

- password.txt.gpg → encrypted file
- password.txt → original file (can be deleted for security)

Only someone with the correct passphrase can decrypt the .gpg file.

---

## 5. Decrypt the File (Verification)

To verify encryption, I decrypted the file:

gpg password.txt.gpg

This confirms the encryption process works correctly.

---

## What This Project Demonstrates

- Secure password generation
- Understanding of hashing vs encryption
- Use of OpenSSL and GPG
- Command-line security skills
- Real-world IT security workflows
- Proper credential handling

---

## Project Files

password.txt  
password.txt.gpg  
README.md  

These files make up the complete encrypted password project.

---

## Presentation Summary

“This project demonstrates secure password handling. I generated a strong password, hashed it using SHA‑256, and encrypted the file using GPG symmetric encryption. The .gpg file can only be decrypted with the correct passphrase. This shows I understand encryption, hashing, and secure credential workflows used in IT environments.”
