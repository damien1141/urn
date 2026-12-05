# Top 200 claim — verified prep

Guide: https://ur.io/docs/top200-claim-btcli
Checked 2026-11-29 against chain + your container.

## Gates — PASS
- binding_open = true (GET https://api.bringyour.com/sn/top -> snapshot.binding_open)
- Your app: "Estimate", "You're projected in the top 200", "Claim on Earnings"
- Current epoch 8; binding must start epoch 9+ (max 12 epochs)
- Chain 964 RPC reachable: https://lite.chain.opentensor.ai (eth_chainId=0x3c4)
- Authority runtime-497 hash verified (fleet-runtime-authority.json)

## CRITICAL: coordinator value
The long 0xc189... hex string shown in the app's example command is a
PLACEHOLDER/EXAMPLE for a different field or outdated. The manifest coordinator
MUST be the 20-byte EVM address from the authority doc:

    0xc18925925e2b7bb9059b7d696b8c92762ae86406

Confirmed in provider/fleet_mainnet_runtime.go:109-110 — mainnet writes refuse
if manifest.Coordinator != authority.Coordinator. This address also matches
sn-status "contract_address" (0xC18925925E2B7bb9059b7d696b8c92762AE86406).

## Blockers (do NOT skip)
1. btcli NOT installed here. Need `python3 -m pip install bittensor`.
2. No wallet on this machine. You need a coldkey (with TAO) + hotkey.
3. "I put my SubWallet address as my hotkey" is a ss58 ADDRESS, not a seed.
   `provider fleet publish/sign` need `--hotkey_seed_file`, a raw 32-byte seed.
   If SubWallet produced the hotkey, export the raw seed locally; it stays on
   your machine. Never paste a phrase/seed into chat or a website.
4. This build (v3.23.0-fix.35.9) has NO `provider fleet init` and NO
   `provider fleet storage`. The app's command example uses `fleet init`.
   Options: use the app's Top 200 flow end-to-end, or a newer provider build
   with `fleet init/storage`, or write the manifest by hand.

## Manifest fields (from protocol.FleetManifest)
- schema: "urnetwork-fleet-manifest-v1"
- chain_id: 964
- netuid: 25
- coordinator: 0xc18925925e2b7bb9059b7d696b8c92762ae86406
- fleet_id: 32-byte hex (choose once; keep stable)
- hotkey: hotkey ss58 public key (32-byte ed25519)
- generation: nonzero integer (1 for first claim)
- members: [{client_id: <16-byte hex>, client_key: <32-byte hex>}]

## Cost checks (operator must do)
- btcli subnets burn-cost 25 — non-refundable, rises ~25% per registration,
  halves ~72m, floor 0.0005 TAO.
- ~263,640 gas per device (~0.0013 TAO @ 5 gwei) on EVM chain 964.

## Rules
- Bind <=7 devices. Bound devices LEAVE the pool.
- Current epoch 8; bind from epoch 9.
- Rebind before 12 epochs.
- Commitment <14 days old before adding devices later.

## Device client identity
`provider sn-status` needs the client_id for fleet manifest members.
The .provider.key file is the client key (32 bytes).
Get client_id from the dashboard or the identity files.
