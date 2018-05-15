The format is HDF5 and some clues as to the content can be found by using an H5 viewer like h5dump. 

However the Python scripts always use data that has been processed through the calibration routines in leda_cal/leda_cal.py. 3-state switching calibration is applied, then VNA calibration. The data is returned in a dictionary that contains:

* The calibrated temperature data for each antenna, 252A, etc. The data is in a 2-D array indexed by time and frequency. Usually each file contains 24 hours of data, which is about 5700 time points. The frequency range is 30-87MHz in channels of 24KHz each, so there are 2400 channels.
* Two 1-D time arrays, the same length as the first dimension of the 2-D array. There is an array of LSTS and one of UTCs.
* A 1-D array of frequencies, of the same length as the second dimension of the 2-D array.

This code in 01_plot_waterfall.py is indicative of accessing the arrays in the dictionary:
```
    T_ant = apply_calibration(h5)      # Dictionary returned from calibration
    f_leda = T_ant['f']                # Frequencies
    
    lst_stamps = T_ant['lst']          # LSTSs

    data = T_ant["252A"]            # Antenna data
```

Something IMPORTANT to note about the H5 files: they may contain discontinuities in time. This means some scripts may not work the way you think, if there is a jump in the data over time. 