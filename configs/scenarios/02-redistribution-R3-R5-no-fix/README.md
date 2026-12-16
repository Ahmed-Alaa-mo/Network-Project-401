# 02 - Redistribution at R3 and R5, no fix

Experiment: Part B, column 2. This is where the problems appear.

**What is different from the final configs:** both R3 and R5 redistribute with plain `redistribute` commands, no route-maps/tags and no `distance`.

! R3 and R5 (identical)
router eigrp 100
 redistribute ospf 1 metric 10000 100 255 1 1500
router ospf 1
 redistribute eigrp 100 subnets
