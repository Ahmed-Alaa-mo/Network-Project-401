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

**Why route tags work.** When a border router redistributes a route into the other protocol, it stamps the route with a tag: 100 for routes that came from EIGRP and 200 for routes that came from OSPF. The route-map in the opposite direction denies the tag it would meet on the way back, so a route cannot be redistributed back into the protocol it started in. This stops the loops OSPF -> EIGRP -> OSPF and EIGRP -> OSPF -> EIGRP between R3 and R5.

**Why the administrative distance change works.** An EIGRP external route has a default administrative distance of 170, which is worse than OSPF's 110. Without a fix, R5 preferred the copy of 192.168.100.0/24 learned through OSPF from R3 over its direct link to R6. With `distance eigrp 90 100`, the external distance becomes 100, so it beats OSPF and R3 and R5 each reach the EIGRP networks directly through R6.
