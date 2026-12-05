<!-- written by scripts/status-collect on 2026-12-05T20:36:52Z -->
The Worker passes every probe.

Worker: https://ghcr.mirror.archlinux.pkgforge.dev. Each probe is a GET with no redirect followed. A target with `latest` must answer 302 to an https URL, and that signed URL must answer a GET of one byte (`Range: bytes=0-0`), with no credential, with 206 or 200. A target with no `latest` must answer 404. Once per run, the smallest database of a target with `latest` is downloaded through the Worker, redirects followed: it must have the sha256 that `latest` names.

| target | probe | HTTP | expected | signed URL | seconds | result |
| --- | --- | --- | --- | --- | --- | --- |
| aarch64-alarm | db | 302 | 302 | 206 | 0.388331 | ok |
| aarch64-alarm | package | 302 | 302 | 206 | 0.187527 | ok |
| aarch64-aur | db | 302 | 302 | 206 | 0.320089 | ok |
| aarch64-aur | package | 302 | 302 | 206 | 0.356639 | ok |
| aarch64-core | db | 302 | 302 | 206 | 0.301735 | ok |
| aarch64-core | package | 302 | 302 | 206 | 0.180971 | ok |
| aarch64-extra | db | 302 | 302 | 206 | 0.305800 | ok |
| aarch64-extra | package | 302 | 302 | 206 | 0.193358 | ok |
| armv7h-alarm | db | 302 | 302 | 206 | 0.319690 | ok |
| armv7h-alarm | package | 302 | 302 | 206 | 0.189484 | ok |
| armv7h-aur | db | 302 | 302 | 206 | 0.308034 | ok |
| armv7h-aur | package | 302 | 302 | 206 | 0.181889 | ok |
| armv7h-aur | download | 200 | 200 | - | 0.222404 | ok |
| armv7h-core | db | 302 | 302 | 206 | 0.290142 | ok |
| armv7h-core | package | 302 | 302 | 206 | 0.176399 | ok |
| armv7h-extra | db | 302 | 302 | 206 | 0.314527 | ok |
| armv7h-extra | package | 302 | 302 | 206 | 0.182212 | ok |
| loong64-core | db | 302 | 302 | 206 | 0.308498 | ok |
| loong64-core | package | 302 | 302 | 206 | 0.205447 | ok |
| loong64-extra | db | 302 | 302 | 206 | 0.316091 | ok |
| loong64-extra | package | 302 | 302 | 206 | 0.202673 | ok |
| powerpc-base | db | 302 | 302 | 206 | 0.300983 | ok |
| powerpc-base | package | 302 | 302 | 206 | 0.204096 | ok |
| powerpc-base-any | db | 302 | 302 | 206 | 0.320340 | ok |
| powerpc-base-any | package | 302 | 302 | 206 | 0.183775 | ok |
| powerpc64-base | db | 302 | 302 | 206 | 0.310338 | ok |
| powerpc64-base | package | 302 | 302 | 206 | 0.200912 | ok |
| powerpc64-base-any | db | 302 | 302 | 206 | 0.316413 | ok |
| powerpc64-base-any | package | 302 | 302 | 206 | 0.193932 | ok |
| powerpc64le-base | db | 302 | 302 | 206 | 0.319438 | ok |
| powerpc64le-base | package | 302 | 302 | 206 | 0.185137 | ok |
| powerpc64le-base-any | db | 302 | 302 | 206 | 0.318757 | ok |
| powerpc64le-base-any | package | 302 | 302 | 206 | 0.212097 | ok |
| riscv64-core | db | 302 | 302 | 206 | 0.294378 | ok |
| riscv64-core | package | 302 | 302 | 206 | 0.189044 | ok |
| riscv64-extra | db | 302 | 302 | 206 | 0.321703 | ok |
| riscv64-extra | package | 302 | 302 | 206 | 0.202817 | ok |
| x86_64-core | db | 302 | 302 | 206 | 0.301035 | ok |
| x86_64-core | package | 302 | 302 | 206 | 0.209468 | ok |
| x86_64-extra | db | 302 | 302 | 206 | 0.319100 | ok |
| x86_64-extra | package | 302 | 302 | 206 | 0.208097 | ok |
| x86_64-multilib | db | 302 | 302 | 206 | 0.287997 | ok |
| x86_64-multilib | package | 302 | 302 | 206 | 0.197683 | ok |

This issue closes itself when the Worker passes its probes again.
