These lines and procedures are used to create maps of gaussian density estimation of FOXSI images. This is done for individual images. One can then addition images or densities for several detectors.

### KDE

Kernel Density Estimation is a technique similar to histograms, but does not take a particular binning. Instead, each data point is associated with a Kernel of a given bandwidth bw.

In this case, I used gaussian kernels because IDL has a function returning a 2D gaussian with a specified width, it is easy to do.

### Commands

test_gaussian, data=data_lvl2_d2, map=map2
test_gaussian, data=data_lvl2_d3, map=map3
test_gaussian, data=data_lvl2_d4, map=map4
test_gaussian, data=data_lvl2_d5, map=map5

mapcdte = map5
mapcdte.data = map3.data+map5.data
mapsi = map2
mapsi.data = map2.data+map4.data


aiafile = 'C:\Users\SMusset\aia\2018\aia.lev1.94A_2018-09-07T17_24_59.12Z.image_lev1.fits'
fits2map, aiafile, aiamap

loadct, 0
plot_map, aiamap, /log, xr=[-200,1000], yr=[-600,600], /limb, chars=2
sophie_linecolors
plot_map, mapsi, /over, levels=[0.6,0.7,0.8]*max(mapsi.data), color=5
plot_map, mapcdte, /over, levels=[0.6,0.7,0.8]*max(mapcdte.data), color=3


