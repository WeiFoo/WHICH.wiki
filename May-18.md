# Issues
* According to [ Data Quality: Some Comments on the NASA Software Defect Data Sets](http://ieeexplore.ieee.org/xpl/articleDetails.jsp?arnumber=6464273), **mw1** and **KC3** data sets should include **403** and **458** instances, however those in teraPromise are **252** and **183**, respectively. That explains why the **manualUP** and **manualDown** results for KC3 and wm1 in [last report](https://github.com/WeiFoo/WHICH/wiki/May-10) do not match the paper(THEY SHOULD MATCH!).
* Take away:
  * Empirical research or data mining research is so sensitive to the data, WHO will guarantee the data used is that we should use! 
  * We don't know how many papers working on disrupted data sets, however, all results from those paper are quite skeptical!
  * We spend time collecting data for tera-Promise, but, what if some wrong data sets unintentionally collected by the original author that would be extensively use in some filed, WHO is responsible for the resultant disasters. Original author, us, or no one!
  * Nothing! but may be something here!

# Experiment
* Data : ar3, ar4, ar5, cm1, kc1, kc2, kc3, mw1, pc1( all used by Milton)
* Learner :

 ```
  BEST, manualUP, manualDOWN, 
  WHICH-2, WHICH-4, WHICH-8
  Micro-20
  C4.5         # use python-weak-wrapper to call J48, JRip and naiveBayes.
  RIPPER       # all are with default settings because no further details
  naive Bayes  # are mentioned about parameters in the original paper
```
* Evaluation: 10 repeats of 3-way cross-evaluation. Each run randomized the order of data 10 times(did as Milton)
* Metric: area ratio of the BEST learner (calculated by trapezoidal rule)

# Results

```
***************ar3***************

rank ,                 name ,    med   ,  iqr 
----------------------------------------------------
   1 ,               RIPPER ,       0  ,    50 (*           ---|              ), 0.00,  0.00,  0.00,  0.48,  0.64
   1 ,              WHICH-2 ,       0  ,    31 (*      --------|---           ), 0.00,  0.00,  0.00,  0.31,  0.77
   1 ,              WHICH-4 ,       0  ,    38 (*        ----- |              ), 0.00,  0.00,  0.00,  0.38,  0.58
   2 ,           NaiveBayes ,      45  ,    34 (-------    *   |--            ), 0.00,  0.31,  0.45,  0.60,  0.75
   2 ,              WHICH-8 ,      47  ,    26 (---------   * -|-------       ), 0.00,  0.36,  0.47,  0.56,  0.94
   2 ,             MICRO-20 ,      50  ,    19 (----------- *  |------        ), 0.00,  0.43,  0.50,  0.60,  0.90
   2 ,                 C4.5 ,      51  ,    29 (--------    * -|              ), 0.00,  0.33,  0.51,  0.59,  0.66
   2 ,             manualUp ,      53  ,    22 (      ---    * |              ), 0.25,  0.39,  0.53,  0.59,  0.66
   3 ,           manualDown ,      61  ,    38 (          -    *   -----      ), 0.40,  0.44,  0.61,  0.75,  0.95
***************ar4***************

rank ,                 name ,    med   ,  iqr 
----------------------------------------------------
   1 ,              WHICH-4 ,      24  ,    48 (-----   *      |----          ), 0.00,  0.16,  0.26,  0.48,  0.66
   1 ,              WHICH-2 ,      27  ,    25 (------    * ---|------        ), 0.00,  0.19,  0.33,  0.41,  0.70
   2 ,              WHICH-8 ,      39  ,    22 (      --     * |-             ), 0.21,  0.27,  0.42,  0.47,  0.57
   2 ,             MICRO-20 ,      43  ,    20 (      -----   *|----          ), 0.21,  0.35,  0.45,  0.52,  0.63
   3 ,           manualDown ,      56  ,     9 (             --|  *----       ), 0.43,  0.51,  0.57,  0.60,  0.73
   3 ,             manualUp ,      56  ,    11 (              -|  *---        ), 0.46,  0.51,  0.59,  0.62,  0.69
   3 ,           NaiveBayes ,      59  ,     9 (             --|--* ----      ), 0.42,  0.58,  0.60,  0.65,  0.77
   3 ,               RIPPER ,      61  ,    20 (           ----|-  *  --      ), 0.38,  0.55,  0.61,  0.72,  0.77
   3 ,                 C4.5 ,      65  ,    17 (             --|--  *  --     ), 0.41,  0.60,  0.66,  0.73,  0.81
***************ar5***************

rank ,                 name ,    med   ,  iqr 
----------------------------------------------------
   1 ,              WHICH-2 ,       0  ,    56 (        *      |-------       ), 0.00,  0.00,  0.30,  0.56,  0.86
   1 ,             MICRO-20 ,      28  ,    41 (       *   ----|-------       ), 0.00,  0.00,  0.29,  0.41,  0.86
   1 ,              WHICH-8 ,      28  ,    38 (       *  -----|              ), 0.00,  0.00,  0.29,  0.38,  0.57
   1 ,                 C4.5 ,      36  ,    61 (            *  |-------       ), 0.00,  0.00,  0.46,  0.61,  0.84
   1 ,              WHICH-4 ,      36  ,    69 (             * |  -----       ), 0.00,  0.00,  0.47,  0.69,  0.86
   1 ,               RIPPER ,      42  ,    57 (            *  |-----         ), 0.00,  0.00,  0.46,  0.58,  0.76
   2 ,           NaiveBayes ,      54  ,    41 (---------     *|   ---        ), 0.00,  0.34,  0.54,  0.69,  0.80
   2 ,             manualUp ,      54  ,    18 (          ---  *  -           ), 0.36,  0.49,  0.56,  0.66,  0.71
   3 ,           manualDown ,      65  ,    19 (             --|  *  ----     ), 0.51,  0.60,  0.65,  0.76,  0.94
***************cm1***************

rank ,                 name ,    med   ,  iqr 
----------------------------------------------------
   1 ,                 C4.5 ,       0  ,    69 (*              |     -------  ), 0.00,  0.00,  0.00,  0.69,  0.91
   1 ,               RIPPER ,       0  ,    22 (*     ---------|-----------   ), 0.00,  0.00,  0.00,  0.22,  0.87
   1 ,              WHICH-2 ,      19  ,    39 (  --  *        |---           ), 0.07,  0.14,  0.22,  0.52,  0.61
   1 ,              WHICH-4 ,      28  ,    23 ( --     * ---  |              ), 0.06,  0.13,  0.29,  0.33,  0.44
   1 ,              WHICH-8 ,      30  ,    15 (    ---  *-    |              ), 0.14,  0.24,  0.31,  0.33,  0.38
   1 ,             MICRO-20 ,      34  ,    16 (   -----  * ---|              ), 0.11,  0.27,  0.34,  0.41,  0.48
   2 ,           manualDown ,      46  ,     7 (            - *|              ), 0.40,  0.43,  0.47,  0.48,  0.52
   3 ,             manualUp ,      60  ,     5 (               | -*-          ), 0.56,  0.58,  0.60,  0.62,  0.67
   3 ,           NaiveBayes ,      61  ,    11 (              -|-- *---       ), 0.46,  0.58,  0.63,  0.67,  0.77
***************kc1***************

rank ,                 name ,    med   ,  iqr 
----------------------------------------------------
   1 ,              WHICH-2 ,      18  ,    46 (  ---  *       |     -        ), 0.05,  0.13,  0.20,  0.55,  0.59
   1 ,              WHICH-8 ,      30  ,     4 (          -*-  |              ), 0.27,  0.30,  0.30,  0.32,  0.35
   1 ,             MICRO-20 ,      34  ,    14 (    -------  * |-             ), 0.11,  0.29,  0.34,  0.40,  0.45
   2 ,           manualDown ,      42  ,     5 (               |*-            ), 0.39,  0.41,  0.43,  0.45,  0.47
   2 ,              WHICH-4 ,      48  ,     5 (               |- *           ), 0.42,  0.46,  0.48,  0.50,  0.51
   3 ,           NaiveBayes ,      64  ,     4 (               |      --*-    ), 0.59,  0.62,  0.64,  0.66,  0.70
   4 ,             manualUp ,      67  ,     2 (               |        - *   ), 0.63,  0.66,  0.68,  0.68,  0.70
   4 ,               RIPPER ,      69  ,     4 (               |       ---*-  ), 0.62,  0.68,  0.69,  0.71,  0.73
   4 ,                 C4.5 ,      70  ,     4 (               |        -- *  ), 0.65,  0.69,  0.70,  0.72,  0.73
***************kc2***************

rank ,                 name ,    med   ,  iqr 
----------------------------------------------------
   1 ,              WHICH-8 ,      39  ,     8 (           - *-|              ), 0.33,  0.37,  0.39,  0.43,  0.46
   1 ,             MICRO-20 ,      46  ,    10 (  -------------|*---          ), 0.11,  0.44,  0.46,  0.51,  0.57
   1 ,           manualDown ,      47  ,     5 (              -|*--           ), 0.41,  0.45,  0.47,  0.49,  0.54
   1 ,              WHICH-2 ,      46  ,    45 (---            |* ----        ), 0.06,  0.12,  0.48,  0.54,  0.62
   1 ,              WHICH-4 ,      48  ,     8 (           ----|*--           ), 0.35,  0.44,  0.48,  0.51,  0.55
   2 ,             manualUp ,      69  ,     5 (               |      - *-    ), 0.64,  0.66,  0.69,  0.71,  0.73
   2 ,           NaiveBayes ,      69  ,    11 (               |     --  *--  ), 0.62,  0.67,  0.70,  0.75,  0.78
   2 ,                 C4.5 ,      70  ,    12 (               |     --  * -  ), 0.60,  0.67,  0.72,  0.78,  0.80
   2 ,               RIPPER ,      71  ,    11 (               |      -- * -- ), 0.62,  0.68,  0.72,  0.77,  0.82
***************kc3***************

rank ,                 name ,    med   ,  iqr 
----------------------------------------------------
   1 ,              WHICH-2 ,      20  ,    22 ( -    * -------|              ), 0.04,  0.10,  0.21,  0.30,  0.57
   2 ,             MICRO-20 ,      36  ,    22 (   -----  * -- |              ), 0.14,  0.28,  0.36,  0.45,  0.50
   2 ,              WHICH-8 ,      42  ,    14 (      ----  *--|              ), 0.22,  0.36,  0.43,  0.47,  0.58
   3 ,           manualDown ,      46  ,     8 (           - *-|              ), 0.40,  0.43,  0.46,  0.50,  0.55
   4 ,              WHICH-4 ,      53  ,    10 (             - * --           ), 0.47,  0.51,  0.54,  0.60,  0.68
   4 ,           NaiveBayes ,      55  ,    13 (            -  * ----         ), 0.42,  0.48,  0.55,  0.60,  0.73
   4 ,             manualUp ,      61  ,     7 (               |  *           ), 0.55,  0.58,  0.62,  0.63,  0.65
   4 ,               RIPPER ,      57  ,    28 (-------------- |   * --       ), 0.00,  0.49,  0.65,  0.73,  0.80
   5 ,                 C4.5 ,      68  ,    20 (            ---|   * ------   ), 0.44,  0.57,  0.68,  0.72,  0.95
***************wm1***************

rank ,                 name ,    med   ,  iqr 
----------------------------------------------------
   1 ,              WHICH-4 ,      11  ,    33 (   *      ---  |              ), 0.00,  0.00,  0.12,  0.33,  0.42
   1 ,              WHICH-2 ,      12  ,    19 (--  *   ------ |              ), 0.00,  0.08,  0.13,  0.25,  0.45
   2 ,              WHICH-8 ,      28  ,    22 (   --    *  ---|              ), 0.11,  0.17,  0.30,  0.37,  0.49
   2 ,             MICRO-20 ,      35  ,    29 (  -----     * -|-             ), 0.08,  0.23,  0.37,  0.44,  0.54
   3 ,               RIPPER ,      43  ,    61 (-----         *|    -----     ), 0.00,  0.17,  0.45,  0.61,  0.79
   3 ,           NaiveBayes ,      44  ,     9 (           -- *|--            ), 0.34,  0.41,  0.44,  0.50,  0.56
   4 ,             manualUp ,      48  ,    14 (             - |* --          ), 0.41,  0.43,  0.49,  0.58,  0.62
   4 ,                 C4.5 ,      50  ,    35 (-----------    | *  -----     ), 0.00,  0.34,  0.53,  0.63,  0.77
   4 ,           manualDown ,      59  ,    19 (             --|-  *-         ), 0.42,  0.52,  0.59,  0.64,  0.67
***************pc***************

rank ,                 name ,    med   ,  iqr 
----------------------------------------------------
   1 ,              WHICH-2 ,      20  ,    13 (  --- * -----  |              ), 0.07,  0.17,  0.21,  0.28,  0.43
   1 ,             MICRO-20 ,      23  ,    19 (  --   * ----- |              ), 0.08,  0.16,  0.24,  0.33,  0.49
   1 ,              WHICH-4 ,      26  ,    10 (    -- * ---   |              ), 0.16,  0.21,  0.26,  0.30,  0.42
   1 ,              WHICH-8 ,      28  ,    13 (     -- * --   |              ), 0.18,  0.26,  0.29,  0.35,  0.41
   2 ,           manualDown ,      44  ,     5 (           - *-|              ), 0.38,  0.41,  0.44,  0.45,  0.52
   3 ,           NaiveBayes ,      54  ,     8 (              -|*-            ), 0.47,  0.50,  0.54,  0.58,  0.62
   4 ,             manualUp ,      60  ,     7 (               |--*           ), 0.55,  0.59,  0.60,  0.63,  0.65
   4 ,               RIPPER ,      68  ,    18 (             --|--  * ----    ), 0.43,  0.62,  0.68,  0.74,  0.87
   5 ,                 C4.5 ,      80  ,    13 (               |   ---  *--   ), 0.62,  0.75,  0.80,  0.82,  0.89
DONE!
```
# PAPER RESULTS
![hehe](https://raw.githubusercontent.com/wiki/WeiFoo/WHICH/0510/p1.png)
![hehe](https://raw.githubusercontent.com/wiki/WeiFoo/WHICH/0510/p2.png)
![hehe](https://raw.githubusercontent.com/wiki/WeiFoo/WHICH/0510/p3.png)
# Observations
* Based on this result, WHICH-2 is not the best one, I haven't repeated WHICH paper results yet!
* manualUP and manualDown got similar results in data sets of cm1,kc1,kc2,pc1

   