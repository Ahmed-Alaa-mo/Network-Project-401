# configs/

`R1.cfg` to `R6.cfg` are the **saved startup configs** from the GNS3 project, and `PC1.vpc` / `PC2.vpc` are the VPCS startup files.

The router files are the saved startup configs of the final state of the lab: area 1 is a **normal** area, redistribution runs at **both R3 and R5** with the fixes applied (route tags and `distance eigrp 90 100`), and R2 summarises R4's loopbacks with `area 1 range`. The other experiment stages are described in `scenarios/`.
