# What I have done!
* Fix several bugs in cpp and make cpp version works
* Test on different data sets.

# Experiments
* In all the following experiments, alpha = 1, beta = 1000, gamma = 0.

## Default CM1 data set in cpp
* defects in testing:7/50
* defects in training:42/448

*N = 2
![heheh](https://raw.githubusercontent.com/wiki/WeiFoo/WHICH/0430/2.png)

*N=4,8, the same results
![heheh](https://raw.githubusercontent.com/wiki/WeiFoo/WHICH/0430/1.png)

## My generating data CM1

* defects in testing:3/50
* defects in training:46/448

*N = 2
```
4.914 12.2031 22.6044 35.7084 
0 25 25 25 
loc                            = [ [ 56 to 423 ](8) ]
Score:0.25
PD:0.25
PF:0.75
```
*N = 4
No rules!

## My generating data CM1
* defects in testing:9/100
* defects in training:40/398

*N = 2
![heheh](https://raw.githubusercontent.com/wiki/WeiFoo/WHICH/0430/4.png)
*N = 4
```
3.02829 
16 
loccodeandcomment              = [ [ 0 to 0 ](3) ]
AND locomment                  = [ [ 15 to 339 ](4) ]
Score:0
PD:0.166667
PF:0
```

*N = 8
![heheh](https://raw.githubusercontent.com/wiki/WeiFoo/WHICH/0430/3.png)

# Observation:
* results more depend on the distribution of data sets
* the performance of N = 2 is better than N= 4 or 8 can not be verified right now.

# Next
* cross-evaluation!