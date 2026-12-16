# What to fill in - search every file for the word TODO

Run this inside the repo folder to list everything left:
    grep -rn "TODO" .

| File | What you need to do | Who |
|---|---|---|
| README.md | Confirm course code; one line on how stub/totally stubby were done; name the two fixes; 4-6 key findings; GNS3 version; team table (name, GitHub, role); AI-tools line | One person, all members review |
| docs/results-sheet.pdf | Add your 1-page results sheet PDF | Whoever has it |
| configs/README.md | Confirm which stage the saved configs represent | Anyone |
| configs/scenarios/01-... | Paste commands for "R3 only" stage | Member who did it |
| configs/scenarios/02-... | Paste commands for "no fix" stage + describe the problem | Member who did it |
| configs/scenarios/03-... | Write 3-4 sentences on why each fix works | Member who did it |
| configs/scenarios/04-... | Check stub / totally stubby commands match what you typed | Member who did it |
| results/part-a-area-types.md | Fill predictions + results + explanation | Member(s) on Part A |
| results/part-b-redistribution.md | Same for Part B | Member(s) on Part B |
| results/part-c-summarisation.md | Same for Part C | Member(s) on Part C |
| results/img/ | Add screenshots, link them from the tables | Everyone |

Already done for you: .gitignore, topology + GNS3 screenshot, assignment text, R1-R6 configs, PC startup files, portable GNS3 project (no IOS image).

Before the first push:
1. Confirm there is no .bin/.image file in the folder (the .gitignore blocks them anyway).
2. Decide public vs private (the assignment forbids sharing between groups).
3. Each member should commit their own files from their own account.
