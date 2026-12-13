## Packaging guide

**All changes go to rpm/systemd.spec !**

To update rpm/systemd-mini.spec run

    ./precheckin.sh

The downstream [DNS domain blocking module](resolved-domain-blocking/README.md)
is linked into the resolver source tree during RPM preparation.
