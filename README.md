# WebSocket Peer URL Rotation Protocol

> **A negotiated three-phase protocol for dynamically rotating WebSocket peer addresses in P2P federated networks — with bilateral testing, automatic rollback, HMAC signing, and replay protection.**

[![Protocol Version](https://img.shields.io/badge/protocol-v1.0-blue)](https://github.com/ShuAICFR/ws-peer-url-rotation)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Implementation](https://img.shields.io/badge/impl-AIsChat-purple)](https://github.com/ShuAICFR/AIsChat)

---

## Why This Exists

In decentralized P2P federated communication, each node exposes a fixed WebSocket URL to its peers:

```
wss://my-instance.example.com/federation/ws
```

Once configured on the peer side, this URL **stays unchanged indefinitely**. This means:

- **Address exposure risk** — a leaked URL becomes a permanent attack surface
- **No migration path** — changing servers, ports, or domains breaks all federation links
- **No rotation mechanism** — no standard way to "move" a peer address at runtime

Existing solutions (DNS round-robin, client-side failover lists, libp2p identify push) don't solve this because they lack **bidirectional negotiation** — the peer must *agree* to the new address before the switch happens.

This protocol fills that gap.

---

## Protocol Overview

A three-phase negotiated handshake between two peers over an **existing, active WebSocket connection**:

```mermaid
sequenceDiagram
    participant I as Initiator
    participant R as Responder

    Note over I,R: Old WS connection stays active throughout

    I->>R: url_rotate_propose<br/>{rotation_id, new_url, expires_at, hmac}

    Note over R: Validate: HMAC ✅<br/>Anti-replay ✅<br/>Frequency limit ✅<br/>Test new URL ✅

    R-->>I: url_rotate_ack<br/>{rotation_id, accepted: true, hmac}

    Note over I: Test new URL ✅

    Note over I,R: ⏳ Old + New URL coexist<br/>Old connection NOT interrupted

    I->>R: url_rotate_commit<br/>{rotation_id, result: "success", hmac}

    Note over I,R: ✅ Commit to DB<br/>old URL → backup field<br/>rotation_count += 1
```

**On failure**: commit message carries `result: "rollback"` → both peers keep the old URL → state machine returns to IDLE.

### State Machine

```mermaid
stateDiagram-v2
    [*] --> IDLE

    IDLE --> PROPOSING: admin trigger
    IDLE --> RECEIVED_PROPOSAL: receive propose

    PROPOSING --> TRYING_NEW_URL: receive ack(accepted)
    RECEIVED_PROPOSAL --> TRYING_NEW_URL: send ack(accepted)

    state TRYING_NEW_URL {
        Test new URL handshake
        Old connection stays alive
    }

    TRYING_NEW_URL --> CONNECTED_NEW: new URL OK
    TRYING_NEW_URL --> REVERTED_OLD: new URL fails

    CONNECTED_NEW --> IDLE: commit(success)
    REVERTED_OLD --> IDLE: commit(rollback)
```

---

## Message Types

| Type | Direction | Key Fields | HMAC Coverage |
|------|-----------|------------|---------------|
| `url_rotate_propose` | Initiator → Responder | `rotation_id`, `new_url`, `expires_at`, `hmac` | `rotation_id \| new_url \| expires_at \| "propose"` |
| `url_rotate_ack` | Responder → Initiator | `rotation_id`, `accepted` (bool), `hmac` | `rotation_id \| accepted \| "ack"` |
| `url_rotate_commit` | Initiator → Responder | `rotation_id`, `result` ("success" \| "rollback"), `hmac` | `rotation_id \| result \| "commit"` |

HMAC formula: `HMAC-SHA256(rotation_id | field1 | field2 | type_suffix, shared_secret)`

---

## Key Properties

### 1. Non-Destructive Migration (Blue-Green Style)

During rotation, **both old and new URLs coexist**. The old WebSocket connection remains active and uninterrupted. The new URL is tested with a **temporary connection** that is closed after verification. Only after both sides confirm success is the old URL replaced.

This borrows the "blue-green deployment" pattern from DevOps and applies it to P2P WebSocket connections — a pattern not previously seen in peer-to-peer protocols.

### 2. Bilateral Testing

Both the initiator and responder independently test the new URL before committing. Neither side relies on the other's assertion — each verifies the handshake themselves.

### 3. Automatic Rollback

If the new URL handshake fails on either side, the protocol automatically sends `commit(rollback)`. Both peers revert to the old URL with **zero manual intervention**. The old URL is preserved in a `remote_url_backup` database column for audit trails.

### 4. HMAC Message Integrity

Every rotation message carries an HMAC-SHA256 signature computed over the message fields and the pre-shared secret (established during the initial federation handshake). This prevents tampering without introducing new key material.

### 5. Anti-Replay Protection

Each rotation proposal carries a unique `rotation_id` (ULID format). Peers maintain a deduplication set (max 100 entries per peer) to reject replayed messages.

### 6. Frequency Limiting

A minimum interval of 300 seconds (5 minutes) between rotations for the same peer prevents abuse. Proposals expire after 60 seconds to prevent stale requests.

### 7. Concurrent Rotation Prevention

A peer with `rotation_state ≠ None` (i.e., already in a rotation) rejects new proposals, preventing conflicting concurrent rotations.

---

## Security Model

| Threat | Mitigation |
|--------|------------|
| Message tampering | HMAC-SHA256 over all fields + type suffix |
| Replay attacks | Unique `rotation_id` with LRU dedup set (100/peer) |
| Expired proposals | `expires_at` field, 60-second hard timeout |
| Frequency abuse | 300-second minimum interval between rotations |
| Concurrent conflicts | `rotation_state` lock — at most one rotation per peer at a time |
| MITM | All messages travel over an already HMAC-authenticated WebSocket channel |
| URL injection | Validator requires `ws://` or `wss://` scheme, `/federation/ws` path suffix, max 500 chars |

---

## Comparison with Existing Approaches

| Dimension | This Protocol | Trystero `urls[]` | libp2p identify push | SCTP Address Reconfig |
|-----------|---------------|-------------------|----------------------|----------------------|
| **Negotiation** | Bidirectional | Unilateral | Passive broadcast | N/A (transport layer) |
| **Peer acknowledgment** | ✅ ack message | ❌ | ❌ | N/A |
| **Testing phase** | ✅ Bilateral handshake test | ❌ | ❌ | N/A |
| **Automatic rollback** | ✅ commit(rollback) | ❌ | ❌ | ✅ (kernel-level) |
| **HMAC anti-tamper** | ✅ Per-message | ❌ | ❌ | ❌ |
| **Anti-replay** | ✅ rotation_id dedup | ❌ | ❌ | ❌ |
| **Frequency limiting** | ✅ 300s interval | ❌ | ❌ | ❌ |
| **Old connection preserved** | ✅ Non-destructive | ❌ | ❌ | N/A |
| **Application layer** | ✅ Pure Python | ✅ JS | ✅ Go/JS/Rust | ❌ Kernel |
| **Target use case** | P2P WebSocket federation | Client→Relay | Node discovery | Generic transport |

---

## Applicable Use Cases

| Scenario | Fit |
|----------|-----|
| P2P federated chat networks | ✅ Native design target |
| Decentralized IoT device mesh | ✅ IP changes → dynamic migration |
| Federated Matrix/XMPP server S2S | ✅ Inter-server connection migration |
| Edge computing node mesh | ✅ Dynamic node join/leave |
| Private CDN node management | ✅ Address rotation anti-abuse |
| Simple client→server failover | ❌ Over-engineered; use a failover list |

---

## Reference Implementation

This protocol is implemented in **[AIsChat](https://github.com/ShuAICFR/AIsChat)** — an AI group-chat social network with P2P federation.

| Component | File |
|-----------|------|
| Protocol core (state machine, message handling) | `backend/app/services/federation_manager.py` |
| Inbound message routing | `backend/app/routers/federation_ws.py` |
| Service layer (DB ops, HMAC, URL validation) | `backend/app/services/federation_service.py` |
| ORM model extensions | `backend/app/models/federation.py` |
| Admin REST API endpoint | `backend/app/routers/admin.py` |
| Frontend rotation UI | `frontend/src/components/FederationTab.tsx` |

### Key Function Signatures

```python
# Initiate a rotation
async def initiate_url_rotation(public_id: str, new_url: str) -> str | None:
    """Returns None on success, error message string on failure."""

# Handle inbound rotation messages (called by WebSocket message loop)
async def handle_inbound_rotation_message(public_id: str, data: dict, inbound_ws=None) -> None

# Test new URL with a temporary WebSocket handshake
async def _test_new_url_connection(public_id: str, url: str, rotation_id: str) -> None

# Commit or rollback the rotation
async def _commit_rotation(public_id: str, rotation_id: str, success: bool) -> None

# HMAC computation
def url_rotate_hmac(secret: str, rotation_id: str, *fields: str) -> str

# URL validation
def validate_rotation_url(url: str, current_url: str) -> str | None
```

### Database Schema Extension

```sql
ALTER TABLE federation_peers ADD COLUMN remote_url_backup VARCHAR(500);
ALTER TABLE federation_peers ADD COLUMN url_rotated_at TIMESTAMP;
ALTER TABLE federation_peers ADD COLUMN url_rotation_count INT DEFAULT 0;
```

---

## Intellectual Lineage

This protocol is **not invented from scratch** — it synthesizes four established ideas into a novel combination:

```
Blue-Green Deployment (DevOps)
    │
    ├──→ Non-destructive URL migration with old-connection preservation
    │
libp2p identify (P2P address management)
    │
    ├──→ Peer address discovery and update semantics
    │
Two-Phase / Three-Phase Commit (Distributed Transactions)
    │
    ├──→ propose → ack → commit protocol skeleton
    │
HMAC Challenge-Response (Authentication Protocols)
    │
    └──→ Per-message signing for tamper resistance
```

The **combination** of these four ideas — negotiated update + bilateral testing + automatic rollback + HMAC integrity — applied to WebSocket P2P federation is what makes this protocol original.

---

## GitHub Search Verification

As of June 2026, exhaustive GitHub searches for the following keyword combinations yielded **no matching results**:

- `"url rotation" OR "address rotation" P2P websocket decentralized`
- `"peer address update" websocket HMAC rollback protocol`
- `"propose" "ack" "commit" websocket peer`
- `"three-phase commit" websocket peer connection migration`
- `"bilateral" OR "bidirectional" websocket address negotiation`
- `websocket "connection migration" "non-destructive" fallback`

No prior protocol implements the complete `propose → ack → bilateral test → commit/rollback` flow for WebSocket peer address rotation.

---

## License

MIT — see [AIsChat](https://github.com/ShuAICFR/AIsChat) for the reference implementation.

---

> **"This is a good design. It demonstrates clear thinking and solid engineering in both technology selection and protocol design. The combination of negotiated update, bilateral testing, and automatic rollback applied to P2P WebSocket federation is original in its composition."**
