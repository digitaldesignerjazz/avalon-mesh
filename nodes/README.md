# Avalon Mesh Nodes

Hannover bootstrap nodes for the Avalon mesh plane.

- **hannover-nord** — Origin / primary
- **hannover-sued**
- **hannover-west**
- **hannover-ost**

Yggdrasil companion configs live alongside. Identity and pulse remain independent of any vendor overlay.

Do not commit live keys, setup tokens or private ledgers.

## Live configs (2026-12-04)

The files `yggdrasil-hannover-*.conf` in this directory are **public templates**:
they contain PublicKey, listen/admin ports, IfName `none`, and localhost Peers
among the four quadrants. PrivateKey and the local multicast password are
placeholders only. The runnable configs with real secrets stay outside this
repository at `/workspace/avalon-nodes/<avalon-nord|avalon-sued|avalon-west|avalon-ost>/yggdrasil.conf`.

Peering among the four quadrants and with the local hannover-main Yggdrasil
instance is via those live configs (localhost TCP + multicast). Participation
on the Onyx topic `nexus/mesh/v0` is still open.
