# Stellar Guestbook DApp

**Stellar Guestbook DApp** - Decentralized On-Chain Guestbook Built on Stellar Soroban

## Project Description

Stellar Guestbook DApp is a decentralized application built on the Stellar blockchain using Soroban SDK. It provides an open, immutable public guestbook where anyone with a Stellar wallet can leave a signed message on-chain. Every signature is permanently recorded, verifiable by its author's wallet address, and visible to all visitors — no centralized database required.

The system allows users to sign the guestbook, view all messages from every address, and delete their own entries, leveraging the speed and low cost of the Stellar network.

## Project Vision

Our vision is to demonstrate the power of decentralized social interaction on Stellar by:

- **Decentralizing Social Data**: Moving public interaction from centralized platforms to a transparent, distributed blockchain
- **Ensuring Authorship**: Every message is cryptographically signed and tied to a real wallet address
- **Guaranteeing Immutability**: Messages are permanently recorded and cannot be altered by third parties
- **Building Trustless Identity**: Author identity is verified by code via `require_auth()`, not by usernames or passwords
- **Lowering the Barrier**: A simple, clean UI makes on-chain interaction accessible to anyone with a Freighter wallet

## Key Features

### 1. **Sign the Guestbook**
- Leave a message with your display name and up to 280 characters
- Your Stellar wallet address is recorded as the author
- `require_auth()` ensures only you can sign on your behalf
- Ledger timestamp is stored with each entry

### 2. **Public Feed**
- View all signatures from every visitor in a single call
- Entries are ordered newest-first
- Each card shows display name, shortened wallet address, message, and timestamp
- Color-coded avatars generated deterministically from wallet address

### 3. **Delete Your Own Entry**
- Remove your own messages at any time
- Contract enforces ownership — only the original author can delete their entry
- Attempted deletion by another address will be rejected by the contract

### 4. **Total Signature Counter**
- `total_count()` tracks the cumulative number of signatures ever recorded
- Displayed in the hero section as social proof

### 5. **Stellar Network Integration**
- Built with Soroban SDK on Stellar Testnet
- Instance storage with automatic TTL extension
- Freighter wallet integration via `@stellar/freighter-api`

## Contract Details

Contract Address: `CBAJPS6YLTEZGXK5XOHDV76KLXPFBC2N6C2EP6JEG33JQAUINMWYOTVS`

![Smart Contract](smartcontract.png)

## Frontend Preview

![Frontend](frontend.png)

## Contract Functions

| Function | Parameters | Description |
|---|---|---|
| `sign` | `author: Address, name: String, message: String` | Sign the guestbook. Requires wallet auth. |
| `get_entries` | — | Returns all entries, newest first. |
| `delete_entry` | `caller: Address, id: u64` | Delete own entry. Rejects unauthorized callers. |
| `total_count` | — | Returns total signatures ever recorded. |

## Technical Stack

- **Smart Contract**: Rust + Soroban SDK v22
- **Frontend**: React + Vite + Tailwind CSS
- **Wallet**: Freighter (`@stellar/freighter-api`)
- **Network**: Stellar Testnet

## Getting Started

### 1. Build & Deploy Contract

```bash
# Install Soroban CLI
cargo install --locked soroban-cli --features opt

# Add WASM target
rustup target add wasm32-unknown-unknown

# Build
soroban contract build

# Deploy to testnet
soroban contract deploy \
  --wasm target/wasm32-unknown-unknown/release/guestbook_contract.wasm \
  --source alice \
  --network testnet
```

### 2. Run Frontend

```bash
npm install
npm run dev
```

Update the Contract ID and network config in your `useContract` hook:

```ts
const CONTRACT_ID = "CBAJPS6YLTEZGXK5XOHDV76KLXPFBC2N6C2EP6JEG33JQAUINMWYOTVS";
const NETWORK_PASSPHRASE = Networks.TESTNET;
const RPC_URL = "https://soroban-testnet.stellar.org";
```

### 3. Interact

- `get_entries()` — Fetch all guestbook signatures
- `sign(author, name, message)` — Leave a message on-chain
- `delete_entry(caller, id)` — Remove your own entry

## Future Scope

### Short-Term Enhancements

1. **Reactions**: Add emoji reactions to entries (stored as a `Map<u64, Vec<String>>` on-chain)
2. **Reply Threads**: Link a reply to a parent entry ID for threaded conversations
3. **Pagination**: Return entries in pages to handle large datasets efficiently
4. **IPFS Avatars**: Let users pin a profile picture to their wallet address

### Medium-Term Development

5. **Moderation DAO**: Allow a multisig admin to flag or remove spam entries
6. **Token-Gated Signing**: Require holding a specific Stellar asset to sign
7. **Cross-DApp Profile**: Reuse the on-chain name/address pair as a lightweight identity across Stellar DApps
8. **Off-Chain Notifications**: Subscribe to new entries via webhook bridge

### Long-Term Vision

9. **ZK-Private Messages**: Optional encrypted entries readable only by the recipient — using zero-knowledge proofs
10. **Cross-Chain Guestbook**: Aggregate signatures from multiple chains into one feed
11. **Decentralized Hosting**: Serve the frontend from IPFS for full decentralization
12. **DAO Governance**: Community-controlled moderation and feature upgrades
13. **Identity Integration**: Link entries to decentralized identity (DID) profiles

---

**Stellar Guestbook DApp** — Your words, on-chain, forever.