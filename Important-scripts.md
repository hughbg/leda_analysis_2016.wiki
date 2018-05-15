The scripts that are numbered 01, 02 etc. are meant to be run approximately in order to calibrate and flag data, get spectra, fit sky model, send to HiBayes. However we have only really been using a few scripts and have not expanded into the rest of them yet. The scripts are run with an H5 file as argument, as well as some options. For example you might run
```
./01_plot_waterfall.py outriggers_2018-05-13_17H24M50S.h5 --all_lsts -no_show -dump
```

### 01_plot_waterfall.py

This has been the workhorse so far. Initially it was designed to show plots of the 2-D timexfrequency temperature data for a few antennas in an H5 file. It was expanded to provide these functions, which are switched on using command line options:

* We only want to look at night-time data from an H5 file. That is defined as when the sun and galaxy are below a certain altitude, that altitude being specified in file leda_cal/params.py. The default is -15 degrees, i.e. if they are below -15 degrees then that is "night-time". However, this is the default behavior, and we may want to look at all the data, that is, night-time and day-time. The --all_lsts option is provided for this. When the all_lsts option is used, a yellow stripe is added to the right hand side of the plot to indicate day-time.

* Flagging can be applied to the data with the --flag option.
* The data that has been processed by this script can be dumped in a Hickle file with --dump. A hickle file is an H5 file that contains Python pickled data. The script hkl_report.py shows how to read a hickle file. The data  that is dumped will be calibrated, flagged (if you specify), and have day-time data removed (unless you specify otherwise). It is intended to be loaded into other scripts for further processing.

The plots shown by this script can be deceptive because they are low resolution. They only give an idea of what the data is like. RFI can easily be hidden in the low resolution plots.

## plot_ds9.py

This is the preferred script for viewing data at high resolution. It is run in a similar way to 01_plot_waterfall.py, but the data is put into a FITS file, and DS9 is run to display the FITS file. This gives a lot of functionality, through DS9, to view the data. It is good for examining the effects of flagging at high resolution. FITS/DS9 was chosen because the WCS co-ordinates can be co-opted to be time (LST) x frequency (MHz) co-ordinates, so you can pinpoint locations in the data by time and frequency.

## bin_average.py

This is used to average and bin the data over time. For example, the data can be averaged over 1 hour time bins. It reads data from the Hickle file created by 01_plot_waterfall.py, so the data is calibrated and can be flagged. Averaging over fixed time bins at certain times allows spectra to be generated from each day's data, and compared from one day to the next.