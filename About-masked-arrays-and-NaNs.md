After flagging, the data is returned as a masked array. Care has to be taken when arrays of masked data are being processed. Note the following:

* NaNs may be in the data right from the beginning, i.e. out of the H5 file
* NaNs are not necessarily masked by flagging and calibration.
* Masked values are not necessarily NaNs, in fact most of them will be the original data values
* Masked array routines like numpy.ma.mean() will ignore masked values, but if the data contains NaNs that are not masked, then you will get NaN.
* Standard routines like numpy.mean() might also ignore masked values (so why is there numpy.ma.mean?). You'll need to check to be sure.
* Be carful when checking for NaN because there is <a href=https://stackoverflow.com/questions/19374254/assigning-a-variable-nan-in-python-without-numpy/19374296>Python NaN</a> and numpy NaN. np.isnan() which check for both, but "val == np.nan" will only find numpy nan.