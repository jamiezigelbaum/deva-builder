# Plan

Open engineering work.

1. **Worker socket transport.** Replace the loopback bearer with a permissioned
   Unix-domain socket, keeping TCP as a config-selectable fallback; see the
   [known-risk note](deploy/README.md#known-risk--loopback-bearer).

Deferred: factory and container redesign.
