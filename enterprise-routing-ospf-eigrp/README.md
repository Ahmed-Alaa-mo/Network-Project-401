# Enterprise Routing: Multi-Area OSPF + EIGRP Redistribution

> Academic project for **M401** (TODO: confirm course code and name), completed by a team of six students.

Multi-area OSPF and EIGRP redistribution lab built in GNS3 with six Cisco c3725 routers and two VPCS hosts. It covers stub and totally stubby areas, route summarisation, and fixing routing loops and suboptimal paths when two routing domains meet at two border routers.

![Topology](docs/topology.png)

## Topology

| Device | Interface | IP address | Domain |
|---|---|---|---|
| R1 | Fa0/0, Fa0/1, Fa1/0 | 10.0.12.1/30, 10.0.13.1/30, 10.0.15.1/30 | OSPF area 0 |
| R2 | Fa0/0 / Fa0/1 | 10.0.12.2/30 / 10.1.24.1/30 | OSPF area 0 / area 1 (ABR) |
| R3 | Fa0/0 / Fa0/1 | 10.0.13.2/30 / 172.31.36.1/30 | OSPF area 0 / EIGRP 100 (border) |
| R4 | Fa0/0, Fa0/1, Lo1-Lo4 | 10.1.24.2/30, 172.16.10.1/24, 172.16.0-3.1/24 | OSPF area 1 |
| R5 | Fa0/0 / Fa0/1 | 10.0.15.2/30 / 172.31.56.1/30 | OSPF area 0 / EIGRP 100 (border) |
| R6 | Fa0/0, Fa0/1, Fa1/0, Lo1 | 172.31.36.2/30, 172.31.56.2/30, 172.31.6.1/24, 192.168.100.1/24 | EIGRP 100 |
| PC1 | e0 | 172.16.10.10/24 (gw 172.16.10.1) | area 1 |
| PC2 | e0 | 172.31.6.10/24 (gw 172.31.6.1) | EIGRP |

Router IDs: R1 = 1.1.1.1 ... R6 = 6.6.6.6.

## What we implemented

1. **Two OSPF areas + EIGRP AS 100.** R4's loopbacks use `ip ospf network point-to-point` so they are advertised as /24 instead of /32.
2. **R6 Lo1 as an EIGRP external route** (via `redistribute connected` on R6).
3. **Two-way redistribution** between OSPF and EIGRP, first at R3 only, then at R3 and R5.
4. **Stub, then totally stubby** area 1. TODO: one sentence on the commands used.
5. **Summarisation at the ABR:** R2 advertises R4's four loopbacks as one route (`area 1 range 172.16.0.0 255.255.252.0`).
6. **Two fixes for dual-border redistribution problems:** TODO: name the two methods you used and which problem each one solves (see `configs/R3.cfg` and `R5.cfg`).

## Key findings

TODO: 4 to 6 bullet points. Copy the most interesting results from `results/` (for example: LSA types removed in a totally stubby area, what happened to R5's route to 192.168.100.0/24 before and after the fix, SPF run count with and without the summary).

## Repository layout

| Path | What is in it |
|---|---|
| `configs/` | Final running configs of R1-R6 and the PC startup files |
| `configs/scenarios/` | What changes between experiment stages |
| `results/` | Experiment tables: predictions vs. measured results |
| `docs/` | Original assignment, topology, GNS3 screenshot, results sheet |
| `gns3/` | Portable GNS3 project (no IOS image) |

## How to run it

1. Install GNS3 (TODO: version you used).
2. Obtain a Cisco **c3725** IOS image yourself (it is not included) and create a c3725 template. Calculate an Idle-PC value.
3. *File -> Import portable project* and choose `gns3/Project-M401.gns3project`.
4. Start all nodes. Configs load automatically from the saved startup configs. To apply one by hand, paste the matching file from `configs/`.

## Team

| Member | GitHub | Role / what they worked on |
|---|---|---|
| TODO | @TODO | TODO |
| TODO | @TODO | TODO |
| TODO | @TODO | TODO |
| TODO | @TODO | TODO |
| TODO | @TODO | TODO |
| TODO | @TODO | TODO |

## Notes

- AI tools used: TODO (write exactly what you wrote on the results sheet, or delete this line if none).
- Original task description: [`docs/assignment.md`](docs/assignment.md).
