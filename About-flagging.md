The main flagging code is in leda_cal/dpflgr.py. The entry point is rfi_flag(). Parameters relevant to flagging are in leda_cal/params.py. 

The data that is processed from an h5 file can have flags from steps 1-3 applied to it and then the data is either displayed or saved to a Hickle file. 

Flagging from step 4 can *only* be done when loading a Hickle file using the Spectra class in spectra.py, and calling ```good_data()```.  In that case, if step 3 has been applied to the data, step 4 will also be applied. 

Four stages:

1. <a href=https://arxiv.org/pdf/1201.3364.pdf>Sum Threshold</a>. This is an algorithm developed by André Offringa for LOFAR. It operates using multiple levels of smoothing and scale-dependent thresholding. There is some description of the parameters used in the code.
2. **Sigma clipping**. It was found that Sum Threshold left some really high isolated peaks in the data. Therefore, sigma clipping is done on each channel. The data are flattened and each channel is analyzed independently to determine the local mean and standard deviation of the data.  These parameters are then used to flag values that are N*sigma above/below the mean in the un-flattened data.  This procedure mean-flag-mask procedure is repeated a number of times to stabilize the statistics.
3. **Flagging of digital TV stations**. Digital TV stations are detectable from either their <a href=http://www.tscm.com/TSCM101HDTV.html>pilot tones</a>, which are at specific frequencies, or from "flares" in the 6 MHz bands that correspond to each channel.  The 6 MHz bands are flagged by comparing the power in the 250 kHz band edges where no transmission is expected to the inner 5.5 MHz of the band.  Times where the mean power in the inner 5.5 MHz is greater than 3*sigma of the band edges are flagged; this means the whole 6Mhz DTV channel is flagged.  The pilot tone is usually flagged by either the sum threshold or the sigma clipping method.
4. **Removal of spectra that contain DTV interference**. This applies to data loaded from Hickle files and processed by the Spectra class in spectra.py (the recommended way of getting good data). The Hickle file contains a list of spectra that were flagged by step 3. These are removed from the data set that is returned by the ```good_data()``` method.

If you use data from the Hickle file, you must ensure that the flagging is honored, this may not *automatically* be done unless you are using Python code and it treats masked values correctly.
