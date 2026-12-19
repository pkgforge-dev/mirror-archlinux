<!-- written by scripts/status-collect on 2026-12-19T12:08:33Z -->
The Worker passes every probe.

Worker: https://ghcr.mirror.archlinux.pkgforge.dev. Each probe is a GET with no redirect followed. A target with `latest` must answer 302 to an https URL, and that signed URL must answer a GET of one byte (`Range: bytes=0-0`), with no credential, with 206 or 200. A target with no `latest` must answer 404. Once per run, the smallest database of a target with `latest` is downloaded through the Worker, redirects followed: it must have the sha256 that `latest` names.

| target | probe | HTTP | expected | signed URL | seconds | result |
| --- | --- | --- | --- | --- | --- | --- |
| aarch64-alarm | db | 302 | 302 | 206 | 0.343135 | ok |
| aarch64-alarm | package | 302 | 302 | 206 | 0.234086 | ok |
| aarch64-aur | db | 302 | 302 | 206 | 0.289071 | ok |
| aarch64-aur | package | 302 | 302 | 206 | 0.229449 | ok |
| aarch64-core | db | 302 | 302 | 206 | 0.267917 | ok |
| aarch64-core | package | 302 | 302 | 206 | 0.244538 | ok |
| aarch64-extra | db | 302 | 302 | 206 | 0.233699 | ok |
| aarch64-extra | package | 302 | 302 | 206 | 0.267469 | ok |
| armv7h-alarm | db | 302 | 302 | 206 | 0.222182 | ok |
| armv7h-alarm | package | 302 | 302 | 206 | 0.274194 | ok |
| armv7h-aur | db | 302 | 302 | 206 | 0.238835 | ok |
| armv7h-aur | package | 302 | 302 | 206 | 0.231853 | ok |
| armv7h-aur | download | 200 | 200 | - | 0.198279 | ok |
| armv7h-core | db | 302 | 302 | 206 | 0.238366 | ok |
| armv7h-core | package | 302 | 302 | 206 | 0.224366 | ok |
| armv7h-extra | db | 302 | 302 | 206 | 0.286075 | ok |
| armv7h-extra | package | 302 | 302 | 206 | 0.234657 | ok |
| loong64-core | db | 302 | 302 | 206 | 0.252773 | ok |
| loong64-core | package | 302 | 302 | 206 | 0.247117 | ok |
| loong64-extra | db | 302 | 302 | 206 | 0.256736 | ok |
| loong64-extra | package | 302 | 302 | 206 | 0.269776 | ok |
| powerpc-base | db | 302 | 302 | 206 | 0.244303 | ok |
| powerpc-base | package | 302 | 302 | 206 | 0.240487 | ok |
| powerpc-base-any | db | 302 | 302 | 206 | 0.245300 | ok |
| powerpc-base-any | package | 302 | 302 | 206 | 0.224931 | ok |
| powerpc64-base | db | 302 | 302 | 206 | 0.230898 | ok |
| powerpc64-base | package | 302 | 302 | 206 | 0.241780 | ok |
| powerpc64-base-any | db | 302 | 302 | 206 | 0.244341 | ok |
| powerpc64-base-any | package | 302 | 302 | 206 | 0.229200 | ok |
| powerpc64le-base | db | 302 | 302 | 206 | 0.242933 | ok |
| powerpc64le-base | package | 302 | 302 | 206 | 0.259068 | ok |
| powerpc64le-base-any | db | 302 | 302 | 206 | 0.236728 | ok |
| powerpc64le-base-any | package | 302 | 302 | 206 | 0.240167 | ok |
| riscv64-core | db | 302 | 302 | 206 | 0.260972 | ok |
| riscv64-core | package | 302 | 302 | 206 | 0.236190 | ok |
| riscv64-extra | db | 302 | 302 | 206 | 0.349163 | ok |
| riscv64-extra | package | 302 | 302 | 206 | 0.225737 | ok |
| x86_64-core | db | 302 | 302 | 206 | 0.277456 | ok |
| x86_64-core | package | 302 | 302 | 206 | 0.230336 | ok |
| x86_64-extra | db | 302 | 302 | 206 | 0.311508 | ok |
| x86_64-extra | package | 302 | 302 | 206 | 0.266009 | ok |
| x86_64-multilib | db | 302 | 302 | 206 | 0.425906 | ok |
| x86_64-multilib | package | 302 | 302 | 206 | 0.317923 | ok |

This issue closes itself when the Worker passes its probes again.
