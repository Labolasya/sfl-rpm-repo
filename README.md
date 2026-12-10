# sfl-rpm-repo

RPM repository for the SFL packages published with [SagerNet/sing-box](https://github.com/SagerNet/sing-box).

Stable releases from v1.14.5 on are indexed. Only assets named `SFL-*.rpm` are included. The packages stay on the upstream releases; this repository publishes the signed repository metadata to [GitHub Pages](https://labolasya.github.io/sfl-rpm-repo/).

The public key is [`packaging/gpg.asc`](packaging/gpg.asc). [`.github/workflows/publish-sfl.yml`](.github/workflows/publish-sfl.yml) rebuilds the index every three hours, and can also be run by hand.
