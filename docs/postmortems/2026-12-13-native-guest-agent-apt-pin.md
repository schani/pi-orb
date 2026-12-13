# Native guest-agent pin unavailable

[Deploy run 49121956433](https://github.com/schani/pi-orb/actions/runs/49121956433) stopped at native guest install before apply. Production stayed healthy at 100% on revision `00111-ts8`; no failed release lock remained.

Cloud Logging showed the pinned base booted guest agent `20260921.00`. The original builder’s APT transcript was unavailable. An independent APT update against the same signed `google-compute-engine-bookworm-stable` index (InRelease dated Dec 10) reproduced exit 100 for the old `1:20261021.00-g1` pin. Only `1:20261204.00-g1` was indexed; the Docker pins still resolved.
