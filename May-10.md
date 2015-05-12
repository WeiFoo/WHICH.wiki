# 10 repeats of 3-cross evaluation
## PSEUDO CODE
```
    for k in range(10):
      data=["cm1","wm1","kc1","kc2","kc3","pc1"]
      for one in data:
        testTrain = [(test0,train0),(test1,train1),(test2,train2)] # 3-way cross evaluation
        for (test,train) in testTrain:
           call: which-2,which-4,which-8 in cpp ( actually, it's the executable file)
           call: Best, manualUP,manualDown,CART in python
           collect all the effort-pd coordinates for each learner, each data set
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
notes: for my experiment, test0.csv(train0.csv) for learners in python and 
test0.arff(train0.arff) for learners in cpp, both of them are exactly the
same data but in different formats!
```
with each testing-training data set (e.g., test0,train0),

2. call CPP version of WHICH to train model and test, and write results of effort-pd pairs into a local RESULT file
3. call python version of BEST, CART, manualUP, manualDown methods and generate effort-pd pairs.
4. use **trapezoidal rule** to calculate the area of AUC for BEST, CART, manualUP, manualDown, WHICH-2, WHICH-4,WHICH-8
5. calculate the area percentage of CART, manualUP, manualDown, WHICH-2, WHICH-4,WHICH-8 over BEST.

## EXPERIMENT RESULTS

* **Please duplicate this tab before proceeding**
* the ranks here are reversed! the higher, the better, different from the paper
* median is the area percentage over BEST
* Go to see results in fullscreen->[link](https://raw.githubusercontent.com/wiki/WeiFoo/WHICH/0510/results.txt)
```
**************cm1***************

rank ,                 name ,    med   ,  iqr 
----------------------------------------------------
   1 ,                 CART ,      22  ,    13 (     --   *----|              ), 0.12,  0.18,  0.24,  0.27,  0.37
   2 ,              WHICH-2 ,      26  ,    31 (  ----       * |  --------    ), 0.07,  0.16,  0.33,  0.45,  0.64
   2 ,              WHICH-8 ,      31  ,    14 (        --  *  |--            ), 0.19,  0.24,  0.31,  0.36,  0.43
   2 ,              WHICH-4 ,      35  ,    12 (  ----------  *|-----         ), 0.07,  0.30,  0.36,  0.39,  0.51
   3 ,           manualDown ,      46  ,    10 (               |-  * -        ), 0.37,  0.41,  0.46,  0.50,  0.54
   4 ,             manualUp ,      60  ,     9 (               |      -- * -  ), 0.53,  0.58,  0.60,  0.64,  0.68
***************kc1***************

rank ,                 name ,    med   ,  iqr 
----------------------------------------------------
   1 ,              WHICH-8 ,      30  ,     3 (          --*- |              ), 0.26,  0.30,  0.30,  0.31,  0.35
   2 ,                 CART ,      34  ,     7 (           -- *|-             ), 0.26,  0.32,  0.35,  0.38,  0.41
   3 ,           manualDown ,      42  ,     5 (               |-*            ), 0.39,  0.41,  0.43,  0.45,  0.47
   3 ,              WHICH-4 ,      45  ,     6 (               |-  *-         ), 0.36,  0.43,  0.45,  0.48,  0.52
   3 ,              WHICH-2 ,      48  ,    47 (--             |    *---      ), 0.02,  0.06,  0.48,  0.51,  0.58
   4 ,             manualUp ,      67  ,     3 (               |          - * ), 0.64,  0.65,  0.67,  0.68,  0.70
***************kc2***************

rank ,                 name ,    med   ,  iqr 
----------------------------------------------------
   1 ,              WHICH-8 ,      40  ,     9 (           --- |*--           ), 0.29,  0.36,  0.40,  0.44,  0.48
   1 ,                 CART ,      42  ,    10 (             --|* ---         ), 0.33,  0.40,  0.43,  0.46,  0.54
   2 ,              WHICH-4 ,      47  ,    14 (           ----|-  * --       ), 0.30,  0.45,  0.49,  0.55,  0.58
   2 ,           manualDown ,      48  ,     9 (               |-  *--        ), 0.41,  0.44,  0.48,  0.52,  0.56
   2 ,              WHICH-2 ,      55  ,    10 (    -----------|----  *--     ), 0.11,  0.52,  0.56,  0.59,  0.65
   3 ,             manualUp ,      68  ,     7 (               |        --* - ), 0.62,  0.66,  0.68,  0.71,  0.75
***************kc3***************

rank ,                 name ,    med   ,  iqr 
----------------------------------------------------
   1 ,              WHICH-8 ,       1  ,     3 (*-             |              ), 0.00,  0.00,  0.02,  0.03,  0.07
   2 ,              WHICH-4 ,      27  ,    12 (     ---  *--  |              ), 0.16,  0.22,  0.28,  0.32,  0.38
   3 ,                 CART ,      36  ,    22 (     ---     * |-----         ), 0.14,  0.22,  0.36,  0.42,  0.58
   3 ,           manualDown ,      38  ,     7 (           -- *|-             ), 0.32,  0.36,  0.38,  0.42,  0.47
   4 ,              WHICH-2 ,      54  ,    29 (      ---------|-   *--       ), 0.17,  0.48,  0.55,  0.58,  0.64
   5 ,             manualUp ,      71  ,     6 (               |       -- *-  ), 0.63,  0.68,  0.72,  0.74,  0.77
***************wm1***************

rank ,                 name ,    med   ,  iqr 
----------------------------------------------------
   1 ,              WHICH-8 ,       1  ,    13 (   *-          |              ), 0.00,  0.00,  0.10,  0.13,  0.17
   2 ,                 CART ,      21  ,    18 (   --  *  ---- |              ), 0.10,  0.17,  0.23,  0.32,  0.42
   2 ,              WHICH-4 ,      25  ,     4 (      - *-     |              ), 0.19,  0.23,  0.26,  0.27,  0.30
   3 ,              WHICH-2 ,      50  ,     5 (          -----| *            ), 0.31,  0.48,  0.50,  0.52,  0.55
   4 ,           manualDown ,      51  ,    13 (              -| *  ----      ), 0.41,  0.49,  0.53,  0.60,  0.73
   4 ,             manualUp ,      54  ,    13 (             --|- *--         ), 0.40,  0.50,  0.54,  0.58,  0.65
***************pc***************

rank ,                 name ,    med   ,  iqr 
----------------------------------------------------
   1 ,              WHICH-4 ,      20  ,    10 (    ---  * ----|-             ), 0.10,  0.16,  0.20,  0.26,  0.38
   2 ,              WHICH-2 ,      21  ,    15 (    ---   *  --|-----------   ), 0.10,  0.17,  0.23,  0.31,  0.61
   2 ,              WHICH-8 ,      26  ,     7 (      ---- * --|              ), 0.14,  0.24,  0.26,  0.30,  0.36
   3 ,                 CART ,      37  ,     6 (              -|* ------      ), 0.32,  0.35,  0.37,  0.41,  0.55
   4 ,           manualDown ,      43  ,     4 (               |  -*-         ), 0.41,  0.42,  0.43,  0.45,  0.47
   5 ,             manualUp ,      60  ,     5 (               |         - *  ), 0.57,  0.58,  0.60,  0.62,  0.63
DONE!

```
## PAPER RESULTS
![hehe](https://raw.githubusercontent.com/wiki/WeiFoo/WHICH/0510/p1.png)
![hehe](https://raw.githubusercontent.com/wiki/WeiFoo/WHICH/0510/p2.png)
## Observations
* Based on this result, WHICH-2 is not the best one, I haven't repeated WHICH paper results yet!
* manualUP and manualDown got similar results in data sets of cm1,kc1,kc2,pc1

## What's NEXT
* At this time, I still can't reject the paper! I would like spend two more days to check all the logics of the codes. Make sure the code is working as what I'm understanding. I need consecutive blocks of time to do this.
* as possible as I can, to make it bug free.
* Since I changes some codes in cpp that are obvious bugs(e.g., discretization, calculate pf.), I probably willrun the original code, no any changes to the logics of the code, and see whether I can get a different results!
* I hear any advice from my adviser!



 
 