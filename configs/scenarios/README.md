# scenarios/

One folder per experiment stage. Each folder has a `README.md` with the commands used for that stage and what changed compared to the final configs in `configs/`.

| Folder | Experiment | Stage |
|---|---|---|
| `01-redistribution-R3-only` | Part B | Redistribution at R3 only |
| `02-redistribution-R3-R5-no-fix` | Part B | Redistribution at R3 and R5, no fix |
| `03-redistribution-fixed` | Part B | Redistribution at R3 and R5, with route tags and `distance eigrp 90 100` |
| `04-area-types` | Part A | Normal, stub and totally stubby area 1 |
