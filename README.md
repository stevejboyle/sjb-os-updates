# SJB-OS update server

GitHub Pages content for `updates.os.sjbconsulting.ai`. SJB-OS appliances
(0.9.17 and later) read `v1/stable.json`, a release index signed with the
SJB-OS release key (`v1/stable.json.sig`), and download the bundle it names
from the GitHub release.

Written by `sjbpkg index` in the [sjb-os](https://github.com/stevejboyle/sjb-os)
repo; see its `docs/release-template.md`. Never edit the index by hand: the
signature covers its exact bytes.
