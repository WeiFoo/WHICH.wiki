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

# Issues of Cpp
* discretization : [sd](https://github.com/WeiFoo/WHICH/blob/master/CppVersion1.0/cpp/Data.cpp #L220-250)