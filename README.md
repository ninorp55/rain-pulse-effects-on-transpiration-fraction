# Rain pulse effects on transpiration fraction in dryland vs. mesic ecosystems

This repository contains the results of my internship at the Max Planck Institute for Biogeochemistry in Jena (Aug-Oct 2026), during which I investigated the 
transpiration fraction (T/ET) response after rain pulses and subsequent soil moisture drydowns across NEON sites.

The repository contains the following:

- a R Markdown script for processing, analyzing, and visualizing the data
- a Quarto file that can be rendered to PDF containing the corresponding project report
- an Rproject file and `renv` lockfile for package management

## Prerequisites 

In order to run the R script,

- download dataset by [Zahn et al. (2024)](https://zenodo.org/records/12191876) and save it such that the directory "NEONFluxComponents" 
is in the same directory as the R script
- download the [Field Site Table](https://www.neonscience.org/field-sites/explore-field-sites) with site coordinates and metadata from the NEON website, save it in the same directory and ensure the file name contains "Metadata" (default)
- open the R script within the R project (`.Rproj` file)
- set up the virtual environment using `renv` (see below)

Both the R Markdown script and the Quarto report can easily be rendered to PDF/HTML from within RStudio.

### Virtual environment setup

Open the `.Rproj` file and run the following commands and the R script only within this project!

If necessary, install the library `renv` with

```R
install.packages("renv")
```

Load all required packages (using the R console in the opened project) with

```R
renv::restore()
```

(loads the suitable versions of the respective packages as specified in the `renv.lock` files)
