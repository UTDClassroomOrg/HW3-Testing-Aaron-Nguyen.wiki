### B. Generate functional test case based on functional description.
The function average(int k, int[] list) calculates the average of the first k elements of the integer array list. If k is greater than the array's length, it averages all elements. If k <= 0 or the array is empty, it returns 0.

| Test Case ID | Scenario | Input | Expected Output | Reasoning |
| --- | -------- | --- | --- | --- |
| TC1 | Average of k elements | list={10,20,30,40,50}; k=3; | 20 | Averages first 3 elements
| TC2 | k = 0, invalid input | list={10,20,30}; k=0; | 0 | Invalid k, returns 0
| TC3 | k < 0, invalid input | list={5,10,15}; k=-2; | 0 | Negative k, returns 0
| TC4 | k exceeds array length | list={4,8}; k=6; | 6 | Averages entire array
| TC5 | Array contains one element | list={7}; k=7; | 7 | Single-element array
| TC6 | Empty list, valid k | list={}; k=3; | 0 | Empty array, returns 0
| TC7 | Exact array size as k | list={3,6,9,12}; k=7; | 7 | Full list average
| TC8 | Average of only first element | list={100,200,300}; k=100; | 100 | Averages first element

