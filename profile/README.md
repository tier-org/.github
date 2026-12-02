<div align="center">
  <img src="https://avatars.githubusercontent.com/u/95139794?v=4" width="128" alt="Tier logo">
  <h1>Tier</h1>
  <p>An open-source peer-to-peer network for encrypted applications.</p>
</div>

Tier is early-stage software for private, resilient communication between applications and peers.

## What works today

- `tierd` maintains peer discovery over QUIC.
- End-to-end encrypted, online-only messaging; communicators help clients discover one another, traverse NAT, and relay ciphertext when a direct connection is unavailable.
- `tier-messenger` provides an interactive terminal client.
- `tier-agent` sends and collects best-effort host telemetry.

Messages and telemetry are online-only. The network does not store messages for offline recipients.

## Planned

Decentralized payments and distributed storage are part of the roadmap, but are not implemented in the current release. Configured role names alone do not mean those services are available.

## Explore Tier

- [Main repository](https://github.com/tier-org/tier-core)
- [Network overview](https://github.com/tier-org/tier-core/blob/main/docs/network.md)
- [Messenger guide](https://github.com/tier-org/tier-core/blob/main/docs/messenger.md)
- [Agent and collector guide](https://github.com/tier-org/tier-core/blob/main/docs/agent.md)
- [Open issues and project work](https://github.com/tier-org/tier-core/issues)
