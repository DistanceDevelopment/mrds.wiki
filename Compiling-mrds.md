Instructions (from Jeff) for compiling mrds:
 
1. if Windows install rtools from the CRAN site and let it add the rtools directory to your path; not needed for Mac.
2. install devtools package in R
3. Follow instructions with devtools to create a file .Rpackages in your Documents directory.  I've attached mine. You'll want to change directory from what mine is.

Jeff's .Rpackages:

```
list(
    default = function(x) {
      file.path("c:/Users/JLaake/git", x, x)
    }
)
```

4. If you use the above then, set up mrds source directory in a directory called mrds. So it will look like
```
mrds
   mrds
      r
     man
      ...
```
5. Inside R, type 
```
library(devtools)
load_all("mrds")
install()
```

Note: Doing `check()` as part of the devtools process will run the tests as well as the routine R ones. 

A useful resource for package development is [Hadley Wickham's R development wiki](https://github.com/hadley/devtools/wiki/).