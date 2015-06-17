## Scaling Bayesian Inference for Gaussian Processes using the Stochastic Gradient Langevin Dynamics algorithm


There is a growing interest in scalable Bayesian inference methods based on "mini-batches", namely methods that combine computations carried out on subsets of the data without introducing any bias in the inference process.
The Stochastic Gradient Langevin Dynamics (SGLD) algorithm [Welling and Teh, ICML, 2011], for example, uses mini-batches to estimate the gradient of the log-likelihood unbiasedly.
The appeal of SGLD is that, at the expenses of introducing an asymptotically vanishing amount of bias, inference can be carried out without having to compute the likelihood and without the need to compute the gradient of the log-likelihood exactly, resulting in tremendous computational savings.

The applicability of SGLD and many other inference methods based on mini-batches hinges on the factorisation properties of the likelihood.
When this is not the case, these methods cannot be directly applied.
Statistical models based on Gaussian Processes (GPs) offer a perfect example of a flexible and interpretable class of models where the marginal likelihood does not factorise, but reducing computational complexity is highly desirable given that traditional likelihood-based inference scales with the cube of the number of data.
A variety of approximations have been proposed to tackle this problem, but it is not possible to quantify the amount of bias that they introduce.

This work proposes Bayesian inference for GP regression using an adaptation of SGLD where an unbiased estimate of the gradient of the log-marginal likelihood can be obtained by solving dense linear systems only.
This has the enormous advantage that dense linear systems can be solved iterating matrix-vector products that scale with the square of the number of data and are highly parallelisable.
Furthermore, a novel unbiased linear systems solver is developed to accelerate the unbiased estimation of the gradient of the log-marginal likelihood needed by SGLD.
The results demonstrate the possibility to enable scalable and exact (in a Monte Carlo sense) Bayesian inference for Gaussian processes.

<a href="http://jmlr.org/proceedings/papers/v37/filippone15.pdf" target=_blank>ICML Paper</a>

<a href="http://www.dcs.gla.ac.uk/~maurizio/Talks/bibid15_oxford.pdf" target=_blank>Slides</a> (open with acrobat reader to see the animations)