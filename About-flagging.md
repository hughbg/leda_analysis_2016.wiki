The flagging code is in leda_cal/dpflgr.py. The entry point is rfi_flag(). Parameters relevant to flagging are in leda_cal/params.py.

Flagging has three stages:

* <a href=https://arxiv.org/pdf/1201.3364.pdf>Sum Threshold</a>. This is an algorithm developed by Offringa for LOFAR. It operates using zooming windows and thresholding. There is some description of the parameters used in the code.
* Sigma clipping. It was found that Sum Threshold left some really high isolated peaks in the data. Therefore, sigma clipping is done on each channel. The channel is flattened, scipy.sigmaclip() called, and locations with values above/below N*sigma are flagged in the unflattened data.
* Removal of digital TV stations. Digital TV stations are detectable from their <a href=http://www.tscm.com/TSCM101HDTV.html>pilot tone</a>, which is at a specific frequency. This tone can be found by the previous 2 flagging steps. The pilot tone is at the bottom end of a 6MHz band, and the entire 6MHz needs to be flagged if the pilot tone is found.