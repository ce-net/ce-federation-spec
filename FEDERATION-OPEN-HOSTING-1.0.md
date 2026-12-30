# FEDERATION-OPEN-HOSTING-1.0 — CE-Net Global Open Federation & Decentralized Community Hosting Standard

- **Standard ID:** `FEDERATION-OPEN-HOSTING-1.0`
- **Status:** Draft Release Candidate (`v1.0.0`, 2026-12-30)
- **License:** Dual-licensed under **`MIT OR Apache-2.0`** (permanently open-source and forkable)
- **Canonical Capability URI:** `ce://federate` (`cell:ce.federate@1.0.0`)
- **Companion Standards:** `TRANA-CAP-CONTENT-1.0` (separate `ce://<slug>` hosting), `CE-SCOPE-20` (default-deny capabilities), `CE-PIPELINE-STD-1.0` (declarative capability manifests)
- **Reference Verifier:** Pure Blood `0.0.26` (`ce-federate-blood` — zero-dependency BLAKE3 CID + multi-mirror quorum + founder-lock prevention)

---

## 1. Purpose & Non-Negotiable Principle: Zero Central Founder Control

CE-Net is an open, peer-to-peer capability network and global market (`ce://market`). No founder, company, foundation, cloud vendor, or single mirror operator may hold a unilateral kill switch, mandatory central registry, global censorship key, or gatekeeping approval over who hosts capabilities or participates in commerce.

This specification defines four interoperable, cryptographically verifiable pillars that guarantee **Zero Central Founder Control**:

1. **Multi-Seed Sovereign Bootstrap** — any community, university, cooperative, company, or individual can run a seed relay and publish an independent `seeds.json` bootstrap list.
2. **Federated Global `ce://market` Catalog Gossip** — signed capability manifests (`Ed25519` publisher key + `BLAKE3-256` bundle CID) replicate via deterministic CRDT union-merge across independent community mirrors; every user and organization selects its own trust roots, quorum threshold, and local moderation policy.
3. **Permissionless Capability Hosting** — anyone can wrap and host any `ce://<slug>` app, lab, knowledge graph, media catalog, or compute worker on their own hardware (laptop, Raspberry Pi, home server, club rack, or VPS) and announce it to any federated catalog without asking permission from CE-Net HQ or any founder.
4. **Verifiable Community Governance & Forkability** — protocol upgrades are proposed and tallied transparently on `ce://trana` (`trana.vote` reasons-first + quadratic/cryptographic tallies with deterministic `ballot_chain_root` and `tally_digest`), and every specification, verifier, host script, and core cell is dual-licensed `MIT OR Apache-2.0` so any community can fork cleanly at any time.

### 1.1 Architectural Comparison

| Property | Centralized Cloud / App Store | CE-Net Open Federation (`FEDERATION-OPEN-HOSTING-1.0`) |
|---|---|---|
| Root of Trust | Single company CA / account server | User-chosen local trust policy + multi-seed quorum |
| Catalog Control | Single operator can silently delist any app | CRDT union-merge across independent community mirrors |
| Revocation Authority | Platform can revoke third-party apps globally | **Publisher-only cryptographic revocation** (`issuer_pk == publisher_pk`) |
| Hosting Permission | Account review, gatekeepers, rent extraction | Permissionless `ce://<slug>` hosting on any hardware via `ce-host-node.sh` |
| Discovery Transport | Proprietary HTTPS API | Post-quantum `ce-scale` mesh + signed static/HTTP mirrors + DHT gossip |
| Moderation | Global opaque takedowns | Strictly **local sovereign policy** (`blocked_publishers` / `trusted_publishers`) |
| Protocol Upgrades | Forced SaaS rollout | Transparent `ce://trana` cryptographic votes + clean `MIT OR Apache-2.0` forks |
| Sensitive Actions | Server-side custody of keys & billing | Local hardware passkey locks (`Pay`, `SignLegal`, `PermanentDelete`, `ExternalSend`) via `ce://approve` |

---

## 2. Pillar 1 — Multi-Seed Sovereign Bootstrap

### 2.1 Seed Node Record (`seeds.json`)

Bootstrap discovery MUST NEVER depend on a hardcoded single-company domain or root public key. A node loads one or more local or community-published `seeds.json` files conforming to:

```json
{
  "schema": "ce.federation.seeds@1",
  "protocol": "FEDERATION-OPEN-HOSTING-1.0",
  "updated_epoch": 1798589299,
  "max_seeds_per_org": 2,
  "seeds": [
    {
      "seed_id": "seed-nordic-coop-01",
      "operator_org": "org:nordic-open-mesh",
      "pubkey_ed25519_hex": "<64-lowercase-hex>",
      "endpoint": "ce://seed-nordic-coop-01",
      "transport": "ce-scale-pqc",
      "region": "eu-north",
      "active": true,
      "added_epoch": 1798589000
    }
  ]
}
```

### 2.2 Anti-Monopoly Seed Admission Rules (Fail-Closed)

Every compliant node MUST enforce the following invariants when admitting seeds into its active bootstrap ring:

1. **Identity Validity:** `seed_id`, `operator_org`, and `endpoint` MUST be non-empty, ASCII-safe, free of `..` path traversal, free of internal loopback router URLs or `/ce/` proxy prefixes, and free of secret token patterns. `pubkey_ed25519_hex` MUST be exactly 64 lowercase hexadecimal characters.
2. **No Duplicate Seed IDs or Public Keys:** Duplicate `seed_id` or duplicate `pubkey_ed25519_hex` MUST fail closed (`DuplicateSeed`).
3. **Organizational Diversity Cap (`max_seeds_per_org`):** No single `operator_org` (including the original CE-Net founders) may hold more than `max_seeds_per_org` active slots in a node's bootstrap table (recommended default: `2` per org across at least `3` independent orgs). Any attempt by one organization to exceed `max_seeds_per_org` fails closed with `OrgMonopolyRejected`.
4. **Zero Hardcoded Root Fallback:** If a node's configured community seeds are unreachable, the node MAY use local LAN/mDNS peer discovery, manually imported QR transport invites (`ce-scale transports qr-import`), or cached peer lists — NEVER a hidden founder fallback endpoint.

---

## 3. Pillar 2 — Federated Global `ce://market` Catalog Gossip

### 3.1 Content-Addressed Signed Capability Manifest

Every capability published into a federated `ce://market` mirror is a self-verifying, content-addressed JSON record:

```json
{
  "schema": "ce.federation.manifest@1",
  "protocol": "TRANA-CAP-CONTENT-1.0",
  "slug": "community-weather",
  "ce_uri": "ce://community-weather",
  "version": "1.0.0",
  "revision": 1,
  "publisher_pk": "<64-hex-ed25519-pubkey>",
  "bundle_cid": "cid:ce-fed-<64-hex-blake3>",
  "bundle_bytes": 4096,
  "license": "MIT OR Apache-2.0",
  "mirror_origin": "mirror:nordic-coop",
  "published_at_s": 1798589299,
  "sig_digest": "<64-hex-domain-separated-blake3-or-ed25519-sig>"
}
```

### 3.2 Cryptographic Verification Rules (Fail-Closed)

Before any mirror accepts or relays a manifest — and before any client installs or opens it — the verifier MUST check:

1. **Pure `ce://` URI & Safe Slug:** `slug` MUST match `^[a-z][a-z0-9-]{2,39}$` (no `--`, no trailing `-`, no uppercase). `ce_uri` MUST equal `ce://<slug>` (or `ce://<slug>/<subpath>` with zero `..`, zero `%2e`, zero whitespace, zero `http://`/`https://`/`localhost`/`127.0.0.1`).
2. **Egress Secret Hygiene:** Reject any manifest containing any of the 10 secret token families (API keys, private key PEM blocks, bearer JWTs, internal tokens) with `SecretDetected`.
3. **BLAKE3-256 Content Addressing (`bundle_cid`):**
   - `bundle_cid` MUST have prefix `cid:ce-fed-` followed by the 64 lowercase hex characters of `BLAKE3-256(canonical_bundle_bytes)`.
   - Recomputing `BLAKE3-256` over the fetched bundle MUST match `bundle_cid` and `bundle_bytes` byte-for-byte; any mismatch fails closed with `CidMismatch`.
4. **Domain-Separated Publisher Binding (`sig_digest` / Ed25519 Signature):**
   - The canonical signing preimage binds: `slug | ce_uri | version | revision | publisher_pk | bundle_cid | bundle_bytes | license | protocol | published_at_s`.
   - Verifiers compute domain-separated `BLAKE3.derive_key("ce-net.federation.manifest.v1", preimage)` and verify the publisher's Ed25519 signature over that digest. Any tamper or publisher substitution fails closed with `SignatureInvalid`.

### 3.3 CRDT Union-Merge & Multi-Mirror Quorum Reconciliation

Independent community mirrors synchronize catalogs by exchanging signed `MirrorSnapshot` documents and running a deterministic **Observed-Remove Last-Writer-Wins (OR-LWW) CRDT merge**:

1. **Per-Key Conflict Resolution:** Entries are keyed by `(publisher_pk, slug)`. When multiple mirrors advertise different revisions for the same `(publisher_pk, slug)`, the highest valid `revision` wins (breaking ties deterministically by lexicographically larger `bundle_cid`). Two different publishers publishing the same `slug` NEVER overwrite each other; local policy resolves display precedence or namespaces them by publisher prefix.
2. **Quorum Attestation (`min_mirror_quorum`):** For each winning `(publisher_pk, slug, bundle_cid)`, the reconciler counts distinct valid `mirror_id`s that attest that exact manifest.
   - If `attested_mirrors >= policy.min_mirror_quorum` (or the publisher is explicitly pinned in `policy.trusted_publishers` for single-mirror/local dev), the manifest is admitted.
   - Commutativity & Idempotence: Reconciling `[M1, M2, M3]` produces the **exact same `reconciled_catalog_cid`** (`BLAKE3-256` over sorted admitted entries) as `[M3, M1, M2]` or `[M1, M1, M2, M3]`.
3. **Censorship Resistance:** If a founder-run or corporate mirror omits or drops a valid community manifest, any remaining mirrors meeting `min_mirror_quorum` still propagate and admit it cleanly. No single mirror can suppress a manifest across other sovereign mirrors.

### 3.4 Founder-Lock Prevention & Sovereign Revocation Rules

To make global founder censorship mathematically impossible:

1. **Publisher-Only Global Revocation:** A `RevocationNotice` targeting `(target_slug, target_cid)` MUST be signed by `issuer_pk == manifest.publisher_pk`. If **any other key** — including a founder key, HQ key, or mirror operator key — submits a revocation targeting another publisher's manifest, compliant verifiers MUST reject it fail-closed with `UnauthorizedCrossPublisherRevocation`.
2. **Zero Founder Override Switch:** The policy flag `allow_single_founder_override` MUST remain `false`. Any protocol call attempting a global founder override fails closed with `FounderOverrideForbidden`.
3. **Local Sovereign Moderation:** Mirror operators and end users retain 100% local sovereignty over what *they* host or display via `TrustPolicy.blocked_publishers` and `TrustPolicy.trusted_publishers`. Blocking a publisher affects only that operator's local view and NEVER revokes the capability on peer mirrors.

---

## 4. Pillar 3 — Permissionless Capability Hosting (`TRANA-CAP-CONTENT-1.0`)

Anyone with a laptop, Raspberry Pi, home server, or VPS can host a `ce://<slug>` capability and an independent `ce://market` mirror without registering with any central server:

1. **Package Any App or Worker:** Place three standard files at the capability root:
   - `.cell/dna.json` — cell identifier, version, `ce://<slug>`, license (`MIT OR Apache-2.0`), required capabilities, and 4 local passkey locks (`Pay`, `SignLegal`, `PermanentDelete`, `ExternalSend`).
   - `.well-known/ce-capability.json` — `TRANA-CAP-CONTENT-1.0` self-describing manifest pointing to `/api/trana/catalog`.
   - `/api/trana/catalog` — JSON index of hosted items or services.
2. **Run the Zero-Root 1-Command Host Script (`ce-host-node.sh`):**
   - Generates a fresh local Ed25519 identity (`chmod 600` private key, zero remote calls).
   - Writes a sovereign multi-seed `seeds.json` with zero single-company lock-in.
   - Scaffolds a sample capability, computes its real `BLAKE3-256` `bundle_cid`, and signs its manifest with the node's own Ed25519 key.
   - Initializes and serves a loopback-only local federated `ce://market` mirror (`127.0.0.1:<port>`).
   - Executes a built-in negative tamper self-test proving corrupted payloads or forged keys fail closed.
3. **Publish Over `ce-scale` (Optional Mesh Exposure):**
   - Run `ce-scale-deploy <slug> <dir-or-127.0.0.1:port>` to expose the capability over post-quantum encrypted `ce-scale` tunnels (`ML-KEM-768+X25519 / ML-DSA-65+Ed25519 / ChaCha20-Poly1305`) with default-deny `CE-SCOPE-20` capability auth.
   - Announce the signed manifest to any federated `ce://market` mirror (`ce-market-cli catalog-publish` or `POST /api/federate/announce`).
4. **Local Passkey Locks Remain Strictly Sovereign:**
   - Hosting or mirroring never grants remote custody of funds or signatures. `Pay`, `SignLegal`, `PermanentDelete`, and `ExternalSend` ALWAYS require the local owner's hardware Touch ID / WebAuthn signature via `ce://approve`.

---

## 5. Pillar 4 — Verifiable Community Governance & Forkability

### 5.1 Transparent Protocol Upgrades on `ce://trana`

Changes to `FEDERATION-OPEN-HOSTING-1.0` or shared seed/schema conventions MUST be ratified openly rather than dictated unilaterally:

1. **Reasons-First Deliberation:** Every governance ballot MUST include a substantive public rationale (`reason.len() >= 20` characters). Empty or rubber-stamp votes fail closed (`ReasonTooShort`).
2. **Quadratic Credit Bounding:** When quadratic voting is active on a proposal, each voter's chosen `weight` MUST satisfy `weight * weight <= credit_budget` (checked with overflow guards; violations fail closed with `InsufficientCredits`). Duplicate voter IDs in the same proposal fail closed with `DuplicateVote`.
3. **Deterministic Cryptographic Tally (`ballot_chain_root` & `tally_digest`):** Every node independently hashes the canonical ordered ballot sequence with domain-separated `BLAKE3-256` (`ce-net.federation.tally.v1`) so any mirror or citizen can verify the exact tally without trusting a central counting server.

### 5.2 Guaranteed Clean Forkability (`MIT OR Apache-2.0`)

- All reference specs (`FEDERATION-OPEN-HOSTING-1.0.md`), Pure Blood verifiers (`ce-federate-blood`), bootstrap scripts (`ce-host-node.sh`), and hub UIs (`ce://federate`) are dual-licensed **`MIT OR Apache-2.0`**.
- Any community dissatisfied with a governance decision or upstream mirror can fork the repositories, publish its own `seeds.json`, set its own `TrustPolicy`, and run a 100% sovereign federated market using the exact same `ce://` protocol and tooling with zero permission required.

---

## 6. Reference Verification & Conformance Matrix

An implementation conforms to `FEDERATION-OPEN-HOSTING-1.0` only when all of the following automated tests pass:

| # | Conformance Check | Expected Outcome |
|---|---|---|
| 1 | Pure `ce://` URI, slug, zero loopback router leaks, 10-family secret scan, 4 passkey locks | Invalid/leaked inputs fail closed |
| 2 | Multi-seed admission with `max_seeds_per_org` anti-monopoly cap | Single org exceeding cap fails closed (`OrgMonopolyRejected`) |
| 3 | BLAKE3-256 `bundle_cid` & domain-separated manifest signature verification | Mutated payload fails closed (`CidMismatch`); forged sig fails (`SignatureInvalid`) |
| 4 | Cross-publisher / founder revocation attempt (`founder_pk != publisher_pk`) | Fails closed (`UnauthorizedCrossPublisherRevocation`) |
| 5 | Founder override attempt (`allow_single_founder_override: true`) | Fails closed (`FounderOverrideForbidden`) |
| 6 | Multi-mirror quorum reconciliation under single-mirror censorship | Community manifest admitted via remaining mirrors; deterministic `reconciled_catalog_cid` identical across mirror permutations |
| 7 | Valid publisher self-revocation (`issuer_pk == publisher_pk`) | Removes revoked CID cleanly from reconciled catalog |
| 8 | Local `blocked_publishers` moderation isolation | Filters locally without mutating remote mirrors or peer views |
| 9 | Governance reasons-first + quadratic tally + duplicate vote guard | Invalid votes fail closed; valid ballots produce reproducible `tally_digest` |
| 10 | Clean-`$HOME` zero-root `ce-host-node.sh` end-to-end + negative tamper test | Boots sovereign node + mirror in `< 60s`; tampered bundle fails closed |

---

## 7. Security & Release Hold Notice

- This specification and its companion artifacts are staged for internal mesh verification (`ce://federate`).
- External publication (public GitHub push, public DNS changes, or public social announcements) is gated by `ExternalSend` and held strictly for owner hardware passkey approval at **`ce://approve`**.
