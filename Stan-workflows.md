# Rstan

You'll likely want to use the latest RStan:
```{r}
# run the next line if you already have rstan installed
# remove.packages(c("StanHeaders", "rstan"))

install.packages("rstan", repos = c("https://mc-stan.org/r-packages/", getOption("repos")))
```

The `posterior` package has plenty of utility functions for working with posterior draws, including the latest diagnostics.

# CmdStanR

CmdStanR is more up to date than RStan, but not available on CRAN:

```{r}
devtools::install_github("stan-dev/cmdstanr")

cmdstanr::install_cmdstan()

# test the example, if it doesn't work on triton do `module load gcc` and reopen R
cmdstanr::cmdstanr_example()

```

There's slight syntax difference from RStan:
```
m <- cmdstan_model("path/to/model_code.stan")

f <- m$sample(data = ...)
```


`posterior` is very useful here too.

# Python

# Julia

