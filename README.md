# hunterinvariants

Systems, security and verification.

## Current work

Bitcoin post-quantum exposure analysis and wallet migration planning. [Scanner and migration workflow](https://github.com/hunterinvariants/bitcoin-pq-exposure#plan-a-migration)

## Bitcoin protocol review

- [P2QOP wallet exposure semantics](https://mirror.b10c.me/lists/bitcoindev/CADdN2%2BSpjCbVs8Jf_DCTXpy4_ZevuZ-yLoiEDkLeWuXz1BRfLQ%40mail.gmail.com/T/) — when disclosure of the E control block retires an address.
- [FROST PSBT combiner rules](https://mirror.b10c.me/lists/bitcoindev/CADdN2%2BScEWD%3DDVJfKn70h_SEpweJxRghGRD0nc9i0Y%2BW8%3DD3Ew%40mail.gmail.com/) — how combiners merge transaction-modifiability flags.
- [P2MR multipath descriptor test vectors](https://github.com/jeanpablojp/bips/commit/7d8f99e92edf93426268130dd3c0aa827d60cf2d) — positional pairing across leaves and rejection of unequal tuple lengths. [Mailing-list review](https://mirror.b10c.me/lists/bitcoindev/4b13dc80-9319-4932-af25-4f0b17b4bf48n%40googlegroups.com/T/)

## Bitcoin tooling

- [bitcoin-pq-exposure](https://github.com/hunterinvariants/bitcoin-pq-exposure) — Rust scanner, migration plans and unsigned PSBTs.
- [Reproducible mainnet test vectors](https://github.com/hunterinvariants/bitcoin-pq-exposure/tree/main/spec/test-vectors) — exposure cases pinned to block 978700.
- [Independent cross-implementation checks](https://github.com/hunterinvariants/bitcoin-pq-exposure/blob/main/docs/verify.md) — Python checkers and Bitcoin Core regtest.

## Selected upstream contributions

### curl

- [Windows FILE directory listing](https://github.com/curl/curl/pull/22577) - [upstream commit](https://github.com/curl/curl/commit/c7c42afab91c46e6baaa0e2801626e13acd6c30a)
- [Schannel send-buffer reuse](https://github.com/curl/curl/pull/22540) - [upstream commit](https://github.com/curl/curl/commit/419f6404d46d8f5e404988149a0881d015113bb9)
- [AWS SigV4 redirect coverage](https://github.com/curl/curl/pull/22538) - [upstream commit](https://github.com/curl/curl/commit/574749016d6286c7a075041ef70edef7ee50c4be)

### libssh2

- [Keyboard-interactive cleanup](https://github.com/libssh2/libssh2/pull/2517) - [upstream commit](https://github.com/libssh2/libssh2/commit/75b472cf0e8b790d60d485d5b2332a957beaa2d7)
- [Hostkey test cleanup](https://github.com/libssh2/libssh2/pull/2518) - [upstream commit](https://github.com/libssh2/libssh2/commit/fb2b6d576e220b9da681766ddc965e6d693142ff)
- [Equivalent IPv6 known-host matching](https://github.com/libssh2/libssh2/pull/2568) - [upstream commit](https://github.com/libssh2/libssh2/commit/dd47304a16597184d6147ac13d7f30ff4773ca44)

### libuv

- [Linux io_uring file-request cancellation](https://github.com/libuv/libuv/pull/5229) - [upstream commit](https://github.com/libuv/libuv/commit/426fdadaeb6eb03734a56225b905f890547bb032)
- [v1.x backport of io_uring cancellation](https://github.com/libuv/libuv/pull/5252) - [upstream commit](https://github.com/libuv/libuv/commit/162e4c0124ff8fe87af0269c33efa07889ed92da)

### Quinn

- [DATAGRAM-aware tail-loss probes](https://github.com/quinn-rs/quinn/pull/2794) - [upstream commit](https://github.com/quinn-rs/quinn/commit/6469478cf9c54f48bfe845154edd5b94cf9d2aff)

### AWS s2n-quic

- [Return FRAME_ENCODING_ERROR for empty NEW_TOKEN frames](https://github.com/aws/s2n-quic/pull/3273) - [upstream commit](https://github.com/aws/s2n-quic/commit/22ef5348c40bf3af584cef6fbf9f496dc9e10187)

### Microsoft eBPF for Windows

- [Windows/Linux BPF API behavior parity tests](https://github.com/microsoft/ebpf-for-windows/pull/5511) - [upstream commit](https://github.com/microsoft/ebpf-for-windows/commit/c00ad8e04201eb6e45ce57b3f4e8ecac76a4b3ea)
- [Version comments for pinned GitHub Actions](https://github.com/microsoft/ebpf-for-windows/pull/5747) - [upstream commit](https://github.com/microsoft/ebpf-for-windows/commit/8d1ab8a8a086ae6267ed30dc8e6e02ad2b8568b1)
- [Windows/Linux hash-map update parity tests](https://github.com/microsoft/ebpf-for-windows/pull/5748) - [upstream commit](https://github.com/microsoft/ebpf-for-windows/commit/d38eabe5a09e6e00837999de04e8a345f554175b)

## Open contributions

### Bitcoin Core

- [Script stack regression test for DUP followed by 1ADD](https://github.com/bitcoin/bitcoin/pull/37112)

### Bitcoin infrastructure

- [Opt-in headless Windows ARM64 Guix build for Bitcoin Core](https://github.com/bitcoin/bitcoin/pull/37124) · [Native ARM64 regtest](https://github.com/hunterinvariants/bitcoin/actions/runs/47557789971) · [Related Guix package submission](https://codeberg.org/guix/guix/pulls/13059)
