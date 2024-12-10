| Test Case ID | Boundary| Input | Expected Output | Reasoning |
| --- | -------- | --- | --- | --- |
| TC1 | k = 0 (Below Min) | list={10,20,30}; k=0; | 0 | k <= 0 returns 0
| TC2 | k = 1 (Minimum) | list={10}; k=1; | 10 | Smallest valid k value
| TC3 | k = list.length (Max) | list={1,2,3}; k=3; | 2 | Full list average
| TC4 | k = list.length + 1 (Exceed) | list={1,2,3}; k=4; | 2 | Exceeding list length
| TC5 | Empty list, valid k | list={}; k=2; | 0 | Empty list returns 0
| TC6 | Single-element list, k = 1 | list={100}; k=1; | 100 | Single-element average
| TC7 | Single-element list, k > list.length | list={50}; k=2; | 50 | Exceeding k uses full list