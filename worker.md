<!-- written by scripts/status-collect on 2027-01-02T11:09:11Z -->
The Worker passes every probe.

Worker: https://ghcr.mirror.archlinux.pkgforge.dev. Each probe is a GET with no redirect followed. A target with `latest` must answer 302 to an https URL, and that signed URL must answer a GET of one byte (`Range: bytes=0-0`), with no credential, with 206 or 200. A target with no `latest` must answer 404. Once per run, the smallest database of a target with `latest` is downloaded through the Worker, redirects followed: it must have the sha256 that `latest` names.

| target | probe | HTTP | expected | signed URL | seconds | result |
| --- | --- | --- | --- | --- | --- | --- |
| aarch64-alarm | db | 302 | 302 | 206 | 0.361151 | ok |
| aarch64-alarm | package | 302 | 302 | 206 | 0.206003 | ok |
| aarch64-aur | db | 302 | 302 | 206 | 0.271985 | ok |
| aarch64-aur | package | 302 | 302 | 206 | 0.142201 | ok |
| aarch64-core | db | 302 | 302 | 206 | 0.229711 | ok |
| aarch64-core | package | 302 | 302 | 206 | 0.179021 | ok |
| aarch64-extra | db | 302 | 302 | 206 | 0.260506 | ok |
| aarch64-extra | package | 302 | 302 | 206 | 0.139966 | ok |
| armv7h-alarm | db | 302 | 302 | 206 | 0.303218 | ok |
| armv7h-alarm | package | 302 | 302 | 206 | 0.128616 | ok |
| armv7h-aur | db | 302 | 302 | 206 | 0.237238 | ok |
| armv7h-aur | package | 302 | 302 | 206 | 0.123017 | ok |
| armv7h-aur | download | 200 | 200 | - | 0.195674 | ok |
| armv7h-core | db | 302 | 302 | 206 | 0.244380 | ok |
| armv7h-core | package | 302 | 302 | 206 | 0.126434 | ok |
| armv7h-extra | db | 302 | 302 | 206 | 0.282142 | ok |
| armv7h-extra | package | 302 | 302 | 206 | 0.156383 | ok |
| loong64-core | db | 302 | 302 | 206 | 0.243071 | ok |
| loong64-core | package | 302 | 302 | 206 | 0.143854 | ok |
| loong64-extra | db | 302 | 302 | 206 | 0.269021 | ok |
| loong64-extra | package | 302 | 302 | 206 | 0.164617 | ok |
| powerpc-base | db | 302 | 302 | 206 | 0.254344 | ok |
| powerpc-base | package | 302 | 302 | 206 | 0.169255 | ok |
| powerpc-base-any | db | 302 | 302 | 206 | 0.245947 | ok |
| powerpc-base-any | package | 302 | 302 | 206 | 0.192316 | ok |
| powerpc64-base | db | 302 | 302 | 206 | 0.273080 | ok |
| powerpc64-base | package | 302 | 302 | 206 | 0.137531 | ok |
| powerpc64-base-any | db | 302 | 302 | 206 | 0.225081 | ok |
| powerpc64-base-any | package | 302 | 302 | 206 | 0.190666 | ok |
| powerpc64le-base | db | 302 | 302 | 206 | 0.256134 | ok |
| powerpc64le-base | package | 302 | 302 | 206 | 0.153081 | ok |
| powerpc64le-base-any | db | 302 | 302 | 206 | 0.281154 | ok |
| powerpc64le-base-any | package | 302 | 302 | 206 | 0.163807 | ok |
| riscv64-core | db | 302 | 302 | 206 | 0.223139 | ok |
| riscv64-core | package | 302 | 302 | 206 | 0.133832 | ok |
| riscv64-extra | db | 302 | 302 | 206 | 0.260466 | ok |
| riscv64-extra | package | 302 | 302 | 206 | 0.139897 | ok |
| x86_64-core | db | 302 | 302 | 206 | 0.252167 | ok |
| x86_64-core | package | 302 | 302 | 206 | 0.122384 | ok |
| x86_64-extra | db | 302 | 302 | 206 | 0.239272 | ok |
| x86_64-extra | package | 302 | 302 | 206 | 0.115030 | ok |
| x86_64-multilib | db | 302 | 302 | 206 | 0.244050 | ok |
| x86_64-multilib | package | 302 | 302 | 206 | 0.143359 | ok |

This issue closes itself when the Worker passes its probes again.
