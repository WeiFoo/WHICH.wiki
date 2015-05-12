# 10 repeats of 3-cross evaluation
## PSEUDO CODE
```
    result = []
    for k in range(10):
      data=["cm1","wm1","kc1","kc2","kc3","pc1"]
      for one in data:
        testTrain = [(test0,train0),(test1,train1),(test2,train2)] # 3-way cross evaluation
        for (test,train) in testTrain:
           call: which-2,which-4,which-8 in cpp ( actually, it's the executable file)
           call: Best, manualUP,manualDown,CART in python
           collect all the effort-pd coordinates
    use Trapezoidal rule to calculate area
    calculate area percentage over BEST
    call scott-knott to generate final results


          
          
```
## DETAILS
**For each repeat:**

1. generate 3 groups of testing and training data(3-cross evaluation): 
```
 for example, cm1 has 495 rows, for each repeat, shuffle the data,
 divided into groups of A, B, C, each with 165 rows.
 then the test and train data are generated as:
 test0:A, train0:B+C
 test1:B, train1:A+C
 test2:C, train2:A+B
notes: for my experiment, test0.csv for learners in python and 
test0.arff for learners in cpp, both of them are exactly the same data but in different formats!
```
with each testing-training data set (e.g., test0,train0),

2. call CPP version of WHICH to train model and test, and write results of effort-pd pairs into a local RESULT file
3. call python version of BEST, CART, manualUP, manualDown methods and generate effort-pd pairs.
4. use **trapezoidal rule** to calculate the area of AUC for BEST, CART, manualUP, manualDown, WHICH-2, WHICH-4,WHICH-8
5. calculate the area percentage of CART, manualUP, manualDown, WHICH-2, WHICH-4,WHICH-8 over BEST.


 
 