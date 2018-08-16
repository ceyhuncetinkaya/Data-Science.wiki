# What should I expect from this page?
This page contains statistical foundations for data science.

## Probability
### Binomial Distribution
In binomial distribution
* Trials are independent
* There are only two possible outcomes at each trial
* The probability of "success" in each trial is constant  

_n_ independent trials      
each has probability _p_ of success  
probability of _k_ successes out of _n_ is   
A x B  

where    

the number of outcomes we want, A, is:   
![](https://latex.codecogs.com/gif.latex?\frac{n!}{k!&space;(n-k)!})  

and   

the probability of each outcome, B, is:   
![](https://latex.codecogs.com/gif.latex?p^{k}(1-p)^{n-k})   

**For example:**   
* Pick n Americans in random
* Each has probability _p_ of having insurance
* Let X = number of them with health insurance
* What is P(X=x)?   
P(X=k) = A x B  


