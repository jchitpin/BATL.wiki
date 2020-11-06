MATRIX Metabolomics BaseCamp

## Requisite software

### R

* Install the latest version of [R](https://utstat.toronto.edu/cran/) (through University of Toronto mirror)
    * Download link for [Linux](https://utstat.toronto.edu/cran/bin/linux/)
    * Download link for [MAC OS X](https://utstat.toronto.edu/cran/bin/macosx/)
    * Download link for [Windows](https://utstat.toronto.edu/cran/bin/windows/)
* Follow the instructions to install R on your computer

### RStudio
* Install the latest version of [RStudio]()
    * Download link for [Linux/Ubuntu 16](https://download1.rstudio.org/desktop/xenial/amd64/rstudio-1.3.1093-amd64.deb)
    * Download link for [MAC OS X](https://download1.rstudio.org/desktop/macos/RStudio-1.3.1093.dmg)
    * Download link for [Windows](https://download1.rstudio.org/desktop/windows/RStudio-1.3.1093.exe)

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