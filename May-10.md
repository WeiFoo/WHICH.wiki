# 10 repeats of 3-cross evaluation
For each repeat:

1. generate test data (1 fold) and train data (2 folds) in .arff and .csv(both are and csv including the same data).
```
 for example, cm1 has 495 rows, shuffle the data, divided into groups of A, B, C, each with 165 rows.
Then make a 
```
2. call CPP version of WHICH to train model and test, and write results of effort-pd pairs into local RESULT file
3. call BEST, CART, manualUP, manualDown methods in python and generate effort-pd paris.
4. using trapezoidal rule to calculate the area of AUC for BEST, CART, manualUP, manualDown, WHICH-2, WHICH-4,WHICH-8
5. calculate the area percentage of CART, manualUP, manualDown, WHICH-2, WHICH-4,WHICH-8 over BEST.
 

 
 