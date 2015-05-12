# 10 repeats of 3-cross evaluation
For each repeat:

1. 3-cross evaluation: generate test data (1/3) and train data (the rest 2/3) in .arff and .csv(both arff and csv have the same data).

```
 for example, cm1 has 495 rows, for each repeat, shuffle the data,
 divided into groups of A, B, C, each with 165 rows.
 then the test and train data are generated as:
 test0:A, train0:B+C
 test1:B, train1:A+C
 test2:C, train2:A+B
notes: for my experiment, test0.csv for python and 
test0.arff for cpp are the same data but with different formats!
```
2. call CPP version of WHICH to train model and test, and write results of effort-pd pairs into a local RESULT file
3. call python version of BEST, CART, manualUP, manualDown methods and generate effort-pd pairs.
4. use **trapezoidal rule** to calculate the area of AUC for BEST, CART, manualUP, manualDown, WHICH-2, WHICH-4,WHICH-8
5. calculate the area percentage of CART, manualUP, manualDown, WHICH-2, WHICH-4,WHICH-8 over BEST.
 

 
 