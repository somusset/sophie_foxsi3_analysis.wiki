These lines and procedures are used to create maps of gaussian density estimation of FOXSI images. This is done for individual images. One can then addition images or densities for several detectors.

### KDE

Kernel Density Estimation is a technique similar to histograms, but does not take a particular binning. Instead, each data point is associated with a Kernel of a given bandwidth bw.

In this case, I used gaussian kernels because IDL has a function returning a 2D gaussian with a specified width, it is easy to do.

