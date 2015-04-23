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

iv(g)                          = [ [ 1 to 63 ](7) ]
Score:0.400208
PD:0.571429
PF:0.6

locomment                      = [ [ 6 to 339 ](7) ]
Score:0.555737
PD:0.714286
PF:0.444444

loc                            = [ [ 8 to 423 ](7) ]
Score:0.500484
PD:0.857143
PF:0.5

uniq_opnd                      = [ [ 10 to 314 ](7) ]
Score:0.50026
PD:0.714286
PF:0.5

total_op                       = [ [ 26 to 1261 ](7) ]
AND loc                        = [ [ 8 to 423 ](7) ]
Score:0.50026
PD:0.714286
PF:0.5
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