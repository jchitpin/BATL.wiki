MATRIX Metabolomics BaseCamp

## Requisite software

* Install the latest version of [R](https://utstat.toronto.edu/cran/) (through University of Toronto mirror)
    * This is the download link for [Linux](https://utstat.toronto.edu/cran/bin/linux/)
    * This is the download link for [MAC OS X](https://utstat.toronto.edu/cran/bin/macosx/)
    * This is the download link for [Windows](https://utstat.toronto.edu/cran/bin/windows/)


* Download the latest batl_X.XX.X.tar.gz 

* (Optional:) Install [RStudio](https://rstudio.com/)
* In the R/RStudio console:
  * ``install.packages("/path_to_file/batl_X.XX.X.tar.gz", repos = NULL, type="source", dependencies = TRUE)``
  * If installation fails, install the package dependencies manually
  
## Instructions

Display general documentation:  
* ``help(package = "batl") # Opens help panel in RStudio``

Open BATL vignette:
* ``vignette(package = "batl", topic = "batl-Introduction")``