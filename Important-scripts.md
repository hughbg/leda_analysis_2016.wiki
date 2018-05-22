The scripts that are numbered 01, 02 etc. are meant to be run approximately in order to calibrate and flag data, get spectra, fit sky model, send to HiBayes. However we have only really been using a few scripts and have not expanded into the rest of them yet. The scripts are run with an H5 file as argument, as well as some options. For example you might run
```
./01_plot_waterfall.py outriggers_2018-05-13_17H24M50S.h5 --all_lsts -no_show -dump
```

Full usage:
```
Usage: 01_plot_waterfall.py [opts] filename_of_hdf5_observation

 # 01_plot_waterfall.py  Plot data as calibrated waterfall plot.

Options:
  -h, --help  show this help message and exit
  --flatten   Apply a crude bandpass derived from the data. Default: False
  --flag      Apply flagging. Default: False
  --merge     Merge all flags. Default: False
  --all_lsts  Include all LSTs, not just when Galaxy and Sun are down. A
              day/night stripe is printed on the right. Default: False.
  --median    Use a median filter in the sum threshold flagging. Overrides
              setting in params. Default: False.
  --dump      Dump the data to a hickle file, with filename the same as the h5
              but hkl extension. Default: False.
  --save      Save the plot to an image file, with filename the same as the h5
              but png extension. Default: False.
  --no_show   Don't display the plot on screen. Useful for batch runs.
              Default: False.
```

### 01_plot_waterfall.py

This has been the workhorse so far. Initially it was designed to show plots of the 2-D timexfrequency temperature data for a few antennas in an H5 file. It was expanded to provide these extra functions, which are switched on using command line options:

* We only want to look at night-time data from an H5 file. That is defined as when the sun and galaxy are below a certain altitude, that altitude being specified in file leda_cal/params.py. The default is -15 degrees, i.e. if they are below -15 degrees then that is "night-time". However, this is the default behavior, and we may want to look at all the data, that is, night-time and day-time. The --all_lsts option is provided for this. When the all_lsts option is used, a yellow stripe is added to the right hand side of the plot to indicate day-time.

* Flagging can be applied to the data with the --flag option.
* The data that has been processed by this script can be dumped in a Hickle file with --dump. A hickle file is an H5 file that contains Python pickled data. The script hkl_report.py shows how to read a hickle file. The data  that is dumped will be calibrated, flagged (if you specify), and have day-time data removed (unless you specify otherwise). It is intended to be loaded into other scripts for further processing.

The plots shown by this script can be deceptive because they are low resolution. They only give an idea of what the data is like. RFI can easily be hidden in the low resolution plots.


Full usage:
```
Usage: 01_plot_waterfall.py [opts] filename_of_hdf5_observation

 # 01_plot_waterfall.py  Plot data as calibrated waterfall plot.

Options:
  -h, --help  show this help message and exit
  --flatten   Apply a crude bandpass derived from the data. Default: False
  --flag      Apply flagging. Default: False
  --merge     Merge all flags. Default: False
  --all_lsts  Include all LSTs, not just when Galaxy and Sun are down. A
              day/night stripe is printed on the right. Default: False.
  --median    Use a median filter in the sum threshold flagging. Overrides
              setting in params. Default: False.
  --dump      Dump the data to a hickle file, with filename the same as the h5
              but hkl extension. Default: False.
  --save      Save the plot to an image file, with filename the same as the h5
              but png extension. Default: False.
  --no_show   Don't display the plot on screen. Useful for batch runs.
              Default: False.
```

## plot_ds9.py

This is the preferred script for viewing data at high resolution. It is run in a similar way to 01_plot_waterfall.py, but the data is put into a FITS file, and DS9 is run to display the FITS file. This gives a lot of functionality, through DS9, to view the data. It is good for examining the effects of flagging at high resolution. FITS/DS9 was chosen because the WCS co-ordinates can be co-opted to be time (LST) x frequency (MHz) co-ordinates, so you can pinpoint locations in the data by time and frequency.
```
Usage: plot_ds9.py [opts] filename_of_hdf5_observation antenna      # Antenna is like 254B

 # plot_ds9.py  Plot data in a FITS format using DS9.

Options:
  -h, --help  show this help message and exit
  --flag      Apply flagging. Default: False
  --all_lsts  Include all LSTs, not just when Galaxy and Sun are down.
              Default: False.
  --median    Use a median filter in the sum threhold flagging. Default:
              False.
  --rms       Create a FITs file containing the RMS over the data (after
              flattening data). The value of a pixel is the RMS at that point.
              Default: False.
  --no_show   Don't display the plot on screen using DS9. A FITS file is
              always created with the same name as the h5 file, but with
              antenna appended. This can be loaded into another FITS viewer if
              you don't have DS9. Default: False.
```

## bin_average.py

Generates averaged data for HiBayes. Based on some functionality of 14_output_to_hibayes.py but enhances the data analysis and data formats. It is possible to average over fixed length time bins, and the program averages over 1MHz bins in frequency (which is set by HiBayes). For an antenna, you can generate many spectra for different times of the original observation. All of these go in the output file.

The input data is from the Hickle file created by 01_plot_waterfall.py, so the data is calibrated and can (should) be flagged. The program is run like:
```
Usage: bin_average.py hkl_file  antenna  LST_start av_length
	hkl_file:	dumped from 01_plot_waterfall.py
	antenna:	like 252, without the A/B
	LST_start:	an LST that exists in the data
	av_length:	time in hours to bin by, e.g. 1
```
The output is a Hickle file created in the dav/ directory. The contents of the file can be listed using the script dav/hkl_report.py. 

This script also attempts to calculate the spectral index for each spectrum. It ignores frequencies less than ~50MHz. The spectral index is found by curve fitting. The value goes into the output hickle file. The Bayesian analysis also generates a spectral index.


There are a couple of issues surrounding the averaging:

* The averaging of the data by time and frequency assumes that all bad data points have been masked, and these are ignored when averaging. However this means that each data point in the final spectrum was generated from a different number of original data points, because the masking varies. 
* The calculation of the uncertainty is made after averaging frequency channels. This may not be the best way. Each output frequency channel is a combination of 42 observing channels, because 42 channels get combined to make 1MHz. Should the uncertainty be calculated on each of the 42 channels. and then combined, OR should the 42 channels be combined, and the uncertainty calculated from the output.


## dav/to_hibayes.py

This takes the output of `bin_average.py` and for a single antenna and time bin, generates three files used as input to HiBayes:
* spectrum.dat. This is a 1-D array of data that has has been averaged over some time interval, and has been scrunched into 1MHz bins by frequency. The array is indexed by frequency and each value is a temperature.
* spectrum_errs.dat. This is a 1-D array of the same length as the spectrum. It contains the uncertainty for each frequency. The uncertainty is the standard deviation of data over time for each frequency. The data is flattened before the std is calculated.
* frequencies.dat. A list of the frequencies.

The files are all the same length and frequencies below ~50MHz are ignored. This restriction may not be necessary but HiBayes test files only use frequencies above 50MHz.


Run like:
```
Usage: to_hibayes.py  hkl_file  which_ant which_bin
	hkl_file:	from bin_average.py
	which_ant:	like 252A
	which_bin:	one of the numbered time bins in the file
```