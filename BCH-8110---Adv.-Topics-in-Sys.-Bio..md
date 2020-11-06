Welcome everyone to MATRIX Metabolomics BaseCamp

This wiki page will instruct you how to use the BATL program for targeted lipid identification.

## Requisite software

Let's begin by installing the 3 big software packages needed for BATL to work on your computer.

### R (the language which BATL is written in)

* Install the latest version of [R](https://utstat.toronto.edu/cran/) (through University of Toronto mirror) here
    * Download link for [Linux (find your right distro)](https://utstat.toronto.edu/cran/bin/linux/)
    * Download link for [MAC OS X version R-4.0.3](https://utstat.toronto.edu/cran/bin/macosx/R-4.0.3.pkg)
    * Download link for [Windows R-4.0.3](https://utstat.toronto.edu/cran/bin/windows/base/R-4.0.3-win.exe)
* Follow the instructions to install R on your computer

### RStudio (the integrated development environment to make it easier to handle code)

* Install the latest version of [RStudio](https://rstudio.com/products/rstudio/download/#download) here
    * Download link for [Linux/Ubuntu 16](https://download1.rstudio.org/desktop/xenial/amd64/rstudio-1.3.1093-amd64.deb)
    * Download link for [MAC OS X](https://download1.rstudio.org/desktop/macos/RStudio-1.3.1093.dmg)
    * Download link for [Windows](https://download1.rstudio.org/desktop/windows/RStudio-1.3.1093.exe)

### BATL (the R package itself)

* Install the latest version of [BATL](https://github.com/jchitpin/BATL) here
    * Download link [here](https://github.com/jchitpin/BATL/raw/master/batl_2.05.1.tar.gz)

## A primer on using RStudio

![Test](https://hbs-rcs.github.io/R_Intro-gapminder/fig/rstudio_ide_3panel.png)

![](https://lh3.googleusercontent.com/proxy/57Bgi43PXShkcsNsnFxxU_Trhxts7lzOQtU4n1OaKRynJ24pJ8KtvhNSF5VDczEulLiSahfWT-SMcoM7F364Dr3ur8xi-TW9RZA)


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