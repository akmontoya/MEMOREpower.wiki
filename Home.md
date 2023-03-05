# Power Analysis for MEMORE Models
This repo contains scripts for conducting power analysis for models fit with [MEMORE](github.com/akmontoya/memore). Currently only scripts for mediation analysis are available. 

The R script (WSmedpowerscript.R) can be opened in R, and run in it's entirety to define a function called WSmedpower. 

The function uses Monte Carlo simulation to generate samples of a fixed size with certain populations properties as set by the arguments in the function.

There are 11 arguments available for this function:
* nsims: number of simulations to run (default is 1000)
* boots: number of bootstrap samples (default is 0, which doesn't run bootstrap analysis)
* MCsamples: number of monte carlo samples (default is 0, which does run Monte Carlo analysis)
* alpha: level of test, acceptable type I error rate (default is 0.05)
* N: sample size to test
* corm: correlation among repeated measurements of mediator
* cory: correlation among repeated measurements of outcome
* aest: a-path estimates standardized by SD(M)
* best: b-path estimate standardized by SD(M) and SD(Y)
* cest: c-path estimate standardized by SD(Y)
* dest: d-path estimate standardized by SD(M) and SD(Y)

An example command line would be
`WSmedpower(nsims = 5000, boots = 0, MCsamples = 0, alpha = 0.05, N = 100, corm = .22, cory = .32, aest = -.44, best = -.34, cest = .39, dest = 0)`

This sets the file to run 5000 simulations. When both boots and MCsamples are set the zero, only the joint significance method will be output. F[Fossum & Montoya (2022)](https://psyarxiv.com/5tm2x/) suggests that the joint significance method provides a good approximation to power for the percentile bootstrap confidence interval if regression assumptions are met. 

The output of this function provides 3 numbers: JointSig, Bootstrap, and MonteCarlo. These are the proportion of significant indirect effects for the Joint Significance Test, Percentile Bootstrap Confidence Interval, and Monte Carlo Confidence interval respectively. These numbers are output as proportions, so an output of .90 would be 90% power. 
