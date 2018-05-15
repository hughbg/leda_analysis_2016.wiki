The idea is to attach an uncertainty to each data item which then propagates through the analysis. There are a few issues with this.

What data item? It would be good to attach an uncertainty to each value in the outrigger H5 file - uncalibrated data. However It could be attached to the raw data that is captured from the ROACHs before calculation of H5 data. It could be the data after calibration and flagging, when data is turned into temperature.

How is the uncertainty to be calculated? There are basically two ways:
* From physical considerations. For example, using the radiometer equation. And/Or from properties of the measurement chain that supply the H5 data.
* From the data itself. That is, from the RMS of the data in the H5 file before or after calibration, or even earlier - when the data is taken from the ROACHs.

How is the uncertainty to be propagated? Since we are using Python, there is an `uncertainties` package in Python that attaches an uncertainty to each data value, and then propagates through Python code as values are manipulated. However, there are two issues with this:
* It makes the code run very slowly as there is extra effort required to deal with the uncertainties attached to every value
* It is not certain that all the manipulations that are done on the data will handle the uncertainties. For example, given an array of floats where every value has an attached uncertainty, will all numpy and scipy routines deal with that correctly? Will they crash? Will they not crash but supply an incorrect answer?