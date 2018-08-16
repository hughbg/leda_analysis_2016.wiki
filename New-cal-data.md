## New calibration data

Creating via_calibrationn.hkl.

The data files being used as input for updated calibration are: 
* LNA with cable de-embedded: `lna.s11.18may/leda.lna.s11.cable.de-embedded.18aug09.xlsx`. Contains S2P-like data for all antennas, i.e. dB and angle, all in a single file
* BALUN: `balun.18may/fialkov.de-embed.baluns.Using.Lab.Measued.Cables.18aug01/Zres*.txt`. Contains impedance data in many files.

In both cases, there is a file `convert.py` in the relevant directory that creates S2P files that can be loaded into the script `create_hdf_data.py`. The `convert.py` has no arguments, it is hardwired with the file paths. An S2P file is created for each antenna in the relevant directory. You can see what those S2P files are called by looking at the `create_hdf_data.py` script in the ANT+LNA section, or look in the directories. The ANT+LNA section can switch between the old and new data.

### Noise wave

Not done.