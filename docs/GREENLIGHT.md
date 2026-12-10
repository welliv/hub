# Greenlight backend — user notes

Alby Hub can use [Blockstream Greenlight](https://blockstream.com/lightning/greenlight/)
as its Lightning backend (`LN_BACKEND_TYPE=GREENLIGHT`). The node runs in
Blockstream's cloud; your Hub machine runs the VLS signer and holds the keys.

**Status:** experimental. A mainnet deployment is live and healthy (this
instance, Alby Hub `dev` build); prefer LDK for production until the release
build is validated and the public-network pilot is documented.

## Requirements

- `glcli` **0.1.3+** on `PATH`, or set `GREENLIGHT_GLCLI_PATH`
- This machine must stay **online and unlocked** while you send or receive
- A Greenlight developer certificate (or invite code) for first registration

## What works / what doesn't

| Works (regtest verified / live mainnet) | Does not / unverified on hosted |
|---|---|
| Pay / receive bolt11, keysend (regtest E2E) | Hold invoices (no plugins on hosted nodes) |
| Hosted pay / receive / JIT (live mainnet: JIT receipt + online LSP channels; earlier testnet3 hosted pay failure observed 2026-10) | `sign_message` (blocked by Greenlight signer, GL#739) |
| Channel open / close / peers | Oblivious send (not shipped upstream) |
| NWC apps, budgets, isolated wallets | `glcli scheduler export` (keeps channels; not testable on gl-testserver, untested) |
| Hub backup / restore (authenticated AES-GCM `.bkp`, legacy import) | Paying BOLT12 offers (offer *creation* verified) |
| Migrate-out to self-hosted CLN (`scripts/greenlight/migrate-out.sh`, channels force-closed) | Reset local gossip router |
| One custom node command: `resolve-payment` | |

### Network notes (docs disagree — be careful)

- **gl-cli README / CLI help:** supported networks are `bitcoin` and `signet`; "we do not support `testnet` at the moment."
- **Official docs Register page:** "chose between the following networks: `testnet` `bitcoin`."
- **Root greenlight README (stale):** lists `bitcoin`, `testnet`, `regtest` and says signet is planned.

Historical 2026-10 notes: **testnet3** register/getinfo/invoice work with a developer cert; **hosted pay** failed (`no response from lightningd`). **Signet** register/schedule return a URI but node connect gets TLS alert **225** (SchedulerError). These are superseded for the live instance by the check below.

**Live check 2026-12-10:** `/api/info` reports `backendType=GREENLIGHT`, `network=bitcoin`, `setupCompleted=true`, `running=true`, `unlocked=true`; `/api/node/status` reports `isReady=true`, `healthy=true`, `node_connected=true`, `signer.running=true`; `/channels` shows two online private LSP channels and a 4,144 sats balance; `/wallet` shows a `Greenlight JIT test` +25,000 sats receipt. The live build reports `dev`/empty version, not `v1.24.8+gl-ef7cd8f2`; the release build remains the build for the historical test list.

## Stuck or frozen node

Symptoms: `/api/node/status` shows `isReady: false`, payments hang, health
watchdog logs "possible frozen node".

1. Confirm the **local signer** is running (`signer.running: true`). If not,
   the hub respawns it within ~15s; check `glcli` and file permissions under
   `$WORK_DIR/greenlight/`.
2. If the signer is fine but the node is unhealthy for several minutes, the
   **hosted node** may need a Blockstream restart. Open a Greenlight support
   ticket; reference [greenlight#739](https://github.com/Blockstream/greenlight/issues/739)
   only if you suspect an hsmd wedge from an unsupported signing request
   (the Hub never calls `signmessage`).
3. Meanwhile the Hub stays usable in degraded mode: apps, backups, and
   settings work; new Lightning payments will fail until the node returns.
4. Escape hatch if Greenlight is permanently lost (see "Leaving Greenlight" below): Hub `.bkp` includes
   `backup.json` — convert with
   `glcli signer convert-backup --path backup.json --format cln`
   and recover on a self-hosted CLN (**only** after the Greenlight node is
   confirmed gone — see `docs/RUNBOOK.md`).

## Leaving Greenlight

Two paths exist:

1. **Tested: SCB recovery to self-hosted CLN.** Stop Alby Hub, then run
   `scripts/greenlight/migrate-out.sh` (env vars documented in the script). It
   converts `backup.json` with `glcli signer convert-backup`, derives
   `hsm_secret` from your mnemonic, starts `lightningd` with the **same node id**,
   loads the stubs with `recoverchannel` and connects your peers. CLN peers do
   **not** force-close automatically; they reply with a warning. Ask each peer or
   LSP to force-close, and your balance then arrives on-chain (952,898 of 956,667
   sat recovered on the bench, the rest went to fees). Verified on
   regtest 2026-10-11 (`verify/ev2/migrate-out.log`).
2. **Official, untested: `glcli scheduler export`.** Greenlight's docs describe
   exporting the node with its database so channels stay open. It makes the
   hosted node permanently unschedulable and returns only a URL to an encrypted
   database; the regtest gl-testserver does not implement it
   (`NotImplementedError`), so we have not verified it. Ask Blockstream before
   relying on it.

Closed channels disappear from the channel list once all their on-chain outputs
are resolved. Funds from your own force-close count as "pending from channel
closures" until they are swept.

Full operator detail: [`docs/RUNBOOK.md`](./RUNBOOK.md).
