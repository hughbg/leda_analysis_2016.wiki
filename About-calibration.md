The calibration code is in leda_cal/leda_cal.py. The entry point is apply_calibration(). It uses several calibration (Hickle) files that are generated from data taken from the telescope. Those files are:
```
    vna_cal    = hkl.load('cal_data/vna_calibration.hkl')
    switch_s21 = hkl.load("cal_data/switch_s21.hkl")
    noisewave = hkl.load("cal_data/noisewave.hkl")
    T_rx_data = hkl.load('cal_data/rx_temperature_calibration.hkl')
    balun_loss = hkl.load('cal_data/balun_loss.hkl')
    vna_cal    = hkl.load('cal_data/vna_calibration.hkl')
    f_leda = hkl.load('cal_data/vna_calibration.hkl')["f"]
```

3 state switching calibration is applied, then VNA calibration. One issue is that we don't have calibration data for stand 256. It is left out, and needs to be added when data is available.

The frequencies, LSTSs and UTC time stamps are also generated in the calibration code.

The calibration Hickle files are generated using script create_hdf_data.py.

The calibration code in leda_cal.py was recently expanded to handle 2400 channels (from 2290) because the frequency range was expanded from 85MHz to 87Mhz at the top end. Calibration data is currently not available to handle all those channels, but the code will operate gracefully in the presence or absence of required calibration data.