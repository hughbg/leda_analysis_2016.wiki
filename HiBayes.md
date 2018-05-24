Install PyMultiNest from <a href=http://johannesbuchner.github.io/PyMultiNest/install.html#installing-the-python-module>here</a>. It also includes instructions on MultiNest.

The Bayesian code comes from Gianni. What it does is described <a href=https://arxiv.org/pdf/1606.06006.pdf>here</a>.

It needs 3 files generated from to_hibayes.py and preceding scripts. The files are frequencies.dat  spectrum.dat  spectrum_errs.dat. They contain a spectrum which is Temperature vs Frequency, for 1 antenna/polarization. The spectrum_err.dat contains uncertainties which are currently the RMS in the channel.

As well as these 3 files there are lot of settings in the settings.py script in the HiBayes code. Key variables are
```
outdir='Chains_ncoeff8'
c=numpy.array([3.5838589,-2.6037328,0.011413659,0.063431635])     # Initial coefficients
# Paths to the 3 files
ledaFreqs = "/home/hgarsden/leda_analysis_2016/dav/frequencies.dat"
ledaSpec = "/home/hgarsden/leda_analysis_2016/dav/spectrum.dat"
spectrum_errors = "/home/hgarsden/leda_analysis_2016/dav/spectrum_errs.dat"
```