# Summary of C++ WHICH
* set the size of stack (-1 for infinite size)
* set the minimum improvement required per -check picks, stopping criteria
* set how may picks in a row before a -mp case is checked.
* always discretize continuous values equal Interval or equalFrequency
* only put promising(with higher score) rules into the stack, not ALL candidate rules as I did now
* update stack n = pick times
  * pick two rules(weighted stochastic picking), generate a new one
  * push into stack
  * every # of check will evaluate the best rule, if improved (newest/oldbest - 1 > target) then stop.
* different score type:
  * effort : B1 expression
  * pdpf: B1, but gamma = 0
  * probsupt: pd^2/(pd+pf)
  * pd/effort:  pd/effort
  * ripper: p/(p+n)
  * precision:
  * pd/loc:mPD/(float)mEffort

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