**Cryptography** is the science of protecting information using **mathematics, algorithms, and keys** so that only authorized people or systems can read, verify, or change it.

In simple words:

> 🔐 **Cryptography = techniques used to keep digital information secure.**

### Simple example

Suppose Alice wants to send:

```text
"Send ₹100 to Bob"
```

Without protection:

```text
Alice ───────────────► Bob
       "Send ₹100"
```

Someone intercepting the message might read or modify it.

With cryptography:

```text
Alice
  │
  │ Plaintext
  ▼
Encryption + Key
  │
  ▼
Encrypted data
"8F#k29@x..."
  │
  ▼
Internet
  │
  ▼
Decryption + Key
  │
  ▼
Bob
  │
  ▼
"Send ₹100 to Bob"
```

## The 4 major things cryptography provides

| Concept                | What it means                                                  |
| ---------------------- | -------------------------------------------------------------- |
| 🔒 **Confidentiality** | Only authorized people can read the data                       |
| 🛡️ **Integrity**      | You can detect whether data was changed                        |
| 👤 **Authentication**  | Verify who created/sent something                              |
| ✍️ **Non-repudiation** | Provide evidence that a particular key holder signed something |

### Cryptography in blockchain

Cryptography is **fundamental to blockchain**.

A simplified blockchain uses:

```text
Cryptography
     │
     ├── Hashing
     │      ↓
     │   Block integrity
     │
     ├── Digital signatures
     │      ↓
     │   Transaction authorization
     │
     └── Public/private keys
            ↓
         Wallets & ownership
```

For example:

```text
Private Key
    │
    ▼
Digital Signature
    │
    ▼
Transaction
    │
    ▼
Blockchain network
    │
    ▼
Anyone can verify
the signature using
the public key
```

**Important:** A blockchain wallet does not normally store your coins "inside" the wallet. The blockchain records ownership/state, while your **private key** gives you the ability to authorize transactions.

### Cryptography vs hashing

These are related but different:

**Encryption:**

```text
Original data
     ↓
Encryption + key
     ↓
Encrypted data
     ↓
Decryption + key
     ↓
Original data
```

**Hashing:**

```text
Original data
     ↓
Hash function
     ↓
Fixed-size hash
```

A hash is generally designed to be **one-way**, rather than something you decrypt back into the original message.

For blockchain, **hashing + digital signatures + public/private keys** are especially important.
