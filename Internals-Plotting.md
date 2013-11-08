# Internals: plotting



This document illustrates how plotting is performed in `mrds`. Simply plotting a detection function is relatively straight forward, however when adding covariates and double observer components, this can get complicated.


## Detection function, no covariates

$$
g(x,\theta) = \exp \left( \frac{x^2}{2\sigma^2}\right)
$$


