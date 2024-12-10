### Partition for k (Input Size):
P1: k <= 0 (Invalid range, returns 0)

P2: 0 < k <= list.length (Valid range, partial average)

P3: k > list.length (Whole list average)

### Partition for list (Array Content):
L1: Empty list (list.length == 0)

L2: Single-element list (list.length == 1)

L3: Multiple elements (list.length > 1)

| Test Case ID | Partition| Input | Expected Output | Reasoning |
| --- | -------- | --- | --- | --- |
| TC1 | P1, L3 | list={10, 20, 30}; k=-1; | 0 | k <= 0 invalid case
| TC2 | P1, L1 | list={}; k=0; | 0 | Empty list, k <= 0
| TC3 | P2, L3 | list={5, 10, 15}; k=2; | 7 | Partial average
| TC4 | P2, L2 | list={7}; k=1; | 7 | Single-element average
| TC5 | P3, L3 | list={1, 2, 3}; k=4; | 2 | Whole list average
| TC6 | P3, L1 | list={}; k=3; | 0 | Exceeding k, empty list
| TC7 | P2, L3 | list={4, 6, 8, 10}; k=3; | 6 | Exact k list length
| TC8 | P2, L3 | list={5, 10, 15, 20}; k=5; | 12 | k > list.length