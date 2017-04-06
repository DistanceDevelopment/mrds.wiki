# Getting the latest version of `mrds`

CRAN only allows packages to be updated infrequently (due to them having to be checked by hand). I often make fixes more frequently (and then often forget to update the CRAN package).

To ensure you have the latest version of `mrds`, install [Hadley](http://had.co.nz/)'s [devtools](https://github.com/hadley/devtools) package:

```
install.packages("devtools")
```

then install `mrds` from github:

```
library(devtools)
install_github("DistanceDevelopment/mrds")
```

Then you have a shiny new version of `mrds` on your computer.