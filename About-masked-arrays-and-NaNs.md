After flagging, the data is returned as a masked array. Care has to be taken when arrays of data are being processed. Note the following:

* NaNs may be in the data right from the beginning, i.e. out of the H5 file
* NaNs are not necessarily masked by flagging and calibration.
* Masked values are not necessarily NaNs, in fact most of them will be the original data values
* Masked array routines like numpy.ma.mean() will ignore masked values, but if the data contains NaNs that are not masked, then you will not get the result you want.