# What should I expect from this page?
This page contains statistical foundation for data science.

## Probability
### A. Binomial Distribution
In binomial distribution;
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

**Interesting Facts**
* The mean of the binomial distribution, or the expectation of the binomial distribution is  
![](https://latex.codecogs.com/gif.latex?E\left&space;(&space;x&space;\right&space;)&space;=&space;np)  
So you have _n_ independent trials each with the probability of success _p_, the mean is _n_ times _p_.
* And then the spread of that distribution, the spread of the binomial, the variance of it is  
![](https://latex.codecogs.com/gif.latex?Var\left&space;(&space;x&space;\right&space;)&space;=&space;np(1-p))  

### B. Poisson Distributions  
The Poisson distribution is a limiting version of the binomial distribution, when   
![](https://latex.codecogs.com/gif.latex?np\rightarrow&space;\lambda)    
![](https://latex.codecogs.com/gif.latex?P(X=x)=\frac{e^{-\lambda&space;}}{x!}\lambda^{x})   
* Poisson distribution is useful for modeling rare events  
* Useful for modeling waiting times for independent events

**Interesting Facts**  
* The mean is  
![](https://latex.codecogs.com/gif.latex?E(X)=\lambda)  
* The spread is  
![](https://latex.codecogs.com/gif.latex?Var(X)=\lambda)   

### C. Continuous Probability Distributions   



