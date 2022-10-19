It's quite common to need to compare different distributions. Here we have a few options listed and some resources to read more.

* Kullback-Leibler divergence (a good standard if computable in your case)
* Jensen-Shannon divergence (similar to KL but can be made to be bounded on 0 to 1)
* Wasserstein (good for empirical distributions, but is not bounded)
* Cumulative Jensen-Shannon (compares CDFs rather than PDFs, which can be useful when working with e.g. posterior draws, and can be bounded)
* The Hyvärinen distance (Hyvärinen, [2005](https://www.jmlr.org/papers/v6/hyvarinen05a.html))

Some comparisons are presented in [this paper](https://www.naun.org/main/NAUN/ijmmas/mmmas-49.pdf)

Another class of metrics are integral probability metrics (IPMs), which are in some cases the dual of optimal transport distances. These are more complex to compute than other distances, but usually have nice upper bounds and properties. 