It's quite common to need to compare different distributions. Here we have a few options listed and some resources to read more.

* Kullback-Leibler divergence (a good standard if computable in your case)
* Jensen-Shannon divergence (similar to KL but can be made to be bounded on 0 to 1)
* Cumulative Jensen-Shannon (compares CDFs rather than PDFs, which can be useful when working with e.g. posterior draws)

Some comparisons are presented in [this paper](https://www.naun.org/main/NAUN/ijmmas/mmmas-49.pdf)