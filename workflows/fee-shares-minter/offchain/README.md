# FeeSharesMinter — CRE workflow

Off-chain workflow that drives the [`FeeSharesMinter`](../src/FeeSharesMinter.sol) on-chain robot. On every cron tick, for each Aave V4 Hub on each configured chain:

1. Read the Hub's `getAssetCount()` and call `checkUpkeep` on the robot with a `(hub, assetId)` pair for every asset.
2. If `upkeepNeeded === true`, estimate gas for `onReport`.
3. Sign the returned `performData`, which holds only the mintable pairs, and send them in one `writeReport(receiver=minter, report)`.
4. Log the `MintFeeShares` event of each minted asset.

If a mint fails and `checkUpkeep` still returns the asset, the handler throws and CRE marks the execution as failed. It also throws if a read fails.

Because `FeeSharesMinter.onReport` is **permissionless**, no `MailboxCRE` intermediary is needed — the report is delivered directly to the robot.

The on-chain ABI is sourced from a checked-in `as const` TypeScript file at [`workflows/shared/offchain/abi/IAaveCREReceiver.ts`](../../shared/offchain/abi/IAaveCREReceiver.ts), generated from the Solidity interface via `npm run generate-abis` at the repo root. The TS code never re-declares ABIs — when the interface changes, regenerate and commit.

## Config schema

```jsonc
{
  "schedule": "0 11 * * *", // cron expression
  "evms": [
    {
      "chainName": "ethereum-mainnet",
      "isTestnet": false,
      "minter": "0x...", // deployed FeeSharesMinter address
    },
  ],
}
```

Add one entry to `evms` per chain. A chain with an empty `minter`, or one missing from `addresses.ts`, is skipped.

Hubs are not configured here: they come from `ALL_HUBS` in the address book, through [`addresses.ts`](../../shared/offchain/addresses.ts). To pick up a new Hub, bump `lib/aave-helpers`. Assets without a threshold on the minter are not minted.

## Local commands

```bash
# install offchain deps (uses repo-root .npmrc — 30-day maturity gate + exact pins)
cd workflows/fee-shares-minter/offchain
npm install
npm run typecheck
```

## Simulate / deploy

Run from the repository's `workflows/` directory (where `project.yaml` lives):

```bash
cre workflow simulate ./fee-shares-minter/offchain --target=devnet-settings
cre workflow deploy   ./fee-shares-minter/offchain --target=production-settings
```

## Unsigned transactions (governance / multisig)

`npm run` shortcuts live in [`offchain/package.json`](./package.json) (run from this folder). The `:unsigned` variants pass `--unsigned`, which **prints the raw transaction instead of broadcasting it** — nothing is signed or sent on-chain:

```bash
npm run deploy:production:unsigned     # upsert (register/update)
npm run activate:production:unsigned
npm run pause:production:unsigned
npm run delete:production:unsigned
```

Prerequisites and caveats:

- `--unsigned` requires `<target>.account.workflow-owner-address` in [`project.yaml`](../../project.yaml) — set it to the workflow owner, i.e. the **Aave multisig Safe address**. The CLI computes the `workflowId` from that owner and builds a tx with `to = WorkflowRegistry`.
- The owning Safe is the registry-level workflow owner, so propose the printed transaction (`to = WorkflowRegistry`, the Safe's `data`) directly through the Safe — when it executes, the Safe is `msg.sender` and the registry accepts it.
- The Safe must first be linked once as a workflow owner via `cre account link-key` (with `workflow-owner-address` set to the Safe).
