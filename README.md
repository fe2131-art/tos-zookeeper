# Apache ZooKeeper for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Apache ZooKeeper](https://github.com/apache/zookeeper)
— a coordination service for distributed systems —
for TerraMaster NAS devices running TOS 7.0+.

Single container running standalone as a single
node: no quorum or redundancy. Data stays in the
app folder; no external database is needed. There
is no web interface (the AdminServer is disabled):
connect with a ZooKeeper client or driver on the
client port. Authentication is disabled and the
protocol is unencrypted, so anyone who can reach
the port has full read/write/delete access.
Packaged from the official Docker Hub image,
`zookeeper:3.10.0` (amd64 + arm64).

## License

Apache ZooKeeper is released under the
**Apache-2.0** license; see `upstream-LICENSE.txt`.

## First run

WARNING: use it only on a trusted LAN and never
expose it to the internet. It is a Java application
(heap capped at 512 MB). The first download is
about 122 MB.

## Package contents

The submitted package (`zookeeper-fe2131art.tar.gz`,
one per architecture) contains `config.ini`,
`docker-compose.yml`, `zookeeper-fe2131art.lang`
and `zookeeper-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.
