# nftables Firewall — Segmented Subnets

A stateful nftables firewall built and tested on physical machines, running on a router between two private subnets.

## Network Layout
```
Client subnet                Router / Firewall              Server subnet
Node 2 ──┐                                                ┌── Node 4 (web server)
Node 3 ──┴────────────── [ nftables firewall ] ────────────┘
Head node ── SSH management ──▶ Router
```

## Design
- Base chains: `input`, `output`, `forward`, plus two regular chains: one separating SSH rules from clients, and one for rules allowing only Node 2.
- Default policies: **input = deny**, **forward = deny**, **output = accept**.
- Stateful filtering: established/related traffic allowed; invalid traffic dropped and counted.

## Rules
| Chain | Traffic | Action |
|---|---|---|
| Forward | SSH, Node 2 → Node 4 | Allow |
| Forward | Ping (ICMP), Node 2 → Node 4 | Allow |
| Forward | Web connections, Nodes 2–3 → Node 4 | Allow |
| Forward | SSH, Node 3 → Node 4 | Log + Drop |
| Input | Ping, Node 2 → Router | Allow |
| Input | SSH, Head node → Router | Allow |
| Input/Forward | Established/related | Allow |
| — | Invalid traffic | Drop + Count |

## Testing
Validated allowed and denied paths with `ping`, `ssh`, and `curl` from each node, and confirmed behavior using nftables counters and logs (including the logged Node 3 → Node 4 SSH denial).

## What I Learned
Default-deny design, chain organization, stateful connection tracking, and verifying a security control with both traffic tests and counters/logs — not just assuming the rules work.
