Install PyMultiNest from <a href=http://johannesbuchner.github.io/PyMultiNest/install.html#installing-the-python-module>here</a>. It also includes instructions on MultiNest, don't install from the MultiNest site.

The <a href="https://drive.google.com/open?id=1bKU7ugo_tE_qNfLDC5P2JGUtOzqxxgej">Bayesian code</a> comes from Gianni. There are links to documentation for SKA-SA HiBayes on their Github. What it does for LEDA is described <a href=https://arxiv.org/pdf/1606.06006.pdf>here</a>.

It needs 3 files generated from to_hibayes.py and preceding scripts. The files are frequencies.dat  spectrum.dat  spectrum_errs.dat. They contain a spectrum which is Temperature vs Frequency, for 1 antenna/polarization. The spectrum_err.dat contains uncertainties which are currently the RMS in the channel.

As well as these 3 files there are lot of settings in the settings.py script in the HiBayes code. Key variables are
```
outdir='Chains_ncoeff8'
nc_fit=4
c=numpy.array([3.5838589,-2.6037328,0.011413659,0.063431635])     # Initial coefficients
# Paths to the 3 files
ledaFreqs = "/home/hgarsden/leda_analysis_2016/dav/frequencies.dat"
ledaSpec = "/home/hgarsden/leda_analysis_2016/dav/spectrum.dat"
spectrum_errors = "/home/hgarsden/leda_analysis_2016/dav/spectrum_errs.dat"
```

Hi/LEDABayes gets run as
```
mpirun -np 8 ./ledabayes.py settings.py
```
The output is in the outdir directory which will contain a lot of files. The main one is 1-stats.dat. In this column of data
```
Dim No.       Mean        Sigma
   1   -0.510721056167574318E+03    0.383925091506012421E+02
   2    0.978460820365362878E+02    0.234142612452472421E+00
   3    0.922434356958227752E+01    0.499793077627796289E+00
   4    0.294824090136235473E+01    0.215375925207847464E-01
   5   -0.321622301764125362E+01    0.329676847337283807E+00
   6   -0.151179943457039627E+02    0.541338677146838521E+01
   7    0.624191074012282598E+02    0.445300028322490675E+02
```
under Mean, the last 4 are the values of the 4 foreground polynomial parameters that were specified by asking for 4 parameters with nc_fit=4 and c=[] having 4 initial coefficients. The second of these parameters is the spectral index.

A plot of the Posterior probability distribution can be obtained by running ledaplot_GB.py on the output directory. It will create a pdf in the output directory called triangle-publn.pdf.