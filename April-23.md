# Summary of C++ WHICH
* set the size of stack (-1 for infinite size)
* always discretize continuous values equal Interval or equalFrequency
* update stack n = 2000 times
  * pick two rules(weighted stochastic picking), generate a new one
  * push into stack
  * every j = 200 will evaluate the best rule, if newbest/oldbest then stop.
* different score type:
  * effort : B1 expression
  * pdpf: B1, but gamma = 0
  * probsupt: pd^2/(pd+pf)
  * pd/effort:  pd/effort
  * ripper: p/(p+n)
  * precision:
  * pd/loc:mPD/(float)mEffort

```
DATA SET: cm1Train.csv, cm1Test.csv

loc                            = [ [ 8 to 423 ](7) ]
Score:0.860462
PD:0.857143
PF:0.139535

iv(g)                          = [ [ 1 to 63 ](7) ]
Score:0.860225
PD:0.571429
PF:0.139535

uniq_op                        = [ [ 11 to 72 ](7) ]
Score:0.837229
PD:0.857143
PF:0.162791

locomment                      = [ [ 6 to 339 ](7) ]
Score:0.906805
PD:0.714286
PF:0.0930233

uniq_opnd                      = [ [ 10 to 314 ](7) ]
Score:0.883568
PD:0.714286
PF:0.116279
```

# Notes
* lift = # of class1 * 2^1 + # of class2 * 2^2
* probsupport = count the frequency of best and rest class for each attribute-value pair.

# Issues of Cpp
* discretization: bins = 7, and one discretization of the attribute is (from coding debug)
```
        [0] = "[ 0 to 43.19 ]"
        [1] = "[ 44.97 to 110.41 ]"
        [2] = "[ 110.41 to 227.43 ]"
        [3] = "[ 158.12 to 440.83 ]"
        [4] = "[ 158.12 to 745.68 ]"
        [5] = "[ 158.12 to 1655.41 ]"
        [6] = "[ 158.12 to 17124.3 ]"
```
[Code is here!!!](https://github.com/WeiFoo/WHICH/blob/master/CppVersion1.0/cpp/Data.cpp#L220-274)