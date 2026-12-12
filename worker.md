<!-- written by scripts/status-collect on 2026-12-12T16:12:22Z -->
The Worker passes every probe.

Worker: https://ghcr.mirror.archlinux.pkgforge.dev. Each probe is a GET with no redirect followed. A target with `latest` must answer 302 to an https URL, and that signed URL must answer a GET of one byte (`Range: bytes=0-0`), with no credential, with 206 or 200. A target with no `latest` must answer 404. Once per run, the smallest database of a target with `latest` is downloaded through the Worker, redirects followed: it must have the sha256 that `latest` names.

| target | probe | HTTP | expected | signed URL | seconds | result |
| --- | --- | --- | --- | --- | --- | --- |
| aarch64-alarm | db | 302 | 302 | 206 | 0.451873 | ok |
| aarch64-alarm | package | 302 | 302 | 206 | 0.183592 | ok |
| aarch64-aur | db | 302 | 302 | 206 | 0.312969 | ok |
| aarch64-aur | package | 302 | 302 | 206 | 0.277922 | ok |
| aarch64-core | db | 302 | 302 | 206 | 0.285757 | ok |
| aarch64-core | package | 302 | 302 | 206 | 0.191567 | ok |
| aarch64-extra | db | 302 | 302 | 206 | 0.568943 | ok |
| aarch64-extra | package | 302 | 302 | 206 | 0.255898 | ok |
| armv7h-alarm | db | 302 | 302 | 206 | 0.308833 | ok |
| armv7h-alarm | package | 302 | 302 | 206 | 0.193445 | ok |
| armv7h-aur | db | 302 | 302 | 206 | 0.282673 | ok |
| armv7h-aur | package | 302 | 302 | 206 | 0.201818 | ok |
| armv7h-aur | download | 200 | 200 | - | 0.230879 | ok |
| armv7h-core | db | 302 | 302 | 206 | 0.331564 | ok |
| armv7h-core | package | 302 | 302 | 206 | 0.328108 | ok |
| armv7h-extra | db | 302 | 302 | 206 | 0.304792 | ok |
| armv7h-extra | package | 302 | 302 | 206 | 0.205361 | ok |
| loong64-core | db | 302 | 302 | 206 | 0.313815 | ok |
| loong64-core | package | 302 | 302 | 206 | 0.168926 | ok |
| loong64-extra | db | 302 | 302 | 206 | 0.363431 | ok |
| loong64-extra | package | 302 | 302 | 206 | 0.181330 | ok |
| powerpc-base | db | 302 | 302 | 206 | 0.330511 | ok |
| powerpc-base | package | 302 | 302 | 206 | 0.154294 | ok |
| powerpc-base-any | db | 302 | 302 | 206 | 0.322743 | ok |
| powerpc-base-any | package | 302 | 302 | 206 | 0.187960 | ok |
| powerpc64-base | db | 302 | 302 | 206 | 0.285225 | ok |
| powerpc64-base | package | 302 | 302 | 206 | 0.139958 | ok |
| powerpc64-base-any | db | 302 | 302 | 206 | 0.276533 | ok |
| powerpc64-base-any | package | 302 | 302 | 206 | 0.189464 | ok |
| powerpc64le-base | db | 302 | 302 | 206 | 0.270505 | ok |
| powerpc64le-base | package | 302 | 302 | 206 | 0.147518 | ok |
| powerpc64le-base-any | db | 302 | 302 | 206 | 0.396566 | ok |
| powerpc64le-base-any | package | 302 | 302 | 206 | 0.256263 | ok |
| riscv64-core | db | 302 | 302 | 206 | 0.288853 | ok |
| riscv64-core | package | 302 | 302 | 206 | 0.300170 | ok |
| riscv64-extra | db | 302 | 302 | 206 | 0.344314 | ok |
| riscv64-extra | package | 302 | 302 | 206 | 0.184223 | ok |
| x86_64-core | db | 302 | 302 | 206 | 0.311490 | ok |
| x86_64-core | package | 302 | 302 | 206 | 0.179343 | ok |
| x86_64-extra | db | 302 | 302 | 206 | 0.353677 | ok |
| x86_64-extra | package | 302 | 302 | 206 | 0.173383 | ok |
| x86_64-multilib | db | 302 | 302 | 206 | 0.305535 | ok |
| x86_64-multilib | package | 302 | 302 | 206 | 0.149194 | ok |

This issue closes itself when the Worker passes its probes again.
