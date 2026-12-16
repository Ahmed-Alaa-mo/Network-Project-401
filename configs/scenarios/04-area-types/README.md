# 04 - Area types (normal / stub / totally stubby)

Experiment: Part A.

```
! Stub:            R2 and R4
router ospf 1
 area 1 stub

! Totally stubby:  R4 stays "area 1 stub"; R2 (the ABR) adds no-summary
router ospf 1
 area 1 stub no-summary
```

TODO: check these against what you actually typed and fix anything different. Also note whether you reloaded or just waited for adjacency to re-form.
