# CE-Net Open Federation Specification & Community Host Kit (`FEDERATION-OPEN-HOSTING-1.0`)

- **License:** Dual-licensed under `MIT OR Apache-2.0`
- **Canonical URI:** `ce://federate`
- **Standard:** [FEDERATION-OPEN-HOSTING-1.0.md](./FEDERATION-OPEN-HOSTING-1.0.md)
- **Zero-Root 1-Command Host Script:** [ce-host-node.sh](./ce-host-node.sh)

## Quick Start (Zero Root, Zero Central Servers)

```bash
chmod +x ./ce-host-node.sh
./ce-host-node.sh --self-test
```

Generates a fresh sovereign Ed25519 node identity, writes a multi-seed `seeds.json`, scaffolds a `TRANA-CAP-CONTENT-1.0` sample capability (`community-hello`), computes a real `BLAKE3-256` `bundle_cid`, signs the manifest, serves a loopback-only federated `ce://market` mirror, and proves fail-closed negative tamper rejection in under 60 seconds.
