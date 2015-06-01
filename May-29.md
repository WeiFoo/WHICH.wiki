# Tuning WHICH
 * Some details: 10 repeats 3-way cross evaluation, for each evaluation, I tuned WHICH( so, totally, it takes around 14 hours to run each experiment).

  ```
With 3-way cross evaluation, for each evaluation, data sets are divided as follows
Testing data:  1/3 of the original data. 
Tuning data: 1/3 of the 2/3 original data.
Training data: the remaining 2/3 of the 2/3 original data. 
```

# EXP1
 * DE: life = 5, np = 10, stop criteria: if the best score of this generation is not improved than the previous generation, lose life.
 * Tune: alpha=(0~1), gamma=(0~1), improvements=(0~0.5), bins=(2~20) [**beta= 1000, not tuned**, corresponding 
range is listed for each paramter]

```
improvement: this parameter is a threshold(or stop criteria), 
when a new rule generated that can improve the old score by 0.2(default), 
then stop generating new rules, return that rule as the best.
```

 * results:-->[link](https://github.com/WeiFoo/WHICH/wiki/result0527)
 * tuned parameters for which in each evaluation: -->[link](https://raw.githubusercontent.com/wiki/WeiFoo/WHICH/0529/0527optimal_parameters.txt)
 * paper results: -->[link](https://github.com/WeiFoo/WHICH/wiki/WHICH_results_in_the_paper)
   
# EXP2
* DE: life = 5, np = 10, stop criteria: if the best score of this generation is not improved than the previous generation, lose life.
* Tune: alpha=(0~1),beta= (0~1), gamma=(0~1), improvements=(0~0.5), bins=(2~20)[**beta is tuned**]
* results:-->[link](https://github.com/WeiFoo/WHICH/wiki/result0528)
* tuned parameters for which in each evaluation: -->[link](https://raw.githubusercontent.com/wiki/WeiFoo/WHICH/0529/0528optimal_parameters.txt)
* paper results: -->[link](https://github.com/WeiFoo/WHICH/wiki/WHICH_results_in_the_paper)

# EXP3(NEW)

* DE: life = 5, **np = 50**, stop criteria: if the best score of this generation is not improved than the previous generation, lose life.
* Tune: alpha=(0~1),beta= (0~1), gamma=(0~1), improvements=(0~0.5), bins=(2~20)[**beta is tuned**]
* results:-->[link](https://github.com/WeiFoo/WHICH/wiki/result0601)
* tuned parameters for which in each evaluation: -->[link](https://raw.githubusercontent.com/wiki/WeiFoo/WHICH/0601/0601optimal_parameters.txt)
* paper results: -->[link](https://github.com/WeiFoo/WHICH/wiki/WHICH_results_in_the_paper)

# Conlucsion
* Tuning does not help a lot, in the sense that no tuned-WHICH in any data set outperforms all other typical learners(NB,C4.5, Ripper).
* Can't verify the paper's result.
* tuning WHICH is not good as expected.