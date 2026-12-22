![Kubernetes — Workload scaling • Recovery — Snapshot restores • Storage — CSI block volumes • Verification — Data integrity](./systems.svg)

I work on systems, security and verification. I reproduce bugs, compare behavior across platforms and write regression tests.

I test whether Kubernetes workloads recover after failures and compare restored data with the original.

## Selected open pull requests

| Project | Change | Status |
| --- | --- | --- |
| [Kanister #4376](https://github.com/kanisterio/kanister/pull/4376) | Retry workload scaling after conflicts and transient API errors | Open |
| [kubestr #425](https://github.com/kastenhq/kubestr/pull/425) | Configure the test volume size for CSI snapshot and restore checks | Open |
| [Kopia #5973](https://github.com/kopia/kopia/pull/5973) | Prevent a WaitGroup panic when gRPC writes overlap with Flush | Open |
| [democratic-csi #584](https://github.com/democratic-csi/democratic-csi/pull/584) | Fix raw block device lookup for publish, resize and volume stats | Open |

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

