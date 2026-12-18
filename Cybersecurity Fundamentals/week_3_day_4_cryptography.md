# Week 3 -- Day 4 (Thursday): Cryptography

## 1. Introduction to Cryptography

**Cryptography** is the practice of protecting information by
transforming it so that only authorized parties can read or verify it.

### Basic terms

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  **Plaintext**                       The original, readable message or
                                      data before encryption.

  **Ciphertext**                      The result of encryption. It is
                                      generally unintelligible without
                                      the required key.

  **Encryption**                      The process of converting plaintext
                                      into ciphertext using an algorithm
                                      and a key.

  **Decryption**                      The process of converting
                                      ciphertext back into plaintext
                                      using the appropriate key.

  **Cryptanalysis**                   The study of analyzing and
                                      attempting to break cryptographic
                                      systems.
  -----------------------------------------------------------------------

> Note: Ciphertext is not necessarily random-looking binary data; it may
> be represented using printable characters. Its defining feature is
> that it is encrypted, not that it is impossible to display as text.

## 2. Transport Layer Security (TLS)

**TLS (Transport Layer Security)** is a protocol that protects data sent
over a network. It provides encryption, integrity, and authentication
(when certificates are used).

TLS uses both asymmetric and symmetric cryptography:

1.  Asymmetric cryptography helps authenticate the server and establish
    shared session keys.
2.  Symmetric cryptography then protects the application data exchanged
    during the session.

TLS is commonly used to secure HTTPS connections.

## 3. Symmetric-Key Cryptography

Symmetric cryptography uses **one shared secret key** for encryption and
decryption.

-   The sender and receiver must both have the secret key.
-   The key must be shared securely.
-   It is generally efficient for encrypting large amounts of data.

### Examples

  -----------------------------------------------------------------------
  Algorithm / Standard    Category                Notes
  ----------------------- ----------------------- -----------------------
  **AES**                 Symmetric encryption    Modern, widely used
                                                  encryption standard.

  **DES**                 Symmetric encryption    Outdated; its 56-bit
                                                  key is too small for
                                                  modern security.

  **Blowfish**            Symmetric encryption    Older block cipher; use
                                                  modern alternatives for
                                                  new systems.
  -----------------------------------------------------------------------

### Important distinction: Hashing is not encryption

The following are **hash functions or password-hashing-related
algorithms**, not symmetric encryption algorithms:

-   **MD5** -- An outdated hash function; unsuitable for
    security-sensitive use.
-   **SHA family** -- Hash functions (for example, SHA-256). Hashing is
    not reversible decryption.
-   **LM Hash** -- A legacy Windows password-h hashing scheme; insecure
    and obsolete.

A cryptographic hash is designed to produce a fixed-size digest. It does
not use a decryption key to recover the original input.

## 4. Asymmetric-Key Cryptography

Asymmetric cryptography uses a **pair of mathematically related keys**:

-   **Public key:** Can be shared with others.
-   **Private key:** Must be kept secret by its owner.

The keys have different roles depending on the operation.

### Encryption for confidentiality

1.  The sender encrypts a message using the recipient's public key.
2.  The recipient decrypts it using the matching private key.

Only the holder of the matching private key should be able to decrypt
the message.

### Digital signatures

Digital signatures use the private key to sign data. Other parties use
the corresponding public key to verify the signature. This helps
establish authenticity and integrity.

> Important: A public key does not always encrypt and a private key does
> not always decrypt. Digital signatures use the key pair for a
> different purpose.

### Key pairs

A key pair is generated together and is mathematically linked. Different
key pairs can be generated for different users or systems.

## 5. Public Key Infrastructure (PKI) and Certificate Authorities (CAs)

### Public Key Infrastructure (PKI)

**PKI** is the overall system of policies, roles, processes, hardware,
software, and digital certificates used to manage public-key
cryptography.

PKI supports the creation, distribution, validation, renewal, and
revocation of certificates.

### Certificate Authority (CA)

A **Certificate Authority** is a trusted organization or service that
issues and digitally signs certificates to help verify the identity
associated with a public key.

A digital certificate commonly contains:

-   The identity of the certificate holder (such as a website domain).
-   The holder's public key.
-   The certificate issuer (CA).
-   Validity dates.
-   The CA's digital signature.

> Correction: Certificates are not normally described as a "public
> certificate and private certificate." A digital certificate contains a
> public key and identity information. The corresponding private key is
> kept secret by its owner and is not included in the certificate.

## 6. Key Size and Cryptographic Strength

Key size is commonly measured in **bits**. In general, a larger key size
can make a brute-force search more difficult, but security also depends
on the algorithm, its implementation, and how keys are managed.

Examples of key sizes include 128-bit, 192-bit, and 256-bit AES keys.

-   AES supports 128-, 192-, and 256-bit keys.
-   DES uses an insecure 56-bit effective key.
-   Simply increasing a number of bits does not make every algorithm
    secure.
-   Hash-output size and encryption-key size are different concepts.

## 7. Tool Mentioned in Class: John the Ripper

The tool written in the notes as **"JHON"** may refer to **John the
Ripper**.

John the Ripper is a password-auditing and password-recovery tool.
Security professionals can use it in authorized assessments to test the
strength of password hashes.

Use it only on password hashes you own or are explicitly authorized to
assess.

## 8. Terms to Confirm from the Class Notes

The original notes also contain:

-   `PTP`
-   `LTTP`

Their intended meanings are unclear from the notes. Confirm the
spellings and context with the instructor before adding definitions.

## 9. Quick Revision

-   **Plaintext:** Original readable data.
-   **Ciphertext:** Encrypted data.
-   **Symmetric cryptography:** One shared secret key for encryption and
    decryption.
-   **Asymmetric cryptography:** A public/private key pair.
-   **Cryptanalysis:** Analysis of cryptographic systems and their
    weaknesses.
-   **Hashing:** One-way transformation; not encryption.
-   **TLS:** Protects data in transit and uses both asymmetric and
    symmetric cryptography.
-   **PKI:** Framework for managing public keys and digital
    certificates.
-   **CA:** Trusted entity that issues and signs digital certificates.
-   **John the Ripper:** Password-auditing tool.
