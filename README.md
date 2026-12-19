# Ethereum mainnet block recordings

Fourteen Ethereum mainnet blocks, each recorded with everything needed to re-execute it
offline. A recording holds the block, its receipts, the 256 headers before it, and the slice
of state the block reads or writes. That state comes as Merkle-Patricia proofs against the
state roots of headers N-1 and N, with the code of every touched contract. Beside the blocks
are the codes of 26 named contracts. `ethcap` is the program that captures the recordings
and re-verifies them without the network.

The recordings were made for the EVM work in
[dregg-winter-workshop](https://github.com/emberian/dregg-winter-workshop), where Jaune (a
Lean EVM) re-executes them and checks the result against every receipt and against header
N's state root. Nothing here depends on that repository.

## A recording

`mainnet/<N>/` (format `ethcap-1`) holds four files:

- `block.json`: `format`, `chainId`, `number`, `hash`, `fork` (the fork its timestamp falls
  in), `provenance` (the endpoints and methods each part came from), and:
  - `headers`: the RLP of headers N-256 through N, as hex, oldest first;
  - `transactions`: the signed transactions of N in order, as raw hex (EIP-2718 envelopes);
  - `withdrawals`: `index`, `validator`, `address`, `amount` (Gwei);
  - `receipts`: `type`, `status`, `cumulativeGasUsed`, `logs` (address, topics, data);
  - `touched`: every account and storage slot the block's execution reads or writes, sorted,
    as `{"address": …, "slots": [...]}`.
- `pre.nodes`: the trie nodes that prove the touched set at N-1, from both the account trie
  and the storage tries. It also holds the nodes a deletion merges into its parent. Each
  node is stored as its RLP encoding, and the encodings are concatenated in increasing order
  of their Keccak. Every node is reachable from header N-1's state root.
- `post.nodes`: the nodes that prove the touched set at N and that `pre.nodes` lacks, in the
  same form. Together with `pre.nodes` they resolve the touched set from header N's state
  root.
- `codes.bin`: the code of every touched account that has code at N-1, each as an RLP byte
  string, concatenated in increasing order of Keccak.

`mainnet/contracts/<name>.json` holds `name`, `address`, `block`, `codeHash`, `code` and
`provenance` for one contract. The code is taken with `eth_getCode` and the code hash with
`eth_getProof` at that block.

## The blocks

All are post-Osaka mainnet blocks in the BPO2 blob schedule. "Head" is the chain head when
the block was recorded.

| Block | Hash | Txs | Touched accounts | Touched slots | Head | Size | Sources |
|---|---|---|---|---|---|---|---|
| 26651203 | `0x115bbad7b72057c09462b3a4e7a4b9b21b1c0d9d09eef6479e9c5ea3ad9f11dc` | 281 | 696 | 1747 | 26651230 | 10.1 MB | A |
| 26652316 | `0xd7e663a8589c62ca591c61e14be9135d09de2209d8c82ee46b5e0dad584b757f` | 373 | 1301 | 2008 | 26652364 | 14.2 MB | A |
| 26652317 | `0x35ccb129c9672290ffa71941ed7d3a3b2841282f5034bbe09703c66bf4db30bb` | 200 | 711 | 1428 | 26652402 | 8.9 MB | A |
| 26661076 | `0x2e8ae536ca0ab095c290ac39bfb71ff64a6d3ee4712ff87c6c4c36228371a63d` | 120 | 266 | 411 | 26661079 | 3.6 MB | A |
| 26664656 | `0x28875e7234b2ad55d943359afc5e62d76806a4be7d7b2e84e7787db0dcdccda9` | 222 | 666 | 2156 | 26664658 | 11.6 MB | A |
| 26664657 | `0x3d31d1eb4131283fc10803bcc77a915f479cf35bd48d1665eb79e4ee1cf74ec3` | 325 | 800 | 1978 | 26664676 | 12.1 MB | A |
| 26664658 | `0x193394ee57a19548d129128254e3e37843e1a3e9b03caf505d3489895e20945c` | 243 | 610 | 1496 | 26664687 | 9.1 MB | A |
| 26664659 | `0xa429332486c571a652b1231fb19138aab01ec849419880bd37cc5d9086b86593` | 307 | 821 | 1592 | 26664714 | 10.6 MB | A |
| 26664660 | `0xe694e0f39ecc00b46ed501b94a40c05062cf4ca0df028d3694807450ce51a84a` | 244 | 633 | 1643 | 26664725 | 9.8 MB | A |
| 26664661 | `0x7dade3d1dd7f5ad39cdac9e1f047f632e80fe42a4c15fbff7e2a0a6a7140be69` | 196 | 568 | 2963 | 26664736 | 13.5 MB | A |
| 26664662 | `0x7f63c9192f9abc53844b282161b55c8551aeeb1d8ddc966b5ec3c6216ae5fc43` | 215 | 613 | 1255 | 26664829 | 8.5 MB | B |
| 26664663 | `0x8bac15e75fffdc73428f3c44a0e9888c87ce2940a9a93471107bf8e34f7b2c5d` | 252 | 616 | 1239 | 26664902 | 8.3 MB | B |
| 26664664 | `0xce6004cd45f9e723774f494941b639f307e01c5e2d742fb4585387543479cbcc` | 243 | 677 | 2258 | 26664915 | 11.5 MB | B |
| 26664665 | `0x8b8aac75ee95748f510523c0a14d91038c66bd4534039ac02f5fae86be19a50d` | 241 | 611 | 1993 | 26664949 | 10.4 MB | B |

26664656 through 26664665 are ten consecutive blocks, and 26652316 and 26652317 are two
more. They exist to measure how code and execution templates recur from block to block.

Sources (each block's `provenance` field gives the exact text):

- **A**: headers, raw transactions, receipts, withdrawals and the code at N-1 come from
  `https://ethereum-rpc.publicnode.com` (`eth_getBlockByNumber`,
  `eth_getRawTransactionByBlockNumberAndIndex`, `eth_getBlockReceipts`, `eth_getCode`).
  The proofs at N-1 and N (`eth_getProof`) come from publicnode, `https://eth.drpc.org`,
  `https://eth-mainnet.public.blastapi.io`, `https://rpc.mevblocker.io/fast` and
  `https://eth.blockrazor.xyz`.
- **B**: the same, except that the code at N-1 comes from `https://rpc.mevblocker.io/fast`
  and the proofs come from mevblocker, blastapi and publicnode. These blocks were recorded
  after they had left publicnode's recent-state window.

In both cases the touched set comes from `debug_traceBlockByNumber` with geth's
`prestateTracer` on `https://eth.drpc.org`. The tracer does not see the block's system
operations, so those are added by the rules that define them:

- the beacon roots contract (EIP-4788) and the history contract (EIP-2935), at the slots
  the block writes;
- the withdrawal and consolidation request contracts (EIP-7002, EIP-7251), at their
  counters and queue pointers;
- the system address, the fee recipient and every withdrawal recipient.

All the contracts were recorded at block 26651402 from publicnode:

- tokens: WETH9, USDC (proxy and implementation), USDT, DAI, WBTC;
- Uniswap: the v2 USDC/WETH pair, the v3 USDC/WETH 0.05% pool, the v2 Router02, the v4
  PoolManager and the Universal Router (v4);
- others: BAYC, sDAI, the CoW settlement contract and the ERC-4337 EntryPoint v0.7;
- `gas-02` through `gas-17`: eleven contracts that carried a large share of block
  26651203's gas.

Every endpoint is public and needs no API key.

## Verify a recording

```sh
shasum -a 256 -c SHA256SUMS          # the bytes are the ones published
cargo run --locked -- verify          # every block under mainnet/ and every contract
cargo run --locked -- verify mainnet/26664660
cargo test --locked                   # the same check over all recordings, plus the trie unit tests
```

`verify` needs no network. It checks each of the following and prints what it found:

- headers N-256..=N chain by parent hash, and header N hashes to the recorded hash;
- the header has the shape of its fork, and its excess blob gas follows that fork's
  schedule from the parent's;
- the transactions, receipts and withdrawals roots match header N, and so do the logs bloom
  and the gas used;
- every touched account and slot resolves from header N-1's state root through `pre.nodes`,
  and from header N's root through both node files;
- no node is unreachable from those roots;
- every touched account with code has its code in `codes.bin`, hashing to its code hash.

For a contract file, it checks that the code hashes to `codeHash`.

## Record more

```sh
cargo run --locked --release -- record                 # three blocks behind the head
cargo run --locked --release -- record --block 26664666
cargo run --locked --release -- contracts --block 26651402 --add name=0xaddress
```

A recording is written under `mainnet/` of this checkout (the path comes from
`CARGO_MANIFEST_DIR`). Endpoint flags override the defaults:

- `--endpoint URL`: blocks, receipts and the head;
- `--code-endpoint URL`: code at N-1;
- `--trace-endpoint URL`: the `prestateTracer` trace;
- `--proof-endpoints URL,URL,...`: `eth_getProof`, fanned out across all of them at once.

Public nodes serve state only for a window of recent blocks. When these were recorded,
publicnode served state 75 blocks behind the head but not 167. To record an older block, pass
a `--code-endpoint` and `--proof-endpoints` that serve state at N-1: an archive node, or a
provider with a longer window, as source B above did. Every value is checked
as it is fetched: headers against their hashes, transactions against the block's hashes,
codes against their code hashes. The recording is then verified in full before `record`
returns.

`--extra FILE` adds accounts and slots to the touched set, one per line, as `0x<address>` or
`0x<address> 0x<slot>`. A tracer can miss something a strict re-execution reaches; the
workshop's `evm-block-replay --missing` writes this file for such cases.

After recording, regenerate the manifest:

```sh
find mainnet -type f | LC_ALL=C sort | xargs shasum -a 256 > SHA256SUMS
```

## License

The code is licensed under `AGPL-3.0-or-later` (see [`LICENSE`](LICENSE)), as in the
workshop it comes from. The recordings are public Ethereum chain data.
