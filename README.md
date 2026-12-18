# hunterinvariants

I work on systems, security and verification. Right now I'm building Bitcoin wallet tooling and checking protocol proposals against test vectors.

[Bitcoin tooling](#bitcoin-tooling) · [Protocol review](#bitcoin-protocol-review) · [Open contributions](#open-contributions) · [Upstream contributions](#selected-upstream-contributions)

## Current work

[**bitcoin-pq-exposure**](https://github.com/hunterinvariants/bitcoin-pq-exposure) is a Rust tool that shows which Bitcoin outputs already expose their public keys and which transactions revealed them. It can also prioritize outputs for migration and prepare unsigned PSBTs. [Migration workflow](https://github.com/hunterinvariants/bitcoin-pq-exposure#plan-a-migration)

## Bitcoin protocol review

- **P2QOP.** Reviewed when a wallet should retire an address after its E control block is disclosed. [Mailing-list discussion](https://mirror.b10c.me/lists/bitcoindev/CADdN2%2BSpjCbVs8Jf_DCTXpy4_ZevuZ-yLoiEDkLeWuXz1BRfLQ%40mail.gmail.com/T/)
- **FROST PSBTs.** Proposed rules for how combiners merge transaction-modifiability flags. [Mailing-list proposal](https://mirror.b10c.me/lists/bitcoindev/CADdN2%2BScEWD%3DDVJfKn70h_SEpweJxRghGRD0nc9i0Y%2BW8%3DD3Ew%40mail.gmail.com/)
- **P2MR descriptors.** Checked how branches pair across leaves and how the parser handles unequal tuple lengths. [Mailing-list review](https://mirror.b10c.me/lists/bitcoindev/4b13dc80-9319-4932-af25-4f0b17b4bf48n%40googlegroups.com/T/) · [Added test vectors](https://github.com/jeanpablojp/bips/commit/7d8f99e92edf93426268130dd3c0aa827d60cf2d)

## Bitcoin tooling

- [**Reproducible mainnet test vectors**](https://github.com/hunterinvariants/bitcoin-pq-exposure/tree/main/spec/test-vectors) — exposure cases pinned to block 978700.
- [**Independent verification**](https://github.com/hunterinvariants/bitcoin-pq-exposure/blob/main/docs/verify.md) — verify scanner results with Python checkers and test the migration workflow with Bitcoin Core in regtest.

## Open contributions

### Bitcoin Core

- **Script tests.** Check that incrementing a duplicate leaves the original stack item unchanged. [Bitcoin Core #37112](https://github.com/bitcoin/bitcoin/pull/37112)

### Bitcoin libraries

- **rust-bitcoin.** Validate the input index when computing a Taproot sighash without `ANYONECANPAY`. [rust-bitcoin #7429](https://github.com/rust-bitcoin/rust-bitcoin/pull/7429)

### Bitcoin infrastructure

- **Windows ARM64 builds.** Add an opt-in headless Guix build for Bitcoin Core. [Bitcoin Core #37124](https://github.com/bitcoin/bitcoin/pull/37124) · [Native ARM64 regtest](https://github.com/hunterinvariants/bitcoin/actions/runs/47557789971) · [Related Guix package submission](https://codeberg.org/guix/guix/pulls/13059)
- **Electrum client.** Reduce memory use for batched requests by waking only requests waiting on the reader. [rust-electrum-client #247](https://github.com/bitcoindevkit/rust-electrum-client/pull/247)
- **Electrum server.** Split electrs mempool transaction batches by estimated response size. [electrs #1384](https://github.com/romanz/electrs/pull/1384)

## Selected upstream contributions

| Project | Change | Upstream commit |
| --- | --- | --- |
| curl | [Windows FILE directory listing](https://github.com/curl/curl/pull/22577) | [c7c42af](https://github.com/curl/curl/commit/c7c42afab91c46e6baaa0e2801626e13acd6c30a) |
| curl | [Schannel send-buffer reuse](https://github.com/curl/curl/pull/22540) | [419f640](https://github.com/curl/curl/commit/419f6404d46d8f5e404988149a0881d015113bb9) |
| curl | [AWS SigV4 redirect coverage](https://github.com/curl/curl/pull/22538) | [5747490](https://github.com/curl/curl/commit/574749016d6286c7a075041ef70edef7ee50c4be) |
| libssh2 | [Keyboard-interactive cleanup](https://github.com/libssh2/libssh2/pull/2517) | [75b472c](https://github.com/libssh2/libssh2/commit/75b472cf0e8b790d60d485d5b2332a957beaa2d7) |
| libssh2 | [Hostkey test cleanup](https://github.com/libssh2/libssh2/pull/2518) | [fb2b6d5](https://github.com/libssh2/libssh2/commit/fb2b6d576e220b9da681766ddc965e6d693142ff) |
| libssh2 | [Equivalent IPv6 known-host matching](https://github.com/libssh2/libssh2/pull/2568) | [dd47304](https://github.com/libssh2/libssh2/commit/dd47304a16597184d6147ac13d7f30ff4773ca44) |
| libuv | [Linux io_uring file-request cancellation](https://github.com/libuv/libuv/pull/5229) | [426fdad](https://github.com/libuv/libuv/commit/426fdadaeb6eb03734a56225b905f890547bb032) |
| libuv | [v1.x backport of io_uring cancellation](https://github.com/libuv/libuv/pull/5252) | [162e4c0](https://github.com/libuv/libuv/commit/162e4c0124ff8fe87af0269c33efa07889ed92da) |
| Quinn | [DATAGRAM-aware tail-loss probes](https://github.com/quinn-rs/quinn/pull/2794) | [6469478](https://github.com/quinn-rs/quinn/commit/6469478cf9c54f48bfe845154edd5b94cf9d2aff) |
| AWS s2n-quic | [Return FRAME_ENCODING_ERROR for empty NEW_TOKEN frames](https://github.com/aws/s2n-quic/pull/3273) | [22ef534](https://github.com/aws/s2n-quic/commit/22ef5348c40bf3af584cef6fbf9f496dc9e10187) |
| Microsoft eBPF for Windows | [Windows/Linux BPF API behavior parity tests](https://github.com/microsoft/ebpf-for-windows/pull/5511) | [c00ad8e](https://github.com/microsoft/ebpf-for-windows/commit/c00ad8e04201eb6e45ce57b3f4e8ecac76a4b3ea) |
| Microsoft eBPF for Windows | [Version comments for pinned GitHub Actions](https://github.com/microsoft/ebpf-for-windows/pull/5747) | [8d1ab8a](https://github.com/microsoft/ebpf-for-windows/commit/8d1ab8a8a086ae6267ed30dc8e6e02ad2b8568b1) |
| Microsoft eBPF for Windows | [Windows/Linux hash-map update parity tests](https://github.com/microsoft/ebpf-for-windows/pull/5748) | [d38eabe](https://github.com/microsoft/ebpf-for-windows/commit/d38eabe5a09e6e00837999de04e8a345f554175b) |
