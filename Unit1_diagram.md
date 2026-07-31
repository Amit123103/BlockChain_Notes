# Unit I — Introduction to Blockchain: Visual Notes

The rendered diagrams below complement the detailed reference notes that follow.

## Blockchain foundations

![Blockchain foundations: chain, Merkle root, and layers](images/blockchain-foundations.svg)

## Blockchain workflows

![Blockchain transaction lifecycle and Proof-of-Work workflow](images/blockchain-workflows.svg)

---
Below are the most important visual representations for **Unit I â€“ Introduction to Blockchain**, all rendered in text.

---

## 1. Blockchain â€“ The Chain of Blocks

```
+------------------+      +------------------+      +------------------+
|   Block 0        |      |   Block 1        |      |   Block 2        |
| (Genesis Block)  |      |                  |      |                  |
|                  |      | Prev. Hash: 0x.. |      | Prev. Hash: 0x.. |
| Timestamp        | ---> | Timestamp        | ---> | Timestamp        |
| Merkle Root      |      | Merkle Root      |      | Merkle Root      |
| Nonce            |      | Nonce            |      | Nonce            |
| Transactions:    |      | Transactions:    |      | Transactions:    |
|  - ...           |      |  - ...           |      |  - ...           |
+------------------+      +------------------+      +------------------+
```

*Caption:* Each block points to the previous one using its hash, forming an immutable chain.

---

## 2. Block Structure (Detailed)

```
+----------------------------------------------------+
|                 BLOCK HEADER                        |
|  +------------------------------------------------+|
|  | Version (4 bytes)                               ||
|  | Previous Block Hash (32 bytes)                  ||
|  | Merkle Root (32 bytes)                          ||
|  | Timestamp (4 bytes)                             ||
|  | Difficulty Target (4 bytes)                     ||
|  | Nonce (4 bytes)                                 ||
|  +------------------------------------------------+|
+----------------------------------------------------+
|                 BLOCK BODY                          |
|  +------------------------------------------------+|
|  | Transaction 1                                   ||
|  | Transaction 2                                   ||
|  | Transaction 3                                   ||
|  | ...                                             ||
|  +------------------------------------------------+|
+----------------------------------------------------+
```

---

## 3. Merkle Tree Structure

Example with 4 transactions (TxA, TxB, TxC, TxD):

```
               Merkle Root
            = Hash(AB + CD)
            /              \
     Hash AB                Hash CD
   = Hash(A + B)         = Hash(C + D)
     /      \              /      \
  Hash A   Hash B      Hash C   Hash D
    |        |            |        |
  Tx A     Tx B         Tx C     Tx D
```

*How to read:* Bottom leaves are transaction IDs. Each parent node is the hash of its two children concatenated. The root is stored in the block header. A proof for TxB would include Hash A and Hash CD, allowing verification in O(log n) steps.

---

## 4. Blockchain Architecture Layers

```
+-------------------------------------------------+
|            APPLICATION LAYER                    |
|    (dApps, Wallets, APIs, User Interfaces)      |
+-------------------------------------------------+
|            CONTRACT LAYER                       |
|    (Smart Contracts, EVM, Chaincode)            |
+-------------------------------------------------+
|            CONSENSUS LAYER                      |
|    (PoW, PoS, PBFT, DPoS)                      |
+-------------------------------------------------+
|            NETWORK LAYER                        |
|    (P2P Protocol, Node Discovery, Gossip)       |
+-------------------------------------------------+
|            DATA LAYER                           |
|    (Blocks, Transactions, Merkle Tree, Storage) |
+-------------------------------------------------+
```

---

## 5. Centralized vs Decentralized vs Distributed Systems

```
 CENTRALIZED            DECENTRALIZED           DISTRIBUTED
     (A)                    (B)                     (C)

      â˜…                      â˜…                       â˜…
     /|\                     |\                     / \
    / | \                    | \                   /   \
   /  |  \                   |  \                 /     \
  â—‹   â—‹   â—‹                  â—‹   â—‹               â—‹       â—‹
                            / \                 / \     / \
                           /   \               /   \   /   \
                          â—‹     â—‹             â—‹     â—‹ â—‹     â—‹

Single controller     No central point,    Multiple nodes,
                       all nodes equal     one administrative
                                            domain
```

(A): All clients connect to one central server.  
(B): Peer-to-peer, every node is equal, typical of public blockchains.  
(C): Nodes work together but controlled by one organization (e.g., cloud database).

---

## 6. Proof of Work â€“ Mining Process Flow

```
   +-----------------+
   | Select pending  |
   | transactions    |
   +--------+--------+
            |
            v
   +-----------------+
   | Build block     |
   | header + body   |
   +--------+--------+
            |
            v
   +-----------------+
   | Set nonce = 0   |
   +--------+--------+
            |
            v
   +-------------------+
   | Compute SHA-256   |
   | (header)          |
   +--------+----------+
            |
            v
   Is hash < target?
       /      \
     Yes       No
      |         |
      v         v
   +-----+   +-------------+
   |Broad-|   | Increment   |
   |cast  |   | nonce or    |
   |block |   | modify extra|
   +-----+   | nonce,      |
             | timestamp   |
             +------+------+
                    |
                    + (loop back)
```

---

## 7. Transaction Lifecycle in Blockchain

```
User A creates tx            Broadcast to network
  (signs with private key)        |
       |                           v
       +------------------>  Nodes verify signature,
                             check UTXO / balance
                                  |
                                  v
                            Valid tx?  ----No---> Drop
                                  |
                                 Yes
                                  |
                                  v
                            Enter mempool
                                  |
                                  v
                            Miner/Validator
                            picks tx, builds block
                                  |
                                  v
                            Block solved/validated
                            via consensus
                                  |
                                  v
                            Block propagated,
                            added to chain
                                  |
                                  v
                            Transaction confirmed
                            (User B receives funds)
```

---

## 8. Digital Signature Process

```
 SIGNING

 Message (Tx)  ------------------+
                                 |
 Private Key   --+               |
                 |               |
                 v               v
            Signing Algorithm
                   |
                   v
             Digital Signature (r,s)


 VERIFICATION

 Message (Tx)  ------------------+
                                 |
 Public Key    --+               |
                 |               |
                 v               v
            Verification Algorithm
                   |
                   v
            Valid / Invalid
```

---

## 9. Routes to Decentralization (Venn-style Concept)

```
   POLITICAL              ARCHITECTURAL
  (How many control?)     (How many computers?)

       +-----+                 +-----+
       |     |                 |     |
       |  A  |                 |  B  |
       |     |                 |     |
       +--+--+                 +--+--+
          |                       |
          +-----------+-----------+
                      |
                      v
               LOGICAL
    (Does it behave like one system?)
                 +-----+
                 |  C  |
                 +-----+

Bitcoin: A (highly decentralized)
         B (many full nodes)
         C (one shared ledger state, logically centralized)
```

---

## 10. Blockchain Fork Types

```
 SOFT FORK (backward compatible)

  Old Rules   +---------+    New Rules (tighter)
  [1]--[2]--[3]--[4]--[5]--[6]
              (all nodes follow, old nodes still see valid)


 HARD FORK (not backward compatible)

  Old Rules   +---------+
  [1]--[2]--[3]--[4]--[5]  (old chain)
                   \
                    +--[5']--[6']  (new chain)
```

---

### How to Turn These into Actual Images

You can easily recreate these diagrams as professional-looking images:
- **Online tools:** draw.io (free), lucidchart, Canva.
- **Programmatic:** Use Mermaid (supported in many markdown editors), Graphviz.
- **PowerPoint/Google Slides:** Insert shapes and connectors.

If youâ€™d like, I can provide **Mermaid code** for these diagrams that you can render directly in GitHub, Notion, or any Mermaid live editor. Let me know if that would be helpful.





