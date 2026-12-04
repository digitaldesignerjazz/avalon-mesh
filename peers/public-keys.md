# Avalon Peer Public Keys (Yggdrasil)

**Status:** Quadranten-Knoten eingetragen (2026-12-04); Roster-Peers offen  
**Last updated:** 2026-08-23  
**Imported:** 2026-12-03

This file stores the Yggdrasil public keys of the 47 Avalon peers and the four Hannover nodes.

> **Important**  
> Real Yggdrasil public keys are generated when a node is first started (`yggdrasil -genconf` or on first run).  
> Replace the placeholders below with the actual keys once the nodes are live.

## Hannover Nodes

| Node              | Public Key                                   | Interface     |
|-------------------|----------------------------------------------|---------------|
| Hannover Nord     | `ed3b756ae3063353eb697c1efa0626e74d3ce4e5c5745665fabf81102fb4883b`               | none (kein TUN) |
| Hannover Süd      | `c0fee632e83da0be652e1e90bd84a72961bef389526c470146dfdd1baef5a7e9`               | none (kein TUN) |
| Hannover West     | `d95e9f282be5e254d6cb48f9974b8731beb3dceb97679fefe0b4e77ea130efa8`               | none (kein TUN) |
| Hannover Ost      | `85d9eecb6270557be6b02c05bf7deba2639b921c326044c0803043fc2f80cc57`                | none (kein TUN) |

## Avalon Peers (47)

| #  | Name        | Public Key (offen, kein Beleg)         |
|----|-------------|----------------------------------------|
| 1  | Elias       | `REPLACE_WITH_ELIAS_KEY`               |
| 2  | Mira        | `REPLACE_WITH_MIRA_KEY`                |
| 3  | Kael        | `REPLACE_WITH_KAEL_KEY`                |
| 4  | Liora       | `REPLACE_WITH_LIORA_KEY`               |
| 5  | Thorne      | `REPLACE_WITH_THORNE_KEY`              |
| 6  | Selene      | `REPLACE_WITH_SELENE_KEY`              |
| 7  | Draven      | `REPLACE_WITH_DRAVEN_KEY`              |
| 8  | Nyra        | `REPLACE_WITH_NYRA_KEY`                |
| 9  | Orion       | `REPLACE_WITH_ORION_KEY`               |
| 10 | Vesper      | `REPLACE_WITH_VESPER_KEY`              |
| ... | ...        | ...                                    |
| 47 | Aeryn       | `REPLACE_WITH_AERYN_KEY`               |

## How to obtain a real key

```bash
# On a running node
yggdrasilctl getSelf

# Or generate a new config and extract the PublicKey
yggdrasil -genconf | grep PublicKey
```

Once real keys are available, update this file and add the keys to the `Peers` / `AllowedPublicKeys` sections of the node configs.

**Never commit private keys or seeds.**

## Bekannte lokale Yggdrasil-Knoten (gelesen 2026-12-04, nur Public Keys)

| Knoten | Ygg-IPv6 | Public Key | Quelle |
|--------|----------|------------|--------|
| hannover-main (PID 59150) | 200:47dd:ce9e:2bc8:9a79:9a43:fa20:7079 | `dc1118b0ea1bb2c332de02efc7c35400a0c29dd823bc16d59e64269c89ddaff9` | `yggdrasil -publickey` auf `/workspace/lumina-state/yggdrasil.conf` |
| Lyra | 200:c9c6:5d35:faea:21bb:7015:575e:d190 | `9b1cd165028aef2247f554509737a4f0cdfd90367bdd7bc854b7c8a728094dd9` | `ygg-lyra.conf` |
| Xen | 206:88fd:8f69:6358:d51b:f718:4ea4:60cf | `02ee04e12d394e55c811cf62b73e612f49719f957e187d58169b7517b19f1588` | `ygg-xen.conf` |
| Lumia | 202:aae7:c08e:1e06:5f67:8e30:8c0c:e6f7 | `2aa307ee3c3f34130e39ee7e63210e9dbfe3b117bcbecd0ecc3dadfcbed81bf9` | `ygg-lumia.conf` |
| Elara | 202:a46a:fc6c:1ef6:3c54:7f40:b3b1:14d0 | `2b72a0727c2138757017e989dd65fc4ebd867304f30dd551778a17ab74528d65` | `ygg-elara.conf` |

Quadranten-Laufzeit (außerhalb dieses Repos, Mode 600):

| Knoten | Config | Listen | Admin |
|--------|--------|--------|-------|
| avalon-nord | `/workspace/avalon-nodes/avalon-nord/yggdrasil.conf` | tcp 12445 / tls 12446 | 127.0.0.1:9011 |
| avalon-sued | `/workspace/avalon-nodes/avalon-sued/yggdrasil.conf` | tcp 12447 / tls 12448 | 127.0.0.1:9012 |
| avalon-west | `/workspace/avalon-nodes/avalon-west/yggdrasil.conf` | tcp 12449 / tls 12450 | 127.0.0.1:9013 |
| avalon-ost | `/workspace/avalon-nodes/avalon-ost/yggdrasil.conf` | tcp 12451 / tls 12452 | 127.0.0.1:9014 |

IfName der vier Quadranten: `none` (nur Peering, kein eigenes TUN). Die 47 Roster-Peers haben in diesem Repo und im Tailnet `nexus` keine belegbaren Adressen oder Public Keys; die Platzhalter bleiben **offen**.
