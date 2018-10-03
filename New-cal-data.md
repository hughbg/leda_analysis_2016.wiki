## New calibration data

New calibration files are generated using the leda_cal2 repository. Run the 00 and 01 scripts, the latter of which generates cal_data_*fit.hkl files, which need to be placed in the leda_analysis_2016/cal_data directory. They have been placed in the repository so do not need to be regenerated.

The plot_waterfall and plot_ds9 scripts have an option "--new_cal" that will invoked the new calibration method (called "the 2018" method).

There is a new routine "apply_new_calibration" implemented in the leda_cal.py file.

WARNING: there is no calibration data for 252B so 252B data will be zeroed.