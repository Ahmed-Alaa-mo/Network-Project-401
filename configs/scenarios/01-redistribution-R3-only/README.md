# 01 - Redistribution at R3 only

Experiment: Part B, column 1 ("Border at R3 only").

**What is different from the final configs:** R5 does not redistribute; only R3 does.

! R3
router eigrp 100
 redistribute ospf 1 metric 10000 100 255 1 1500
router ospf 1
 redistribute eigrp 100 subnets

! R5: no redistribution configured
