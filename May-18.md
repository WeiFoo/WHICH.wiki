# Issues
* According to [ Data Quality: Some Comments on the NASA Software Defect Data Sets](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=6464273), **mw1** and **KC3** data sets should include **403** and **458** instances, however current [**mw1**](https://terapromise.csc.ncsu.edu:8443/!/#repo/view/head/defect/mccabehalsted/mw/mw1/mw1.arff) and [**KC3**](https://terapromise.csc.ncsu.edu:8443/!/#repo/view/head/defect/mccabehalsted/mw/mw1/mw1.arff) in teraPromise only include **252** and **183** instances, respectively. That explains why the **manualUP** and **manualDown** results for KC3 and wm1 in [last report](https://github.com/WeiFoo/WHICH/wiki/May-10) do not match the paper(at least, THEY SHOULD MATCH!).
* Takeaway:
  * Empirical research or data mining research is so sensitive to the data, WHO can guarantee the data they used is what they expected to use! 
  * We don't know how many papers working on disrupted data sets, however, all results from those paper are quite skeptical!
  * We spend time collecting data for tera-Promise, but, what if some wrong data sets unintentionally collected by the original author that would be extensively used in some domains, WHO will be responsible for the resultant disasters. Original author, us, or no one!
  * It seems that people always want to be respected when using their data sets (cite! cite! cite!!)but never think about the adverse effects of their disrupted/wrong data.
  * Nothing! but may be something here!

# Experiment
* Data : ar3, ar4, ar5, cm1, kc1, kc2, kc3, mw1, pc1( all used by Milton)
* Learner :

 ```
  BEST         # select all the defective instances and sort by loc 
  manualUP     # sort instances by loc
  manualDOWN   # sort instances by loc in reversed order
  WHICH-2      # cpp, bins =2
  WHICH-4      # cpp, bins = 4
  WHICH-8      # cpp, bins = 8
  Micro-20     # cpp, variant of which-2 that learns from 20+20 of def and non defective modules
  C4.5         # use python-weak-wrapper to call J48
  RIPPER       # use python-weak-wrapper to call JRip 
  naive Bayes  # use python-weak-wrapper to call naiveBayes

NOTE: C4.5, RIPPER and naive Bayes are with default settings because no
 further details are mentioned in the original paper
```
* Evaluation: 10 repeats of 3-way cross-evaluation. Each run randomized the order of data 10 times(did as Milton)
* Metric: area ratio of the BEST learner (calculated by trapezoidal rule)

# Results
* [Experiment results](https://github.com/WeiFoo/WHICH/wiki/Results0519)
* [Paper results](https://github.com/WeiFoo/WHICH/wiki/WHICH_results_in_the_paper)

# Observations
* **manualUP** and **manualDown** almost match all the results from the paper.
* **C4.5** and **RIPPER** have several default parameters in J48 and JRip implementation. They may and should have huge effect on the results. Since no details about those parameters in the paper, we can't repeat the results with the default ones.
* **WHICH** does not perform well.


   