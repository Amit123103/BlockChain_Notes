# UNIT II – Symmetric Cryptography & Public Key Cryptography (Complete Notes)

---

# UNIT II: Cryptography in Blockchain

Cryptography is the **science of securing information** using mathematical algorithms so that only authorized people can access or verify the data.

In blockchain, cryptography provides:

* 🔒 Security
* 🔑 Privacy
* ✅ Data Integrity
* 👤 Authentication
* 💰 Secure Transactions

---

# 1. What is Cryptography?

![Image](https://images.openai.com/static-rsc-4/WT5-2sfc3nJwgLNTcMXqWfWn7Nm-2Oryy2yL69zK8klqRALPRZCOghLg2h5a_o5rfU5ZcE8ydPDnLSrktTpNyDydfXN1rwIo4Y5BReyNEOLNllRN9DPE0DMFhHoxBZmjMRnPLmkD0IKenMHB-wUK6mso17pt6zuBNDTybdOK_K0ngRyj5xAaPzRW6uHwTMtX?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/JzTtEMPezHdQnEAQ9OMZK2z9RbvaXiR22S0iNvnqEXKz1Ds-w6GfC2t2UkrdPTNDvm36Nx2wVcN3xNYUz07wucH6Lq8vo4JDYZDC5LJkBqHhyRlPm0jtplxteLZNJlwC7qMYrEjz9TfnI2KbUNAoqbfQBdzOtkN9UuTnOcTJ6vHN94xZ_wPJylCMdb54xuo4?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/gCNrHTXqeqanMl2TFGjBurpm5zGNSkFjoC-YhJwneGVzA2Pv21MjQDkrtTGPjo7kIBaaIAhme2BD-u9O9cz789PlKoiVxc0Fx_tl-YUhQOfua6UGAcAg8LvB_71WciAJOet8Rpxb3IaUu5D7Odhtsefb6bMfbk4eRZsUz3RoI_PrSl5i6oBul_U4hoPGRiAN?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/lNclgw1tHzlT_w5oBR9v4FoWZDmNIoUMvoGga2x8AnB79HsnG9FNghC8B9ibh-aCWc9y24jxchOsPjeyh9A8u-60itzZyhP03oa09VdehpE7EH5_T_t78yolb8EPdf3fLP-2aTZUPsqXysTYd0THVFC6O8hl7iWXzw0cOyy8pwn-VRkCzVDFNZ-gnRzDVMii?purpose=fullsize)

Cryptography is the process of converting readable data (**Plain Text**) into unreadable data (**Cipher Text**) using mathematical algorithms.

### Basic Flow

```
Plain Text
      │
      ▼
 Encryption
      │
      ▼
 Cipher Text
      │
      ▼
 Decryption
      │
      ▼
 Plain Text
```

Example

Original Message

```
Hello Amit
```

After Encryption

```
A9#xT8!LmQ
```

After Decryption

```
Hello Amit
```

Only the correct key can decrypt the encrypted message.

---

# Why do we need Cryptography?

Without cryptography

```
A -----> Hacker -----> B

Hacker can read data
```

With cryptography

```
A

↓

Encrypt

↓

Random unreadable text

↓

Internet

↓

Decrypt

↓

B
```

Even if hackers intercept the data, they cannot understand it.

---

# Types of Cryptography

There are mainly two types

```
Cryptography

│

├── Symmetric Key Cryptography

└── Public Key Cryptography
```

---

# Symmetric Cryptography

![Image](https://images.openai.com/static-rsc-4/mHMAOoAYqo76wrQcb51mTbyLjUIg5BYmgrAqOuvjgR1dLSYxdeLn6QM5CeUdnWVY6nQe1n3efsYHIAgPve3xr6C_heNPtsV6ruobkXSTrSLBEYuYBkGrW-918ea29hRCmkCEeBM52uJlEnD7Zq8djs818Zv8j_a0oDCM9NWaAkhB8VvfWaj11BaHG0UFj3-G?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/20uOuE6kuRek6TbcsMy9UPyhQXNjGKL_ifbaMA9dwW0TqiLx0NfLbove5FDKOLI30qEsvYoEZPLCa1r8XQaFB4wxyqIZNAXn3CeSKfYOmvIR_92KIltiB9uf9Q7i2Dg8NckElqW16elgILuqjM-gmX2GfV3JYGs8DOfPGRGdMrU5GUENT2uyTIAYH8M_ZBFM?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/YYo740a5_THD-XHVfYv0SrTcT4dca9JMxE5J3Pt4UKjbQ_hSYEqO2XlaiqLU89tcnQmjhK6Q_KMOcQ3nKbtuVHg0Ahs6G-9zJQGF4hwNe0BLO_QZvWVVrELYLCtf7_vjFAabiO-89mytd-JkJKlwuIpdQ1kwxzcvIAmf8eIrq6EMzlueyc7-5dV0CxtcyzSi?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/y_-AiOVOS2n7GtQ7qulYGuR6qlecUGZTuyzvnFV91jjQF-kiKIYvAKN2vLcvbQkWP8GOqhrc25oIVnHg3fU-aV6GCeQEEnJJeXKTR1wd54OY0uuYqRng-HrrzhLYQyH4NO2VXNI2EQpewreLBGItIIB464Of72mn8jTgz5Brlgiz6LH6c4w5aP9JF3AC7zBj?purpose=fullsize)

Also called

* Secret Key Cryptography
* Private Key Cryptography

Definition

The same key is used for both

* Encryption
* Decryption

Diagram

```
          Secret Key

              🔑

Sender ---------------- Receiver

      Encrypt

           ↓

     Cipher Text

           ↓

      Decrypt

           ↓

      Original Message
```

Formula

```
Cipher Text

=

Encrypt(Plain Text, Secret Key)

Plain Text

=

Decrypt(Cipher Text, Secret Key)
```

---

# Real-Life Example

ZIP Password

```
MyFiles.zip

Password

12345
```

You need the same password

To lock

AND

To unlock

Exactly like symmetric encryption.

---

# Example

Suppose

```
Message

Hello
```

Secret Key

```
abc123
```

Encryption

```
Hello

↓

Encryption Algorithm

↓

Secret Key abc123

↓

QW89@!#
```

Decryption

```
QW89@!#

↓

Same Key abc123

↓

Hello
```

---

# Advantages of Symmetric Encryption

### 1. Fast

Encryption is very quick.

Suitable for

* Videos
* Files
* Databases

---

### 2. Low Computation

Requires less CPU power.

Consumes less memory.

---

### 3. Efficient

Can encrypt GBs of data quickly.

---

### 4. Used Everywhere

Examples

* WiFi
* VPN
* SSL
* Banking

---

# Disadvantages

## Key Sharing Problem

This is the biggest problem.

Suppose

Alice wants to send data to Bob.

```
Alice ---- Internet ---- Bob
```

Before communication,

Alice must send the secret key.

If hacker steals the key

```
Alice

↓

Secret Key

↓

Hacker

↓

Bob
```

Now hacker can decrypt every message.

This is called

**Key Distribution Problem**

---

# Symmetric Algorithms

Popular algorithms

* AES
* DES
* Triple DES
* Blowfish
* Twofish
* RC4 (old)

AES is the most popular.

---

# AES (Advanced Encryption Standard)

![Image](https://images.openai.com/static-rsc-4/P5HC05czOdcLZs6UTb-nsdEUXmYzBoJ9mTRlxux9Yw0JXxIUjJsFsZhj2KSQICly4ssv1q9bbLw3EWJ8BlLoGKABbcIxHSeF6LhdB3F-0KCjmpXalO5b4rBkymI-4V8mL2CIJG8H6sjN9cOLHnnAuMqtFkwD_uPWJaDrTc-BFN-_6VDOPYVY1wXQyqodMyg7?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/q1EDEVdNxULcQe2jsCBfX5xlZHaXlgM6BCM0P73TV8aqE8B8RBP4ehjpD-sQCrdQ_BMNsxmmdq1QH4lj5uh2s7za42yoZNNZ_4JOyLpc0yEx0Lz7WJMtQljhC1oB95iQhitlgEJnR5XnflEBcHmKnPFAqgcKKbCbvNNID4wfjaPhwaNxvpmTlEc66SxFfZdL?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/65hHJa1eqznKhqOf5ZnbZcz-TOTKg7dlcwYHfzW_LeGdOp5M67t4Mry4rO7OmBipSwSyGMknTYptVMXzYEhaG2LdsngZGWKDzqeiUy6tuDw_gfZugguLbHj3zPAecsDP-tYFlgHp09o3ilI3VwOjFODAtoxpLBlRhdlk9L2h8AKW_O3gtN6TRYEEp4k6ZmS1?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/3SWcsJVQ7hgdUTXNZpFBrA_23Wqp_DKKVqslzkpFsImmedg2U9R-gKLcFzVKGS1-0nSZlSuzxLH1kEVXIT6uVVZGFVw6lqTP4NH1e1bHHTFOMPWGOwB99mPNwGNyvMC0X0dIBB1Pg9JLNNqc6Ch_lqOBiWqhiUzqiLtcPVHjUWoQifKfwbOARBkoz5EOX_Ny?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/jHVoj5fmROEMBQjXxL1EWzwCGSkep99J-hkliZLUC9oygQKqpqdz7sgd-xKn9oVD4YECkm11KJuhxo0zQ5jAs4vvykg4WQ8qSFkfsncyIM4nX7tu6-QVMUflsD7YgnsK7OfLppv6NcFHWR_q7okkhifdNMe6yZzCBku1W66VD8U_-vu2rGOHMralEAH_Myxe?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/ySSU1zNhTgRVO2oZ0SYdpXL0dA2UQ2Q3t-60PQlfhDv4Kwd-aEOykkHLTSwe3UmkK0D-7pXyt0GqnmO5XOfVPFTOUKpGUmouMhmbuZ24o4QXpysbALzIOawfhrcjZKfeR_PUBi-K5zvVFyEf2muLBBUjuu5DQQWxwgJHOjoQE_4aucRxBnqqhPAoV8o0wyFw?purpose=fullsize)

AES stands for

Advanced Encryption Standard.

Developed by

NIST (USA)

Adopted in

2001

Today it is the world's most secure symmetric encryption algorithm.

---

# AES Key Sizes

AES supports

```
AES-128

128-bit key

AES-192

192-bit key

AES-256

256-bit key
```

Larger key

↓

More security

↓

Slightly slower

---

# AES Working

```
Plain Text

↓

Substitution

↓

Shift Rows

↓

Mix Columns

↓

Add Round Key

↓

Cipher Text
```

AES repeats these rounds several times.

---

# AES Rounds

| Key Size | Number of Rounds |
| -------- | ---------------- |
| 128-bit  | 10               |
| 192-bit  | 12               |
| 256-bit  | 14               |

---

# Where AES is Used?

* Online Banking
* Military
* WhatsApp
* Google Drive
* OneDrive
* Cloud Storage
* VPN
* WiFi WPA2
* SSL/TLS

---

# Cryptographic Primitives

![Image](https://images.openai.com/static-rsc-4/T7Fu9cdEzzaaukEc1_GuayoHwk9gZotAqBrZSOg-LAK7sO7Sud40lSZuRe58_xYl3kxyD_o5Jih6kifiJ3eKv6l8FqOafUt2BjE8gCTyz2FlHexLrYf_2_EJ810LvjPb18-359A4CKDkSZYN-OqrGn9kuIUQ-BzyEDHfSUgOO84e0O3dehmwBBMA7CIt_0xQ?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/vb7ogXBRBSgdxHB17vP_dQHyhzXeY0qr3eeCtPcZy8ImTOR763xDGo74rqYYOqeHfXUBlXGWLmPZqvHRySja8rhbtW5Ce3-fvxi-xynG9lGUB7iGEO1Sjhc4oIH7FF3O1H5BPT6zG7WJL7tVpLzHbpgolJZhHHvC00-elWw-BfV_1lZEn7MrprMH2Fl7L1b7?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/_1yzKVDFlE1tbSCQ3Rhpvx4b1iLo948eb-J0bZMibJ9FP9VOrxv9pWgcFeUxcsrePTC9EIrSgUKRciVzh0e4HUnRD_Y-HGK4NCu1DK3XkXotsyxE0fsdXMYNjyuqAubBiLbFAe3bZjig-VA2wydAnBDKhhZ3WFPpGSBuDMu2IwcFZQ6zanqwns7n9yGWq27e?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/DvB_jDmAQ1P9hQ839XaxJ7rM0-8e6Heco5kkG7P6gZARXnloCSshO_iPltNyb9gu1mAsBTeZ50f7Nb8ean3td8wTzCCLEAgPYpel-9pYlg84EQaoIil3YGJ7dTp_6vAaDnv1Cyj102sp5vOYEKsQpZRAir7nksweHwKD_CY8GBg3GAHD792LuMBSiOsQoFbV?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/XaGYckhWaBVxtJRmzkj4X5E-YFcukUPe7OTgCbTWv0iRCyhfZS2Y8jEvxuS-tjHBFXOhuuzWaeV3uYqYZVeTlNpYHBPfkVGUP_RmKm8UIVicO_e63lrxhpFrWbGSZzeR9sHzmgjOziluqY__3skGLghr5TeyGl0H8LvcEX4RAlQFQIZhDVLsKzb8_YYvABcL?purpose=fullsize)

Cryptographic primitives are the **basic building blocks** used to create secure systems like blockchain.

```
Cryptographic Primitives

│

├── Hash Function

├── Encryption

├── Digital Signature

├── Random Numbers

└── MAC
```

---

# 1. Hash Function

Purpose

Convert data into a fixed-size value called a **hash**.

Example

```
Input

Hello

↓

SHA-256

↓

2CF24DBA5...
```

Characteristics

* Fixed output length
* One-way (cannot reverse)
* Fast
* Same input → Same output
* Tiny input change → Completely different output

Blockchain uses hash functions for

* Block hashing
* Password storage
* Mining
* Integrity verification

---

# 2. Encryption

Purpose

Protect confidentiality.

```
Original Data

↓

Encrypt

↓

Cipher Text

↓

Decrypt

↓

Original Data
```

Only authorized users with the correct key can read the data.

---

# 3. Digital Signature

Purpose

Verify who sent the data and ensure it was not changed.

```
Message

↓

Private Key

↓

Digital Signature

↓

Receiver

↓

Public Key

↓

Verified
```

Provides

* Authentication
* Integrity
* Non-repudiation

---

# 4. Random Numbers

Random numbers are used to generate

* Keys
* Passwords
* Wallet addresses
* Nonces
* Session IDs

Strong randomness is essential because predictable numbers make encryption vulnerable.

---

# 5. MAC (Message Authentication Code)

Purpose

Verify both

* Message authenticity
* Message integrity

```
Message

+

Secret Key

↓

MAC

↓

Receiver

↓

Recalculate MAC

↓

Compare

↓

Valid or Invalid
```

Unlike digital signatures, both sender and receiver share the same secret key.

---

# OpenSSL

![Image](https://images.openai.com/static-rsc-4/qGyb0_cAV6eEPqmFgL-px7Upof3TfpfWYqCo8I5pzzuZJXrFuOebHaBAK7BnPnl1OxlqGGTt2GdgEfTZHVD2122wY3wUGuE9_Tutsym8SibcBD84ssFsubFe3zhGl-pLqNAHCt9_OCRMEZ4AcpzXQnzyYbigOQZw8FuTbcxH4hYKWxHH0eXSow_11_6CXRqY?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/pxJf1LTpl25bTueXabOSrpmal06JxUQt7MzGdKdmOY2vHYTnfo4msJtA5StRH7O5gZ9yznSmOdMf_CDl9u08h4OCOg9dfBJWw1dZFIq0gcAE0k-w2Y_NFf1XWSQM39YcTLqBCU7-lYlswYv9vwZ8SWY1zNZu2IfpYd4o8dFEdxHNPYtFLDMRiI3utlikS9pC?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/eggOVPKIsKy1icQErBhcU-pSGJjVM2MKL-mTz9DHcFR63q0jDQGHEg5Gu_adL9jpjKMYA7dShJmvfLKX8Wi-heo-tDgMwKDYQ564rVSTv0HFS1aTH-8q0cIh365QSvdeUOc9vOxkT2VH_84pDWC4Oa6ZbWquAh2IrH8Lbonq4PndfeyKH_3Uvi_pw4OIOilW?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/6v0u8XEJN4nI99tlOOwmxqqAT5oXJMhWhpoWmGnalJSQWjvFiwfaj0c4JTIZEUleU9xMEjoK1IMwL__6_plo2ZCZlY4oPk-Yy9VVObDGlwVXVfLSwpFzDxFvDucmumomoreEmb8_tyvdNmZV4BQ-Qk2fJKmPMEjCKGpjke68DrNfqye_cZ0u5SVn_47C2nVJ?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/g9KxCAdTGX-QGSo-E6W6FuG-_ZHeAWIOhvlnrxzZlkIxJhxH6-Df9467vAcFfqbPm5gRF6gmYn4N7WibZyYfTEnBLDRBdD_JYvkIKQTwgwPire0tZzqhxcL51mORQwuEWR_PWU_PsUhRC_9hIA0K490-x0kuBmlRkXVcmhj2-CnE9YR1mhGU-sf5VW7T4_i5?purpose=fullsize)

OpenSSL is a popular open-source toolkit used for encryption, decryption, certificate creation, and key generation.

It is widely used in Linux, servers, and HTTPS websites.

Common commands:

* Generate a private key
* Encrypt a file
* Decrypt a file
* Generate a CSR (Certificate Signing Request)
* Create a self-signed certificate
* Compute hashes

---

# Public Key Cryptography

![Image](https://images.openai.com/static-rsc-4/H5wwLFen9e5cVFRBP3jOPWCXXxHlAr5k2DQhJevHJo8Pm94IifKLEF3REGQJSHNAvPmQ1j-HgWQ_D7Kbt_pLbxhWKfN6cnABHA6Wtp0cTNnSuJUYv3YYaeEfYQRv0Hwh9V_jSeQD5UiCSFLJBN4NK_twFK7yFeOvvL9liKXtjyTlXVL3p-JvTwrlAEb4NrO8?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/I-y3KjVHa5_sUh3K3EAGqkZw42xd7o6CD9zhUNN42y16JFkmQGNK5UykUtQZR3rIcDCGu3o6MPtCstEXuUf_NWGmSNzaJLUyWMRcH5V4CFuZRgth3W5ABCqA2RLL5bIZ-AA4csY4i3Pp-hnArr38VjeyA1xU1Ez1yfGox01LdVZP7a-MYARKejSszaSqu3da?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/a5b_wNY7Dux-pPkjpg58TazJQB11kPqenrXdnktool0EpbLmKln5ybm1Lrh0Fwv1fsci5LQduyWP0kt68n6-0vW-oqq9gnqzDHTA-R3T0PMVk0lp0ZTtbtyiBeTtGcUQUNdrDE873aFCwXEkTLX3ZBwY4aKanOssET73B--0Cl3CgnoB4nTgfZHsaSrhdGnS?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/gog1JND3fZOi59vN1MNYyMiJaeiZf-Z00x_Eox2ZgXqQ1QrvoFHf29w8Wu1REl7qiMpNHOM8u3RDOtwmCFidLmg88QYbP8jp_kp-j3hBlSpWGvJRr6YoV3DyedXlSaSocNt-l530n5n7THAzMmEGWORFxp5c9yIOnhIbD5ZJlMTOCu6KnfehksoKVMo052_E?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/ePOmTEJyZu2ig8Iuzyx0VlF3L9qhKxs4x_gsJSp9F9FO_Pc_Ct_AR1VaAakfp4-0U-21aZb4eh5auPLBQAQkx3c7j6nu6Lx-N_XdUmmNpARlvcOF7padkJNzuoMpFk4clTG-0UU-bwVYrCN1JHsTNVSyrBnRVzb7TJUlJbAohAeRQJmVrynivUfSBHAaveQ0?purpose=fullsize)

Also called

* Asymmetric Cryptography

Uses **two different keys**.

```
Public Key

Everyone knows it.

Private Key

Only owner knows it.
```

---

# Working

```
Public Key

↓

Encrypt

↓

Cipher Text

↓

Private Key

↓

Decrypt

↓

Original Message
```

---

# Example

Suppose Bob wants to receive a secure message.

Bob creates

```
Public Key

PK123

Private Key

SK987
```

Bob shares only

```
PK123
```

Alice encrypts

```
Hello Bob

↓

PK123

↓

Encrypted Data
```

Bob decrypts

```
Encrypted Data

↓

SK987

↓

Hello Bob
```

Anyone can encrypt using Bob's public key, but **only Bob's private key** can decrypt it.

---

# Advantages

* No key-sharing problem
* Secure communication over the Internet
* Enables digital signatures
* Ideal for identity verification

---

# Disadvantages

* Slower than symmetric encryption
* Higher computational cost
* Not suitable for encrypting very large files directly

---

# Digital Signature

![Image](https://images.openai.com/static-rsc-4/w0nMhFABEHM5dsW9dieoN-_BOg2aVBBcJRBv-lKYt_iVuQDU5G1B1NKPsltVcGGzuTZ8VKsEaMEO7_FkaQIDtvp2SoViI2Q-wdzTTvJHNefSyIWinid8is6pom2PEUU_vnOXlUr6kt-yQgUmXmV8_Y7TQLBkQZwxXcjv9CyrkzAJxGkD1mUYkZ-Gn78X451H?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/JQwjs40hpDYYAko1CWy-Vxl-seKL05ETUPFcZvTOaljr64unrhl3EEMZql1DwxnA4mZY2nI9bBYEp3d8nr1nko5c62efk2POoJ6Lwh8hZGjKZqd8JlLaVmipA7Yioc_BSejoN-7bw-NmRzUsrvCcm7tgKOwztMCRSvkXMp8EyaUFjpzF8Pk5BbgYOO7f9OdM?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/MkCH1DCSBgfgi9X51v5F8Rq6iKxC2NM6kVBZwY6nU29uFEapgP8w8xT_uala-I75OaUtOdCdS-356S0y2Alq1PFO41tphTeVIx3r_e0uwb6CPWoLDJ23mTV7vuwccUjUaL8LnKLiySpSNe8EBuLn-33yABAoUawMsrn8pZ1mC5RnHweJtiEcKvrdHg66uYcv?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/eNa9OGzo0sJb_rt2MegUdXc39i7rg8ZskZ9fauZSFu9elYca_jB3eKkHbVs484vk3ZQQHtn30bcHPtFrIjVqkvKADSlmwGpIXsPxjsBPHAtQiLfXfD6QI4z8cfRpUCIT_49Xtl_-3ykFdEUR5qJX9CttcPgMmN_EaMOIO00WRqbfyf4zoSRor3H-jU9RYLNt?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/oOQ9N3NLCVS_JXR66RYjJAPM-AXh4aGTVDTXle_HjhKl3PSVcdY78N-h5peUWlK13xpZ2zT9rW_3QQL-xiVoGDLuQSzC1xxQBOSlYF9AhhJgKkN2F1hvFkCWGzPpu4CvkcCuQ4r2xRwhDGio2Z7yPzmp9POsJb7KQpNJnpgHdoKJxYZQmdr3qzdDToQjit4K?purpose=fullsize)

Digital signatures prove that a message came from the claimed sender and has not been modified.

### Signing Process

```
Message

↓

Hash Function

↓

Message Hash

↓

Private Key

↓

Digital Signature
```

The sender uses their **private key** to create the signature.

### Verification Process

```
Message

+

Digital Signature

↓

Hash Function

↓

Public Key

↓

Verified ✓
```

The receiver uses the sender's **public key** to verify the signature.

---

# Properties of Digital Signature

### Authentication

Confirms the sender's identity.

### Integrity

Ensures the message was not modified during transmission.

### Non-Repudiation

The sender cannot later deny sending the signed message because only their private key could have created that signature.

---

# Blockchain Uses of Cryptography

![Image](https://images.openai.com/static-rsc-4/FAy37SVQXpteAgqMnaBX2gSrs7PhYUbPYPaCAXYoAA5EPzThxqsagAWE9ZuhZk3lacgvx-TIOtBW3kyI6EuwoBUwFfaQ4yD4knix_PiKO-bQZjUyYJ_mCHzXEoznXulDwXnMprzH-_t8XnrnwSeuOkkHNcEKfHTtqQHb5ZW299F7CvL_KnzeqOIwvMtdG3HS?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/WGWcUCWOMvKuOLwRuiGt_hvekF0eIunr6ureOF8hLJoDG5JGsrPaMRoV38nhlt1VOWM1c4XRM08ayLRrDA7zb2F84eQSCThvPoBE2kdULTsbKZSml3Qsyt6wvPizvsIR8qDNO9LcenmOZIU8zMgfZXk8WtRGq7A1zSBXe14k-YMBDaFMSXLBKNNef8hFLcKr?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/4c1gMwhN5r7lsFai7SC5BULPYHW3d0jJVSnobNBh_Dzy-qyopUBUhYGdjSsTqUzru1DReWSLsgjROjFjIVGSQInIvUP5J8159BzMdnYaFs-vtWRnkzTcrPAfFZYVYE1wSwZM-4QQ1y0rdCEBuzLRdNUiKFy71GlRxtMyHcc6mAga2oL8P5cstYSaM038wTSu?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/vQToQSc8MvoihAGKcAgRVSDWtldIZ0Wje7f_NExcQyUXsVxabGdT3edry45SNd2cH1fXw_j1gns2V4FoJqs6V0Nm4irHOoKBqWHu5sOacsAUxqsS_DgCkd_Y0W7Wo17heg-aSzTK55o-NpjGwWqYDdxl-KxtI44ZdSfevw1cbKtPmQGDb1vLTRqEevz9TdH5?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/NODCaHb0NnK5vkKcX0QibLPe0iRDDiA1q1LGfzkF3r5Sk0w7V6VnQdXpXXhiNp7OF_QzRf-ICUMC5Sa8g6qGBEeQS5S4zjK5KUOFuHzL76q81v2oAMDq8oMC2UMZPJGmrCAUMuZCgviTaS9NCQHZotpi2PIqiclU7h49jHQA7nQ4sjrXXBxlF3F0NBbno1QX?purpose=fullsize)

Cryptography is fundamental to blockchain technology.

### 1. Wallet Address

Wallet addresses are derived from public keys and identify where cryptocurrencies can be sent.

### 2. Digital Signature

Every transaction is signed with the owner's private key to prove authorization.

### 3. Transaction Verification

Network nodes verify signatures using the corresponding public keys before accepting transactions.

### 4. Ownership Proof

Ownership of digital assets is demonstrated by the ability to produce a valid signature with the private key.

---

# Symmetric vs Public Key Cryptography

| Feature            | Symmetric             | Public Key                                       |
| ------------------ | --------------------- | ------------------------------------------------ |
| Number of keys     | 1 (shared secret)     | 2 (public + private)                             |
| Speed              | Very fast             | Slower                                           |
| Security challenge | Secure key sharing    | Protecting the private key                       |
| Computation        | Low                   | High                                             |
| Best for           | Large amounts of data | Key exchange, authentication, digital signatures |
| Examples           | AES, DES, Blowfish    | RSA, ECC, ElGamal                                |

---

# Quick Revision (Exam)

* **Cryptography**: Secures data using mathematical algorithms.
* **Symmetric Cryptography**: One shared key for encryption and decryption; fast but suffers from the key distribution problem.
* **AES**: Most widely used symmetric algorithm with 128-, 192-, and 256-bit keys.
* **Cryptographic Primitives**: Hash functions, encryption, digital signatures, random numbers, and MACs form the foundation of secure systems.
* **OpenSSL**: A toolkit for key generation, encryption/decryption, hashing, and certificate management.
* **Public Key Cryptography**: Uses a public key for encryption and a private key for decryption, eliminating the need to share a secret key.
* **Digital Signature**: Created with a private key and verified with a public key, providing authentication, integrity, and non-repudiation.
* **Blockchain**: Uses cryptography for wallet generation, secure transactions, signature verification, and proving ownership of digital assets.
