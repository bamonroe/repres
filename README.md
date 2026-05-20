# repres

An R package to aid in **(rep)**roducible **(res)**earch. Creates a local R library and package repository for your project so that analyses can be replicated years later, even as packages on CRAN change or disappear.

## The Problem

R packages evolve and can break code that relied on older behavior. Reproducing an analysis years later often fails because the required package versions are no longer available.

## The Solution

`repres` installs all packages needed for an analysis into a local R library and creates a local R repository from the downloaded packages. When a project is "done", both directories are committed and shipped with the project. A future user only needs a compatible version of R.

## Installation

```r
devtools::install_github("bamonroe/repres")
```

## Usage

```r
library(repres)

# Copy the repres.R file into your project directory
kickstart()
```

Then in your project scripts:

```r
# Source the repres functions
source("repres.R")

# Set the location of the R_library directory (defaults to current dir)
top_level_dirs("../")

# Now just use R as usual — libraries are installed locally
library(ggplot2)
```

## License

GPL (>= 3)
