Welcome everyone to MATRIX Metabolomics BaseCamp

This wiki page will instruct you how to use the BATL program for targeted lipid identification.

## Requisite software

Let's begin by downloading and installing the 3 big software packages needed for BATL to work on your machine.

### R (the language which BATL is written in)

* Install the latest version of [R](https://utstat.toronto.edu/cran/) (through University of Toronto mirror) here
  * Download link for [Linux (find your right distro)](https://utstat.toronto.edu/cran/bin/linux/)
  * Download link for [MAC OS X version R-4.0.3](https://utstat.toronto.edu/cran/bin/macosx/R-4.0.3.pkg)
  * Download link for [Windows R-4.0.3](https://utstat.toronto.edu/cran/bin/windows/base/R-4.0.3-win.exe)
* Follow the instructions to install R on your machine

### RStudio (the integrated development environment to make it easier to handle code)

* Install the latest version of [RStudio](https://rstudio.com/products/rstudio/download/#download) here
  * Download link for [Linux/Ubuntu 16](https://download1.rstudio.org/desktop/xenial/amd64/rstudio-1.3.1093-amd64.deb)
  * Download link for [MAC OS X](https://download1.rstudio.org/desktop/macos/RStudio-1.3.1093.dmg)
  * Download link for [Windows](https://download1.rstudio.org/desktop/windows/RStudio-1.3.1093.exe)

### BATL (the R package itself)

* Install the latest version of [BATL](https://github.com/jchitpin/BATL) here
  * Download link [here](https://github.com/jchitpin/BATL/raw/master/batl_2.05.1.tar.gz)

## Familiarizing yourself with RStudio

You should see something similar to the image below when you open RStudio for the first time.

![https://hbs-rcs.github.io/R_Intro-gapminder/rstudio-ide/](https://hbs-rcs.github.io/R_Intro-gapminder/fig/rstudio_ide_3panel.png)

1. The left pane is the *interactive console* where you can run code.
2. The upper right pane is the *environment* and *history* which keeps track of the variables and codes submitted to the console
3. The lower right pane shows you many things not limited to the files in the current working directory on your machine and plots

Code is often saved into a *script* which is a file containing your codes which can be run all at once. Try the shortcut `Ctrl+Shift+N` or going to `File -> New File -> R Script`. You'll see the left pane will split into an upper script pane and a lower console pane.

![https://hbs-rcs.github.io/R_Intro-gapminder/rstudio-ide/](https://hbs-rcs.github.io/R_Intro-gapminder/fig/rstudio_ide_4panel.png)

## Installing the R BATL package in RStudio

BATL requires some R packages to be installed on your machine. These packages are:
* data.table
* doFuture
* future
* foreach
* igraph
* openxlsx
* progressr

These packages can be done in two ways
* Type the following into the console `install.packages(c("data.table", "doFuture", "future", "foreach", "igraph", "openxlsx", "progressr"))`
* Go to `Tools -> Install Packages...` and type in the packages above for installation

![gui_install](https://user-images.githubusercontent.com/28490322/98384543-e26e0900-201b-11eb-8568-e9dd9a1e8bdb.png)


Now, the BATL package needs to be installed. Once again, there are two ways to do this
* Type the following into the console `install.packages("/path_to_file/batl_X.XX.X.tar.gz", repos = NULL, type="source", dependencies = TRUE)`. Make sure you replace `/path_to_file/batl_X.XX.X.tar.gz` with the full directory and path to the BATL file. For Windows users, **use** `/` **instead of** `\` to separate file paths.
* Go to `Tools -> Install Packages...` and select the BATL package for local installation

![gui_install_batl](https://user-images.githubusercontent.com/28490322/98385220-bdc66100-201c-11eb-91b8-a5a50105cf0d.png)

If installation fails, read the red error messages and check if you have correctly installed the package dependencies. Reach out for help if needed :)

##


## Instructions

Display general documentation:  
* ``help(package = "batl") # Opens help panel in RStudio``

Open BATL vignette:
* ``vignette(package = "batl", topic = "batl-Introduction")``