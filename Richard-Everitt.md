## An overview of noisy MCMC and SMC

Abstract:
The development of "exact approximate” Monte Carlo methods, in which unbiased estimates of densities are used within Markov chain Monte Carlo (MCMC) or sequential Monte Carlo (SMC) algorithms without loss of exactness, is one of the most important recent innovations in the field. This talk gives an overview of work on “inexact approximations” or “noisy” methods, where (often low variance) alternatives to unbiased approximations are used instead. In all cases the exactness of the algorithm is lost, but in some cases this proves to be insignificant compared to computational savings or improved variance of estimates produced by finite runs. In the context of many applied researchers accepting the use of other approximate methods (such as approximate Bayesian computation) further investigation of the use of noisy methods is warranted.

This talk is based on two papers:
- [Noisy Monte Carlo: Convergence of Markov chains with approximate transition kernels](http://arxiv.org/abs/1403.5496) (for noisy MCMC)
- [Bayesian model comparison with intractable likelihoods](http://arxiv.org/abs/1504.00298) (for noisy importance sampling and SMC)