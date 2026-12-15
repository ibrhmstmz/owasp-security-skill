# Specialized Systems

### AI-Powered Advertising Systems Security
- Never add `allow="language-model"` to an ad slot.
- Sign callbacks with HMAC-SHA256 or HTTP Message Signatures covering `Content-Digest`.

### AML Sanctions AI Agent Payments
- Reject self-declared identity headers such as `X-Agent-ID` and `X-Agent-Role`.
- Treat unavailable, ambiguous or timed-out screening as unresolved; hold or reject.
- Use TLS 1.2 minimum; prefer TLS 1.3 with `X25519MLKEM768`.

### Verifying Third Party Agent Execution Evidence
- Require a fresh nonce signed with the claims; supplier timestamps are assertions.
- Configure trusted signers and roots independently; a key shipped with the record is no anchor.

### Automotive Security
- Authenticate CAN messages with AUTOSAR SecOC and freshness values.
- Verify signed metadata, image hash, target hardware, freshness and rollback policy on the ECU.

### Drone Security
- Require valid MAVLink 2 signatures on untrusted links; reject unsigned commands.
- Use WPA3 with 802.11w Management Frame Protection.
- Require LE Secure Connections 4.2 or later, never "Just Works" pairing.
