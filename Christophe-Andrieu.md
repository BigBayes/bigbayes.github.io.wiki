# Christophe Andrieu

## Scaling up Gibbs samplers for large but incomplete datasets

Prompted by the challenges posed by the desire to analyse ever growing and complex datasets, there has recently been renewed interest in reducing the computational complexity of Markov chain Monte Carlo methods in the statistical/machine learning literature. In this paper we contribute to the area a novel complexity reduction technique for the Gibbs sampler, when used in the context of a broad class of statistical models involving latent---or missing---data, whose size grows with the number of observations. Our approach exploits the fact that some of the costly conditional distributions involved in the implementation of the Gibbs sampler can be accurately approximated with computationally cheaper alternatives, whose parameters can be learnt on the fly.

(work with Jakub Kominiarczuk)