# What I have done
* Tuning WHICH and CART, result is not good(even use the same data set for tuning and testing)!
  * Default parameters for WHICH: refresh = 0.33, beam = 16, alpha = 1, beta = 1000, gamma = 0
  * Corresponding tuning range: refresh = [0,1], beam = [0,50],alpha =[0.0001,1], beta = [0,1000], gamma = [0.0001,1]
  * CART: max_features, max_depth, min_samples_split, min_samples_leaf as usual
train : ant1.3, test:1.7
![heheh](https://raw.githubusercontent.com/wiki/WeiFoo/WHICH/0416/37.png)
train : ant1.4, test:1.7
![heheh](https://raw.githubusercontent.com/wiki/WeiFoo/WHICH/0416/47.png)
train : ant1.5, test:1.7
![heheh](https://raw.githubusercontent.com/wiki/WeiFoo/WHICH/0416/57.png)

# Thoughts
* CART: 
  * **pd** is chose to evaluate CART for tuning: pd/effort is not a choice for sure!
  * BUT, WHY TUNING DOSE NOT HELP?
* WHICH:
  * Bugs: which could lead very bad results!
  *  **pd** is chose to evaluate for tuning, to be consistent with CART
  * Improvements:
     * B measure, is it?
     * improve pd, precision, accuracy. Right now, the results.....

  