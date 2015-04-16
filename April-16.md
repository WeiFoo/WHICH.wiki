# What I have done
* Tuning WHICH and CART, result is not good(even use the same data set for tuning and testing)!
  * Default parameters for WHICH: refresh = 0.33, beam = 16, alpha = 1, beta = 1000, gamma = 0
  * Corresponding tuning range: refresh = [0,1], beam = [0,50],alpha =[0.0001,1], beta = [0,1000], gamma = [0.0001,1]

# Thoughts
* CART: 
  * **pd** is chose to evaluate CART for tuning: pd/effort is not a choice for sure!
  * BUT, WHY TUNING DOSE NOT HELP?
* WHICH:
  * Bugs: which could lead very bad results!
  *  **pd** is chose to evaluate for tuning, to be consistent with CART
  *
  


