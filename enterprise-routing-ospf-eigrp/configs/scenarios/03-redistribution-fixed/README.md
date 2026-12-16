# 03 - Redistribution at R3 and R5, fixed

Experiment: Part B, column 3. These are the fixes already present in `R3.cfg` and `R5.cfg`.

**Fix 1 - route tags (stop routes returning to the domain they came from).** Same on R3 and R5:

```
route-map OSPF-TO-EIGRP deny 10
 match tag 200
route-map OSPF-TO-EIGRP permit 20
 set tag 100
route-map EIGRP-TO-OSPF deny 10
 match tag 100
route-map EIGRP-TO-OSPF permit 20
 set tag 200
router eigrp 100
 redistribute ospf 1 metric 10000 100 255 1 1500 route-map OSPF-TO-EIGRP
router ospf 1
 redistribute eigrp 100 subnets route-map EIGRP-TO-OSPF
```

**Fix 2 - administrative distance (reach EIGRP networks directly, not through the other border router):**

```
router eigrp 100
 distance eigrp 90 100
```

TODO: in 3 to 4 sentences, explain in your own words why each fix works (you will be asked in the demo).
