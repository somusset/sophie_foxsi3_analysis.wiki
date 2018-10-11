To launch the FOXSI3 analysis, you need to have:  
* an updated version of init_param (with parameter names needed for FOXSI3)
* an updated version of foxsi.pro (with a working option for year=2018)
* the file 'param2018_20181003'
* the file 'data_180907_111001_lvl2_preliminary_nopointing.sav'

Then do `foxsi,2018` to load the parameters and level2 data.

## Target summary

First, we want to look at the number of counts and average countrate for each target and each position.

    foxsi3_target_summary, total_counts=total_counts, good_events=good_events, bad_events=bad_events, avg_rate_total=avg_rate_total, avg_rate_good=avg_rate_good, loud=0

Where:
* `total_counts[k,j]` is the total number of events for detector k and target j
* `good_events[k,j]` is the number of good events for detector k and target j
* `bad_events[k,j]` is the number of bad events for detector k and target j
* `avg_rate_total[k,j]` is average rate of events for detector k and target j
* `avg_rate_good[k,j]` is the average rate of good events for detector k and target j

To plot some of the correlations between those quantities, one can call `foxsi3_plot_summary_targets.pro`.

## Lightcurves

To plot the lightcurves, you need to update the function foxsi_lc.pro to accept year=2018. Once it is done, you can call the procedure:

    lc0 = foxsi_lc(data_lvl2_d0, dt=10, year=2018)

Note that by default only events with energy between 4 and 15 keV will be taken into accounts. However, there is no selection of good events only the keyword /good is set.

To plot the lightcurve, you can use the procedure foxsi3_plot_lightcurves_and_errors, that will plot the lightcurve and the error (square root of the value) and save it as png.

    foxsi3_plot_lightcurves_and_errors, lc0, 0, /saveplots, dir='C:\Users\SMusset\Documents\GitHub\FOXSI3-analysis\'

### Wrapper

Create all the plots for a given time bin by calling:

     foxsi,2018  
     foxsi3_produce_lightcurves, 8  

### Kernel Density Estimation

In time series, different time bins can produce different perceptions of the information. One way to get rid of binning (and therefore less reduce the information contained in the time series) is to perform a kernel density estimation. 

This is possible for one-dimension data in IDL with the routine kde.pro.

However, the boundaries a problematic for KDE methods. To make a first try with the FOXSI3 data, I used a simple idea: I duplicated the FOXSI time series, reverse them, and added these to each boundary.

A wrapper procedure can be called to plot the density distributions calculated with kde.pro:  

     foxsi3_kde_lightcurves, /gauss, nsa=40.  

The file foxsi3_kde_lightcurves.pro also contains the function foxsi3_kde.pro.



