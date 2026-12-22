# Enterprise Routing: Multi-Area OSPF + EIGRP Redistribution

> Academic project for **CS401** , completed by a team of six students.

Multi-area OSPF and EIGRP redistribution lab built in GNS3 with six Cisco c3725 routers and two VPCS hosts. It covers stub and totally stubby areas, route summarisation, and fixing routing loops and suboptimal paths when two routing domains meet at two border routers.

![Topology](docs/topology_GNS3.png)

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
4. **Stub, then totally stubby** area 1. We configured `area 1 stub` on R2 and R4, then `area 1 stub no-summary` on the ABR (R2). This cut R4's routing table from 13 routes (normal) to 10 (stub) to 7 (totally stubby), and R4 reached the rest of the network through a default route from R2.
5. **Summarisation at the ABR:** R2 advertises R4's four loopbacks as one route (`area 1 range 172.16.0.0 255.255.252.0`).
6. **Two fixes for dual-border redistribution problems** (see `configs/R3.cfg` and `configs/R5.cfg`):
   - **Route tags with route-maps** fix *route feedback*. Routes from EIGRP get tag 100 and routes from OSPF get tag 200, and each border router denies the tag on the way back, so a route never returns to the protocol it came from.
   - **Administrative distance** (`distance eigrp 90 100`) fixes *suboptimal routing*. It lowers the distance of EIGRP external routes from 170 to 100, below OSPF's 110. R3 and R5 then reach the EIGRP networks directly through R6 instead of through the other border router.
  




## Key findings

1. **Stub and totally stubby areas shrink R4's database and routing table.** With area 1 normal, R4 held 2 Type 1, 1 Type 2, 3 Type 3, 2 Type 4 and 13 Type 5 LSAs, with 13 routes. As a stub area, the Type 4 and Type 5 LSAs disappeared and R2 injected a default route (0.0.0.0), leaving 4 Type 3 LSAs and 10 routes. As totally stubby, only one Type 3 LSA remained (the default route) and the table dropped to 7 routes.
2. **Reachability still works through the default route.** In a normal area, PC1 reached PC2 and 192.168.100.1 through specific routes (O E2). In both stub and totally stubby areas, R4 no longer knew 192.168.100.0/24 and forwarded the traffic to its ABR (R2) through the default route.
3. **With redistribution at R3 only, there is a single point of failure.** R3 was the only path into the EIGRP domain, so PC1 lost PC2 when the R3-R6 link failed.
4. **With two border routers and no fix, two problems appear.** First, routes could be redistributed back into the protocol they came from (OSPF -> EIGRP -> OSPF and EIGRP -> OSPF -> EIGRP). Second, R5 reached 192.168.100.0/24 through OSPF (AD 110) via R3, because the EIGRP external route has AD 170, instead of using its direct link to R6.
5. **Route tags fix the feedback problem.** R3 and R5 tag EIGRP-origin routes with 100 and OSPF-origin routes with 200, and deny the matching tag when redistributing back. No routes returned to their original protocol after the fix.
6. **Changing the EIGRP administrative distance fixes the suboptimal path.** With `distance eigrp 90 100`, the external EIGRP distance drops from 170 to 100, below OSPF's 110. R3 and R5 now reach the EIGRP networks directly through R6 (172.31.36.2 and 172.31.56.2). PC1 still reached PC2 through R5 when the R3-R6 link failed.
7. **Summarisation did not change R1's SPF count in our test.** We predicted R1's SPF run count would increase without the summary. In fact, flapping a loopback on R4 raised R2's count (29 to 30 without the summary, 33 to 34 with it), while R1 stayed at 20 in both cases. The change is an inter-area (Type 3) update, which R1 handles with a partial route calculation instead of a full SPF run. The `area 1 range` summary on R2 still hides the individual /24 changes from area 0.
## Repository layout

| Path | What is in it |
|---|---|
| `configs/` | Final running configs of R1-R6 and the PC startup files |
| `configs/scenarios/` | What changes between experiment stages |
| `results/` | Experiment tables: predictions vs. measured results |
| `docs/` | Original assignment, topology, GNS3 screenshot, results sheet |
| `gns3/` | Portable GNS3 project (no IOS image) |

## How to run it

1. Install GNS3 (Version : 2.2.61).
2. Obtain a Cisco **c3725** IOS image yourself (it is not included) and create a c3725 template. Calculate an Idle-PC value.
3. *File -> Import portable project* and choose `gns3/Project-M401.gns3project`.
4. Start all nodes. Configs load automatically from the saved startup configs. To apply one by hand, paste the matching file from `configs/`.


## Team

| Member | GitHub | LinkedIn |
|:---|:---:|:---:|
| Ahmed Mostafa | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/AhmedMostafa203) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmed-mostafa-abdulrahman-0149533a0) |
| Ahmad Alaa | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Ahmed-Alaa-mo) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmadalaamo/) |
| Ahmed Reda | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/areda04) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/areda04/) |
| Hammad Ahmed | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/hammadahmedx15-stack) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](LINKEDIN_LINK) |
| Mustafa Eid | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/MustafaEid926) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mustafaeid412/) |
| Mahmoud Emam | [![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Emam15) | [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mahmoud-ahmed-a92302369/) |

## Notes

- AI tools used: was like a helper with us in the commands .
- Original task description: [`docs/assignment.md`](docs/assignment.md).
- Full experiment sheet with screenshots (Notion): [P2 Enterprise Routing](https://app.notion.com/p/P2-Enterprise-Routing-4335a995e72c804e99f3c2dab8f5f07d?source=copy_link)

