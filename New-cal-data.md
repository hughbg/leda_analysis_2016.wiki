## New calibration data

The plot_waterfall and plot_ds9 scripts have an option "**--new_cal**" that will invoke the new calibration method (called "the 2018" method). These are the only scripts that have the new calibration.

New calibration data is in the cal_data directory. It is generated using the <a href=https://github.com/hughbg/leda_cal2>leda_cal2</a> repository. Run the 00 and 01 scripts in leda_cal2, the latter of which generates cal_data_*fit.hkl files, which need to be placed in the leda_analysis_2016/cal_data directory. They don't need to be regenerated unless the raw VNA etc. files change.

There is a new routine "apply_new_calibration" implemented in the `leda_cal.py` file. What this is doing needs to be checked and tested based on how calibration operates in the `leda_cal2/02_compare_antennas.py` script.  It seems easy to implement the new calibration by copying code in the `load_data_25*` functions, which call the `calibrate` function, all of which can be copied over into `leda_analysis_2016/leda_cal.py`. 

WARNING: there is no calibration data for 252B so 252B data will be zeroed.