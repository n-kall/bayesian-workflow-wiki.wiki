# So you want to use Triton ...

Well the first thing to do is set up Triton. Thankfully, there already exists [a great resource](https://scicomp.aalto.fi/triton/quickstart/) from the Aalto scientific computing guys.

## Interfacing with Triton

One can either choose to work solely through the command line, or can [seamlessly integrate with VSCode](https://code.visualstudio.com/docs/remote/ssh-tutorial) by SSH.

## Conda environments

It is naturally best practice to use environments when dealing with as complex a beast as Triton. This goes for both `python` and `R`. In both cases, one must specify the package installation locations. A comprehensive tutorial can be found [here](https://scicomp.aalto.fi/triton/apps/python-conda/). If using `R`, packages can be listed as

```
# environment.yml
name: my_project
channels:
 - conda-forge
dependencies:
 - r-base
 - r-brms
 - r-tidyverse
 - r-devtools
```

and then an environment created by running

```sh
module load miniconda
conda env create --file environment.yml
```

these environments are then activated by each individual shell script in turn by adding

```sh
module load miniconda
source activate my_project
```

## A general project template

All of the main work should be executed from one's `/scratch/work/` directory since it has higher memory than the root folder. A nice template structure for an individual project might look like (with `.conda_envs` and `.conda_pkgs` initialised automatically by following [this tutorial](https://scicomp.aalto.fi/triton/apps/python-conda/))

```
/scratch/work/
├── .conda_envs
├── .conda_pkgs
└── my_project
    ├── data
    │   └── experiment_data.csv
    ├── img
    │   └── experiment.pdf
    ├── R
    │   └── experiment.R
    ├── out
    │   └── experiment.out
    ├── shell
    │   └── experiment.sh
    └── environment.yml
```

wherein our `experiment.R` file runs an experiment, perhaps something of the form

```r
set.seed(300416)

# define experiment function 
experiment <- function (mu) {
  y <- rnorm(100, mu, 1)
  res <- data.frame(y = y, mu = mu)
  return (res)
}

# define different values
mus <- c(0, 1, 10)

# perform experiment
res <- parallel::mcMap(
  f = experiment, 
  mu = mus,
  # user the number of CPUs defined in shell
  mc.cores = Sys.getenv('SLURM_CPUS_PER_TASK')

# concatenate experiment results
df <- do.call("rbind", res)

# write the table
setwd("/scratch/work/<my-user-name>/<project-root>")
csv_name <- paste0("./data/experiment_data.csv")
ff <- file(csv_name, open="w")
write.table(df, file = ff, sep = ",", row.names = FALSE)
close(ff)
```

This script is then called by the shell file

```sh
#!/bin/bash
#SBATCH --time=00:10:00
#SBATCH --cpus-per-task=3
#SBATCH --mem=1G
#SBATCH --output=./out/experiment.out

# Set the number of OpenMP-threads to 1,
# as we're using parallel for parallelization
export OMP_NUM_THREADS=1

# Load the version of R you want to use
module load miniconda
source activate my_project

# Run R scripts
srun Rscript ./R/experiment.R
```

### Saving data

Note in this above example that for a parallelised process we first concatenate the data from all parallel runs before writing to csv. This is helps avoid confusion in memory access.

# Cookiecutter template

To set up a research project utilizing Triton, you can use [this](https://github.com/LeeviLindgren/cookiecutter-R-triton) cookiecutter template to initialize a directory with (roughly) the structure proposed. In nutshell, cookiecutter creates projects from templates (template = cookiecutter) and aims to reduce the amount of boilerplate code you need to write. 

You can install cookiecutter with pip:
```
pip install cookiecutter
``` 
and then run 
```
cookiecutter gh:LeeviLindgren/cookiecutter-R-triton
``` 
on the folder in which you wish to create the new project. Cookiecutter will ask you to fill in some details such as your name and the project name. Cookiecutter will create a new directory with the name you provided with a `README.md`-file which should help get you started. For instance, it shows how you can run an example job in Triton (or any other cluster using Slurm.)
