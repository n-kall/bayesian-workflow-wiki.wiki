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

# Pre-Configured Stan Image

Given the multitude of installation approaches and optimisations available for Stan and its interfaces, we've put together a Docker image with the latest versions of `cmdstanr` and `rstan` installed and maximally optimised.

Triton's interface to Containers (e.g., Docker) is Singularity, which can also run Docker containers with no extra configuration.

## Preparation

### Singularity Cache

By default, Singularity will use your home folder to store the downloaded image and as a build cache. However, this will use up your storage quota almost immediately. Instead, we'll configure Singularity to use your scratch (work) directory for this. In the terminal run the following commands:
```sh
# Set environment variables in .bashrc so they are loaded when opening shell
echo "export APPTAINER_CACHEDIR=\$WRKDIR/singularity_cache" >> ~/.bashrc
echo "export SINGULARITY_CACHEDIR=\$WRKDIR/singularity_cache" >> ~/.bashrc

# Set the environment variables for the current session
source ~/.bashrc

# Create the cache directory
mkdir $APPTAINER_CACHEDIR
```



The above only needs to be run once.

## Using the Image

Using the Docker image requires minimal changes to an existing analysis script. As an example, take the following script which executes an R analysis without the image:
```sh
#!/bin/bash
#SBATCH --time=00:10:00
#SBATCH --cpus-per-task=3
#SBATCH --mem=1G
#SBATCH --output=./out/experiment.out

# Set the number of OpenMP-threads to 1,
# as we're using parallel for parallelization
export OMP_NUM_THREADS=1

# Run R scripts
srun Rscript ./R/experiment.R
```

To run this analysis using the image, we simply replace the `srun` command with a call to the Singularity container:
```sh
#!/bin/bash
#SBATCH --time=00:10:00
#SBATCH --cpus-per-task=3
#SBATCH --mem=1G
#SBATCH --output=./out/experiment.out

# Set the number of OpenMP-threads to 1,
# as we're using parallel for parallelization
export OMP_NUM_THREADS=1

# Run R scripts
singularity run -B /scratch,/m,/l,/share docker://andrjohns/stan-triton Rscript ./R/experiment.R
```

The command:
```sh
singularity run -B /scratch,/m,/l,/share docker://andrjohns/stan-triton
```

Will download the Stan Docker image to the newly-created cache directory, convert it to a Singularity image that Triton can run, and then execute the `Rscript` command within the container. The `-B /scratch,/m,/l,/share` option mounts Triton's filesystems within the image so that you can access your work directory, and so that `cmdstanr` can access the CmdStan installation in `/scratch/cs/bayes_ave`.

The first call to `singularity` will take a few minutes to complete this downloading and conversion process. However, the result is then cached in the directory that you created earlier, so subsequent calls are almost immediate.

## Command Alias

The added `singularity run ...` command can be a little verbose, and there is the risk of typos or missing options. To simplify this, you can create an "alias" which replaces the verbose call with something simpler. In your terminal, run:
```sh
# Configure the Triton filesystems to be mounted in the image
echo "export SINGULARITY_BIND=/scratch,/m,/l,/share" >> ~/.bashrc

# Create aliases analogous to 'srun' and 'sinteractive'
# The "$@" will allow us to pass additional arguments to the alias when calling
echo "srun_stan() { singularity run \"\$@\" docker://andrjohns/stan-triton ; }" >> ~/.bashrc
echo "sinteractive_stan() { singularity shell \"\$@\" docker://andrjohns/stan-triton ; }" >> ~/.bashrc

# Make aliases available in current session
source ~/.bashrc
```

Alternatively for zsh:

```
# User specific aliases and functions
export APPTAINER_CACHEDIR=$WRKDIR/singularity_cache
export SINGULARITY_CACHEDIR=$WRKDIR/singularity_cache
export SINGULARITY_BIND=/scratch,/m,/l,/share
srun_stan() { singularity exec docker://andrjohns/stan-triton "$@"; }
sinteractive_stan() { singularity shell "$@" docker://andrjohns/stan-triton ; }
export APPTAINER_CACHEDIR=$WRKDIR/singularity_cache
export SINGULARITY_CACHEDIR=$WRKDIR/singularity_cache
export R_LIBS_USER=$WRKDIR/r-singularity


```


This has now created the `srun_stan` alias to replace the `singularity run ...` call (note again that you only need to run this once). Now when you want to change your Triton scripts to use the image, you would simply change:
```sh
srun Rscript ./R/experiment.R
```
to:
```sh
srun_stan Rscript ./R/experiment.R
```

## Using an External R Package Directory

While it is possible to pass an external R package directory to the image by specifying the `R_LIBS_USER` environment variable, for example:
```sh
srun-stan --env R_LIBS_USER=$HOME/R/x86_64-pc-linux-gnu-library/4.1 ...
```

You are likely to run into errors, as the R packages would have been compiled against different system files and libraries than are available in the image. 

If you need additional R packages not available in the image, you have two options. Firstly, you can open a PR to add the libraries to the image itself: https://github.com/andrjohns/stan-triton/

Alternatively, you can build the R packages under the Stan image and have them stored in a local library in your home/work directory that the image can then re-use later.

First, create a folder where you want to store your R packages, the following examples will use your work directory:
```sh
mkdir -p $WRKDIR/r-singularity
```

Next, call the Stan image specifying this directory as an R package library and then launch an R session:
```sh
sinteractive_stan --env R_LIBS_USER=$WRKDIR/r-singularity
R
```

You'll be able to see your local directory included in the list of package library locations:
```r
> .libPaths()
[1] "/scratch/work/johnsoa2/r-singularity"
[2] "/home/stan_triton/R/library"         
[3] "/usr/local/lib/R/site-library"       
[4] "/usr/lib/R/site-library"             
[5] "/usr/lib/R/library"  
```

Now, any R packages that you install while in the image will be installed to your local work directory folder and available across repeated calls to the image.