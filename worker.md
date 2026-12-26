<!-- written by scripts/status-collect on 2026-12-26T17:51:27Z -->
The Worker passes every probe.

Worker: https://ghcr.mirror.archlinux.pkgforge.dev. Each probe is a GET with no redirect followed. A target with `latest` must answer 302 to an https URL, and that signed URL must answer a GET of one byte (`Range: bytes=0-0`), with no credential, with 206 or 200. A target with no `latest` must answer 404. Once per run, the smallest database of a target with `latest` is downloaded through the Worker, redirects followed: it must have the sha256 that `latest` names.

| target | probe | HTTP | expected | signed URL | seconds | result |
| --- | --- | --- | --- | --- | --- | --- |
| aarch64-alarm | db | 302 | 302 | 206 | 0.345227 | ok |
| aarch64-alarm | package | 302 | 302 | 206 | 0.268912 | ok |
| aarch64-aur | db | 302 | 302 | 206 | 0.266925 | ok |
| aarch64-aur | package | 302 | 302 | 206 | 0.301453 | ok |
| aarch64-core | db | 302 | 302 | 206 | 0.330311 | ok |
| aarch64-core | package | 302 | 302 | 206 | 0.295086 | ok |
| aarch64-extra | db | 302 | 302 | 206 | 0.227880 | ok |
| aarch64-extra | package | 302 | 302 | 206 | 0.243998 | ok |
| armv7h-alarm | db | 302 | 302 | 206 | 0.280469 | ok |
| armv7h-alarm | package | 302 | 302 | 206 | 0.223856 | ok |
| armv7h-aur | db | 302 | 302 | 206 | 0.250927 | ok |
| armv7h-aur | package | 302 | 302 | 206 | 0.271719 | ok |
| armv7h-aur | download | 200 | 200 | - | 0.255529 | ok |
| armv7h-core | db | 302 | 302 | 206 | 0.242667 | ok |
| armv7h-core | package | 302 | 302 | 206 | 0.277396 | ok |
| armv7h-extra | db | 302 | 302 | 206 | 0.240611 | ok |
| armv7h-extra | package | 302 | 302 | 206 | 0.302242 | ok |
| loong64-core | db | 302 | 302 | 206 | 0.245671 | ok |
| loong64-core | package | 302 | 302 | 206 | 0.238564 | ok |
| loong64-extra | db | 302 | 302 | 206 | 0.216220 | ok |
| loong64-extra | package | 302 | 302 | 206 | 0.267636 | ok |
| powerpc-base | db | 302 | 302 | 206 | 0.306999 | ok |
| powerpc-base | package | 302 | 302 | 206 | 0.307159 | ok |
| powerpc-base-any | db | 302 | 302 | 206 | 0.262129 | ok |
| powerpc-base-any | package | 302 | 302 | 206 | 0.236225 | ok |
| powerpc64-base | db | 302 | 302 | 206 | 0.221762 | ok |
| powerpc64-base | package | 302 | 302 | 206 | 0.302729 | ok |
| powerpc64-base-any | db | 302 | 302 | 206 | 0.208147 | ok |
| powerpc64-base-any | package | 302 | 302 | 206 | 0.415503 | ok |
| powerpc64le-base | db | 302 | 302 | 206 | 0.471666 | ok |
| powerpc64le-base | package | 302 | 302 | 206 | 0.285695 | ok |
| powerpc64le-base-any | db | 302 | 302 | 206 | 0.265611 | ok |
| powerpc64le-base-any | package | 302 | 302 | 206 | 0.417412 | ok |
| riscv64-core | db | 302 | 302 | 206 | 0.282728 | ok |
| riscv64-core | package | 302 | 302 | 206 | 0.218032 | ok |
| riscv64-extra | db | 302 | 302 | 206 | 0.217828 | ok |
| riscv64-extra | package | 302 | 302 | 206 | 0.218476 | ok |
| x86_64-core | db | 302 | 302 | 206 | 0.259962 | ok |
| x86_64-core | package | 302 | 302 | 206 | 0.230584 | ok |
| x86_64-extra | db | 302 | 302 | 206 | 0.258798 | ok |
| x86_64-extra | package | 302 | 302 | 206 | 0.261713 | ok |
| x86_64-multilib | db | 302 | 302 | 206 | 0.242429 | ok |
| x86_64-multilib | package | 302 | 302 | 206 | 0.249386 | ok |

This issue closes itself when the Worker passes its probes again.
