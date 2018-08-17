## New calibration data

This is about creating a new vna_calibration.hkl.

The data files being used as input for updated calibration are: 
* LNA with cable de-embedded: `lna.s11.18may/leda.lna.s11.cable.de-embedded.18aug09.xlsx`. Contains S2P-like data for all antennas, i.e. dB and angle, all in a single file (which has been converted to CSV for Python)
* BALUN: `balun.18may/fialkov.de-embed.baluns.Using.Lab.Measued.Cables.18aug01/Zres*.txt`. Contains impedance data in many files.

In both cases, there is a file `convert.py` in the relevant directory that creates S2P files that can be loaded into the script `create_hdf_data.py`. The `convert.py` has no arguments, it is hardwired with the file paths. An S2P file is created for each antenna in the relevant directory. You can see what those S2P files are called by looking at the `create_hdf_data.py` script in the ANT+LNA section in `create_hdf_data.py`, or look in the directories. The ANT+LNA section can switch between the old and new data based on an IF test.

To create the new data yourself after updating from the repo: In each of the two directories containing new data files mentioned above, run `python convert.py`. Then in the top level directory run `python create_hdf_data.py`. Then you can generate waterfall plots etc.

### Noise wave

Not done.